# Exercise solutions

Stop here if you have not attempted the exercises.

These are sample solutions, not the only acceptable implementations. Compare behavior and reasoning before comparing syntax.

## Exercise 0

All three commands work offline because the required Go modules are cached and a standalone repository scan does not contact the Hub.

`[no test files]` means a package compiled successfully but contains no discoverable `_test.go` tests. It is not a failure and does not mean the package was skipped.

Exact scan counts can change as the learning branch changes. Explain the observed counts from the current files rather than memorizing a number.

## Exercise 1

1. `pkg/discovery` is the shared graph contract.
2. `internal/scanner/builder` constructs de-duplicated graph objects and calculates confidence.
3. `cmd/barrikade-lens` can perform endpoint and repository scans fully offline.
4. `internal/hub/worker.go`, especially `normalizeSnapshot` and `applyFullMisses`, owns Hub omission/staleness behavior.
5. Source observations preserve provenance and allow the Hub to recompute an aggregate when one source changes, becomes stale, is removed, or conflicts with another.

A minimal drawing:

```text
endpoint ─┐
repo ─────┼→ Evidence + Entities + Relationships → validated Snapshot → local output
k8s ──────┘                                                   └──────→ Hub/PostgreSQL
```

## Exercise 2

Expected graph:

- repository entity named after the temporary root directory: `confirmed`;
- LangChain framework: `confirmed`;
- Support agent: `confirmed`;
- a `uses` relationship from repository to framework;
- a `defined_in` relationship from agent to repository;
- a `uses` relationship from agent to framework.

The agent/framework `uses` edge is added when the agent is detected after the framework. The code also handles the reverse discovery order.

Evidence families:

- `package.json`: `package_manifest`;
- `AGENTS.md`: `agent_instructions`;
- `agents/support.yaml`: `agent_descriptor`.

`AGENTS.md` updates repository attributes but does not create an agent. None of the three source bodies is serialized. Locators, content hashes, and extracted metadata are serialized.

Sample test:

```go
func TestLearningFixture(t *testing.T) {
    root := t.TempDir()
    writeFixture(t, root, "package.json", `{"dependencies":{"@langchain/core":"1.0.0"}}`)
    writeFixture(t, root, "AGENTS.md", "# Instructions\nRun tests before committing.\n")
    writeFixture(t, root, "agents/support.yaml", "name: Support\nmodel: example-model\n")

    snapshot, err := Scan(context.Background(), Options{OrganizationID: "org", Root: root})
    if err != nil {
        t.Fatal(err)
    }

    kinds := map[discovery.EntityKind]int{}
    names := map[string]discovery.Confidence{}
    relationships := map[discovery.RelationshipKind]int{}
    for _, entity := range snapshot.Entities {
        kinds[entity.Kind]++
        names[entity.Name] = entity.Confidence
    }
    for _, relationship := range snapshot.Relationships {
        relationships[relationship.Kind]++
    }

    if kinds[discovery.KindRepository] != 1 ||
        kinds[discovery.KindFramework] != 1 ||
        kinds[discovery.KindAgent] != 1 {
        t.Fatalf("unexpected entity kinds: %#v", kinds)
    }
    if names["LangChain"] != discovery.ConfidenceConfirmed ||
        names["Support"] != discovery.ConfidenceConfirmed {
        t.Fatalf("unexpected confidence: %#v", names)
    }
    if relationships[discovery.RelationshipUses] != 2 ||
        relationships[discovery.RelationshipDefinedIn] != 1 {
        t.Fatalf("unexpected relationships: %#v", relationships)
    }

    encoded, err := json.Marshal(snapshot)
    if err != nil {
        t.Fatal(err)
    }
    for _, private := range []string{"Run tests before committing.", "example-model"} {
        if strings.Contains(string(encoded), private) {
            t.Fatalf("snapshot leaked source body %q", private)
        }
    }
}
```

This version needs `encoding/json`; `strings` is already imported by the test file.

## Exercise 3

Sample table-driven test:

```go
func TestValidFormat(t *testing.T) {
    cases := []struct {
        input string
        want  bool
    }{
        {input: "human", want: true},
        {input: "json", want: true},
        {input: "ndjson", want: true},
        {input: "cyclonedx", want: true},
        {input: "", want: false},
        {input: "xml", want: false},
        {input: "JSON", want: false},
    }

    for _, test := range cases {
        t.Run(test.input, func(t *testing.T) {
            got := ValidFormat(test.input)
            if got != test.want {
                t.Fatalf("ValidFormat(%q) = %v, want %v", test.input, got, test.want)
            }
        })
    }
}
```

`JSON` is false because `ValidFormat` converts the string to `Format` but does not lowercase it. The CLI contract currently documents lowercase values only.

An empty subtest name is allowed, although using a readable name field such as `"empty"` produces clearer output.

## Exercise 4

Sample test:

```go
func TestSameFamilyHighSpecificityEvidenceDoesNotConfirm(t *testing.T) {
    snapshot := discovery.NewSnapshot(
        "org",
        "source",
        discovery.SourceEndpoint,
        discovery.Collector{ID: "test", Name: "test", Version: "1", Mode: "test"},
    )
    b := New(snapshot)
    first := b.AddEvidence(Observation{
        DetectorID: "runtime", DetectorVersion: "1",
        Method: "path", Family: "installation",
        Specificity: "high", Locator: "first",
    })
    second := b.AddEvidence(Observation{
        DetectorID: "runtime", DetectorVersion: "1",
        Method: "manifest", Family: "installation",
        Specificity: "high", Locator: "second",
    })

    b.AddEntity(discovery.KindRuntime, "runtime", "Runtime", nil, first, second)

    if got := b.Snapshot.Entities[0].Confidence; got != discovery.ConfidenceLikely {
        t.Fatalf("same-family evidence produced %s, want %s", got, discovery.ConfidenceLikely)
    }
}
```

`Builder.confidence` uses a set keyed by evidence family. Changing the second family creates two independent high-specificity families, so the implementation correctly returns `confirmed` and the `likely` assertion fails.

## Exercise 5

Add `errors` to the imports and use:

```go
func TestRepositoryScanHonorsCanceledContext(t *testing.T) {
    root := t.TempDir()
    writeFixture(t, root, "package.json", `{}`)
    ctx, cancel := context.WithCancel(context.Background())
    cancel()

    _, err := Scan(ctx, Options{OrganizationID: "org", Root: root})

    if !errors.Is(err, context.Canceled) {
        t.Fatalf("Scan() error = %v, want context cancellation", err)
    }
}
```

`errors.Is` works through wrapped errors and does not couple the test to human-readable wording.

Cancellation is first checked inside the `filepath.WalkDir` callback. Setup such as absolute-path resolution, optional Git commands, snapshot creation, and adding the initial repository entity occurs first. The scan returns an error and the zero-value snapshot because `WalkDir` returns the context error.

## Exercise 6

Production refactor:

```go
func countEntityKinds(snapshot discovery.Snapshot) map[discovery.EntityKind]int {
    kinds := map[discovery.EntityKind]int{}
    for _, entity := range snapshot.Entities {
        kinds[entity.Kind]++
    }
    return kinds
}
```

At the beginning of `writeHuman`, replace the original counting loop with:

```go
kinds := countEntityKinds(snapshot)
```

Sample test:

```go
func TestCountEntityKinds(t *testing.T) {
    snapshot := discovery.Snapshot{
        Entities: []discovery.Entity{
            {Kind: discovery.KindAgent},
            {Kind: discovery.KindRuntime},
            {Kind: discovery.KindAgent},
        },
    }

    got := countEntityKinds(snapshot)

    if got[discovery.KindAgent] != 2 || got[discovery.KindRuntime] != 1 {
        t.Fatalf("unexpected counts: %#v", got)
    }
}
```

The helper returns fresh state on every call. Shared package-level map state could leak counts between calls, require synchronization under concurrency, and make tests order-dependent.

## Exercise 7

Diagnosis:

> `tokenOutsideString` returns true when the requested token is merely a substring of a larger JavaScript identifier. It needs identifier-boundary checks before accepting the token.

Sample regression test:

```go
func TestJavaScriptIdentifiersContainingImportKeywordsAreNotImports(t *testing.T) {
    root := t.TempDir()
    writeFixture(t, root, "main.js", `
const requirement = "@langchain/core"
const important = "ai"
`)
    snapshot, err := Scan(context.Background(), Options{OrganizationID: "org", Root: root})
    if err != nil {
        t.Fatal(err)
    }
    for _, entity := range snapshot.Entities {
        if entity.Kind == discovery.KindFramework {
            t.Fatalf("identifier substring created framework evidence: %#v", entity)
        }
    }
}
```

One minimal production fix:

```go
func tokenOutsideString(line, token string) bool {
    inString := byte(0)
    escaped := false
    for index := 0; index+len(token) <= len(line); index++ {
        current := line[index]
        if inString != 0 {
            if escaped {
                escaped = false
            } else if current == '\\' {
                escaped = true
            } else if current == inString {
                inString = 0
            }
            continue
        }
        if current == '\'' || current == '"' || current == '`' {
            inString = current
            continue
        }
        if !strings.HasPrefix(line[index:], token) {
            continue
        }
        beforeOK := index == 0 || !javascriptIdentifierCharacter(line[index-1])
        after := index + len(token)
        afterOK := after == len(line) || !javascriptIdentifierCharacter(line[after])
        if beforeOK && afterOK {
            return true
        }
    }
    return false
}

func javascriptIdentifierCharacter(value byte) bool {
    return value >= 'a' && value <= 'z' ||
        value >= 'A' && value <= 'Z' ||
        value >= '0' && value <= '9' ||
        value == '_' ||
        value == '$'
}
```

This preserves `require(...)` and `import(...)` because `(` is not an identifier character. It rejects `requirement`, `myrequire`, `important`, and `imported`.

A stronger parser would also prove that the token is being used as a call rather than as a variable. The exercise asks for the smallest correction to the diagnosed substring bug.

## Exercise 8

One implementation:

```go
const (
    FormatHuman     Format = "human"
    FormatJSON      Format = "json"
    FormatNDJSON    Format = "ndjson"
    FormatJSONL     Format = "jsonl"
    FormatCycloneDX Format = "cyclonedx"
)
```

Update `Write`:

```go
case FormatNDJSON, FormatJSONL:
    return writeNDJSON(writer, snapshot)
```

Update `ValidFormat`:

```go
case FormatHuman, FormatJSON, FormatNDJSON, FormatJSONL, FormatCycloneDX:
    return true
```

Update the two relevant strings in `internal/cli/root.go`:

```text
--format must be human, json, ndjson, jsonl, or cyclonedx
output format: human, json, ndjson, jsonl, or cyclonedx
```

Add `FormatJSONL` to `TestAllExports` and add `"jsonl"` to `TestValidFormat`. Because the existing JSON-validity test treats all formats except NDJSON as a whole JSON document, update its condition:

```go
if format != FormatHuman {
    first := strings.Split(strings.TrimSpace(output.String()), "\n")[0]
    if format != FormatNDJSON && format != FormatJSONL {
        first = output.String()
    }
    // JSON unmarshal assertion
}
```

A direct equivalence test is clearer:

```go
func TestJSONLIsNDJSONAlias(t *testing.T) {
    var ndjson, jsonl bytes.Buffer
    snapshot := exportFixture()
    if err := Write(&ndjson, snapshot, FormatNDJSON); err != nil {
        t.Fatal(err)
    }
    if err := Write(&jsonl, snapshot, FormatJSONL); err != nil {
        t.Fatal(err)
    }
    if ndjson.String() != jsonl.String() {
        t.Fatal("jsonl output differs from ndjson")
    }
}
```

For a stronger CLI test, construct `Dependencies` with `bytes.Buffer` values, call `ExecuteWith(dependencies, []string{"scan", "--format", "invalid"})`, and assert that the error buffer contains `jsonl`. Be aware that the unexported `newRoot` is accessible only to tests in package `cli`, not `cli_test`.

## Exercise 9

| Stage | Function | Transaction? | Data written | Failure result |
|---|---|---|---|---|
| Authenticate | auth middleware and `requireScope` | No | Nothing | `403` |
| Decode | `decodeJSON` | No | Nothing | `400`; body capped at 32 MiB |
| Validate contract | `submitSnapshot` | No | Nothing | `426` for schema mismatch; `422` for invalid snapshot |
| Verify ownership | `submitSnapshot` | No | Nothing | `403` |
| Queue | `submitSnapshot` | Single statement | `ingestion_jobs.payload` | `500`, otherwise `202` |
| Claim | `Worker.processOne` | Yes | job becomes `processing` | worker error |
| Revalidate | `processOne` | Same transaction | Nothing yet | permanent failure for malformed/invalid payload |
| Normalize | `normalizeSnapshot` | Same transaction | sources, target, scan, observations, aggregate graph, evidence, changes, posture, outbox | rollback and retry/fail |
| Finish | `processOne` | Same transaction | job becomes `complete`, payload becomes `NULL` | rollback |
| Commit | `processOne` | Yes | all normalization becomes visible together | worker error |

Answers:

1. `202 Accepted` means validation and durable queueing succeeded; asynchronous normalization has not necessarily completed.
2. The API gives fast feedback and rejects unauthorized or malformed work. The worker revalidates the durable payload at the final trust boundary and protects against invalid queued data or code paths that enqueue elsewhere.
3. Multiple workers can claim different ready rows without blocking on the oldest already-claimed row.
4. After one full miss the source observation remains current and not stale. After two it is stale but current. After three it is removed from current inventory.
5. The aggregate is recomputed from every current source observation. Another source may still support the organization entity.
6. Claiming, sequence update, scan history, source observations, aggregate recomputation, evidence, misses, posture, changes/outbox, cleanup, and marking the job complete share the worker transaction.

Malformed JSON and snapshot validation errors are permanent. Some recognizable normalization failures, such as out-of-order sequence or missing source, are also permanent. Other errors retry with exponential delay, up to five attempts.

## Exercise 10

A good explanation is specific enough that another engineer can disagree with it. Example for Exercise 7:

```text
Goal:
Prevent JavaScript variable names containing “require” or “import” from creating framework findings.

Current behavior:
tokenOutsideString accepts substrings, so “requirement” and “important” count as the tokens “require” and “import”.

Root cause or design location:
internal/scanner/repository/scanner.go, tokenOutsideString.

Files changed:
scanner.go and scanner_test.go.

Control-flow change:
A candidate token now proceeds only when both adjacent bytes are outside the JavaScript identifier character set.

Data-model change:
None.

Failure modes:
Could reject valid syntax if the boundary character set is wrong; could retain false positives where a standalone variable named require is not called.

Tests proving it:
False-positive repository fixture plus positive require(...) and import(...) cases; complete repository scanner suite.

Privacy impact:
No new data is collected or serialized.

What I remain unsure about:
Whether a lightweight parser should require a following opening parenthesis.
```

That uncertainty is useful. It tells a reviewer exactly where judgment is still needed.
