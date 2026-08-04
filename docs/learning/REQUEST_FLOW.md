# Request flow: a local repository scan

Trace this command:

```sh
GOPROXY=off go run ./cmd/barrikade-lens scan --scope repo --path . --format json
```

It is a useful first path because it reaches the product’s central logic without a database or network call.

## Call chain

```text
cmd/barrikade-lens/main.go
  main
    ↓
internal/cli/root.go
  Execute
  ExecuteWith
  newRoot
  newScanCommand.RunE
    ↓
internal/detector/builtin.go
  Builtin
    ↓
internal/detector/pack.go
  Pack.Validate
    ↓
internal/scanner/repository/scanner.go
  Scan
  filepath.WalkDir callback
  scanState.inspect
  detectFrameworks / detectMCP / detectOpenAPI / ...
    ↓
internal/scanner/builder/builder.go
  AddEvidence
  AddEntity
  AddRelationship
  Finish
    ↓
pkg/discovery/validation.go
  Normalize
  Validate
    ↓
internal/exporter/exporter.go
  Write
```

## Step 1: process entry

File: `cmd/barrikade-lens/main.go`

`main` copies the build version into the CLI and both local scanners, then calls `cli.Execute`. `Execute` returns an integer rather than exiting internally, which keeps command execution testable. Only `main` calls `os.Exit`.

Inputs:

- `os.Args[1:]`;
- standard input, output, and error;
- build-time `version`.

Output:

- process exit code.

## Step 2: dependency injection and command parsing

File: `internal/cli/root.go`

`Execute` constructs:

```go
Dependencies{In: os.Stdin, Out: os.Stdout, Err: os.Stderr}
```

`ExecuteWith` creates the Cobra root command, injects the argument slice with `SetArgs`, and translates returned errors into exit codes:

- `0`: success;
- `2`: scan completed with partial coverage;
- `1`: fatal configuration, scan, validation, or output failure.

The `scan` subcommand’s `RunE` closure owns the actual path. Cobra has already parsed flags into local variables captured by that closure.

For the example command:

| Variable | Value |
|---|---|
| `scope` | `"repo"` |
| `root` | `"."` |
| `format` | `"json"` |
| `output` | `""` |
| `organizationID` | `"local"` unless overridden |
| `packPath` | `""` unless overridden |

Before scanning, `exporter.ValidFormat` rejects unknown formats.

## Step 3: detector pack loading

Files:

- `internal/cli/root.go`, function `loadPack`;
- `internal/detector/builtin.go`;
- `internal/detector/pack.go`;
- `internal/detector/builtin.yaml`.

With no `--detector-pack`, `detector.Builtin` unmarshals the embedded YAML. `Pack.Validate` checks schema version, required IDs and names, duplicate signatures, categories, supported configuration formats and scopes, language maps, model-cache layouts, listener ports, and checksum.

The YAML is data, not executable detector code. It tells scanners what known runtimes, packages, imports, paths, extensions, model caches, and listeners look like.

Failure here stops the scan before touching the repository.

## Step 4: scanner setup

File: `internal/scanner/repository/scanner.go`, function `Scan`

The scanner:

1. fills default organization and root values;
2. converts the root to an absolute path;
3. loads a pack if the caller did not supply one;
4. sets the maximum file count;
5. asks local Git for the origin URL and current commit when needed;
6. sanitizes the repository URL;
7. derives target and source IDs;
8. creates a repository `Snapshot`;
9. creates a graph `Builder`;
10. adds authoritative repository evidence and a repository entity.

If there is no usable remote URL, the repository’s absolute path is not stored. `discovery.HashLocator` produces an organization-salted hash, which becomes the canonical repository key.

At this point the graph already contains:

- one evidence record describing the repository;
- one repository entity referring to that evidence.

## Step 5: bounded filesystem walk

`filepath.WalkDir` recursively visits the root.

For every entry, the callback:

- converts permission failures into partial coverage;
- checks `ctx.Done()` so cancellation can stop work;
- skips `.git`, `node_modules`, `vendor`, `.venv`, `dist`, `build`, and `.next`;
- skips symbolic links;
- enforces the 100,000-file default limit;
- calls `scanState.inspect` for ordinary files.

This callback is a good example of control flow that is easy to miss when reading only named functions.

## Step 6: classify before reading

`scanState.inspect` first looks at a file’s name, extension, and relative location. It classifies candidates such as:

- package manifests and supported source files;
- MCP configurations;
- OpenAPI, Arazzo, and A2A documents;
- agent and skill descriptors;
- agent instruction files;
- CI and deployment files;
- `CODEOWNERS`.

Uninteresting files return immediately and are never read.

Interesting files increment `LocationsChecked` and are read through `readLimited`, which caps a single artifact at 4 MiB. Read failures mark coverage partial but do not necessarily abort the entire scan.

The stored locator is relative to the repository root. The content is hashed; the full source body is not added to the snapshot.

## Step 7: evidence before findings

For each interesting file, `inspect` calls `Builder.AddEvidence` before calling a detector.

The observation includes:

- detector and version;
- method such as `manifest` or `descriptor`;
- independent evidence family;
- specificity;
- relative locator;
- content hash;
- whether a validated shape is authoritative.

`authoritativeRepositoryArtifact` is deliberately stricter than “the filename looked interesting.” For example:

- a valid OpenAPI document must contain a supported OpenAPI version and `info`;
- an MCP document must contain an MCP-shaped server declaration;
- a skill must contain valid open Agent Skills metadata;
- an agent descriptor must contain agent-specific fields.

The detector may decide the artifact does not produce any entity. The evidence can still represent checked coverage.

## Step 8: specialized detection

`inspect` dispatches to methods on `scanState`.

Examples:

- `detectFrameworks` compares manifests and real import statements with language-specific pack signatures;
- `detectMCP` extracts server names, transports, sanitized endpoints, environment key names, and credential-presence booleans;
- `detectOpenAPI` creates an API service and operations;
- `detectArazzo` creates workflows;
- `detectA2A` creates an agent and its advertised skills;
- `detectAgent` and `detectCustomAgent` require explicit agent shape;
- `detectDeployment` creates factual workflow or workload entities;
- `detectOwners` extracts SCM owner handles.

Each detector uses the builder rather than appending directly to slices. That centralizes identity, de-duplication, attribute merging, evidence references, relationships, and confidence.

## Step 9: builder behavior

File: `internal/scanner/builder/builder.go`

`AddEvidence` creates a deterministic evidence ID. Repeated evidence is de-duplicated.

`AddEntity` creates a deterministic organization-scoped entity ID from kind and canonical key. If the entity already exists, it merges supported attributes and evidence references, then recalculates confidence.

`AddRelationship` does the equivalent for a typed `from → to` edge.

`Finish` sorts the graph into deterministic order and validates it.

The builder’s in-memory indexes make repeated additions efficient:

```text
stable ID → index in snapshot slice
```

## Step 10: validation and output

The repository scanner returns `b.Finish()`, so the snapshot is already normalized and validated. The CLI calls `snapshot.Validate()` again after optional active probes. That second boundary ensures any probe additions are also safe.

Because the example uses no `--output`, the writer remains `dependencies.Out`. `exporter.Write` selects the JSON encoder, indents the document, disables HTML escaping, and writes a trailing newline.

If coverage is partial, the output is still written and the command returns exit code `2`.

## A concrete fixture: LangChain in `package.json`

`TestRepositoryScanBuildsEvidenceGraphWithoutSourceContent` creates:

```json
{"dependencies":{"@langchain/core":"1.0.0"},"private":"repository-secret"}
```

Follow its path:

1. `package.json` is classified as a manifest.
2. `readLimited` returns its bytes.
3. `AddEvidence` stores a content hash and the relative name, not the JSON body.
4. The manifest is an authoritative repository artifact.
5. `detectFrameworks` looks at the JavaScript package signatures in `builtin.yaml`.
6. `npmManifestDependency` parses JSON and checks dependency collections, so metadata text cannot masquerade as a dependency.
7. `@langchain/core` matches the LangChain signature.
8. The builder adds a `framework` entity and a `uses` relationship from the repository.
9. The authoritative evidence makes the finding `confirmed`.
10. The test serializes the whole snapshot and verifies that `repository-secret` is absent.

This is the repository’s main design pattern in miniature: narrow classification, validated evidence, privacy-safe extraction, graph construction, and validation.

## Values worth following in the debugger

For a scan of a temporary repository, track:

| Value | Where it starts | Where it is used |
|---|---|---|
| `options.Root` | CLI `--path` | Absolute scan boundary and relative locators |
| `canonical` | repository URL or path hash | Stable repository identity |
| `snapshot.SourceID` | scanner setup | Evidence IDs and Hub source ownership |
| `ref` | `AddEvidence` | Entity and relationship evidence references |
| `repositoryID` | first `AddEntity` | `defined_in`, `uses`, and ownership edges |
| `locator` | `filepath.Rel` | Evidence and descriptor attributes |
| `snapshot.Coverage.Partial` | recoverable scan failures | Output exit code `2` |

## Trace worksheet

Choose one of these tests:

- `TestCurrentA2AInterfacesAndMCPServersShape`
- `TestRepositorySkillDescriptorUsesOpenFormat`
- `TestDeploymentArtifactsUseFactualEntityKinds`

Write down:

1. Which fixture files are created?
2. How is each file classified?
3. Which evidence family is used?
4. What makes the artifact authoritative or non-authoritative?
5. Which entities are added?
6. Which relationships connect them?
7. What private source material is deliberately omitted?
8. Which exact assertion would fail if the detector regressed?
