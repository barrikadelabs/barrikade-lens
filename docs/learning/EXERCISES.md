# Offline exercises

Work in order. Commit after each coding exercise if you want easy checkpoints. All commands assume the repository root.

Do not open `SOLUTIONS.md` until you have attempted the exercise.

## Exercise 0: prove the offline baseline

Time: 10 minutes

Predict whether each command needs the internet, then run it:

```sh
GOPROXY=off go test ./...
GOPROXY=off go build ./cmd/...
GOPROXY=off go run ./cmd/barrikade-lens scan --scope repo --path . --format human
```

Record:

- number and kinds of entities reported by the local scan;
- number of checked locations;
- whether coverage is complete or partial;
- why test output says `[no test files]` for the three `cmd` packages.

No code changes.

## Exercise 1: reconstruct the architecture

Time: 30–45 minutes

Without looking at `ARCHITECTURE.md`, draw:

```text
three inputs → shared graph → two destinations
```

Then find one real file for every arrow.

Answer:

1. Which package is the shared contract?
2. Which package turns observations into confidence-rated graph objects?
3. Which program can work fully offline?
4. Which component owns omission/staleness behavior?
5. Why are source-specific observations stored separately from `entities`?

No code changes.

## Exercise 2: predict a repository scan

Time: 45–60 minutes

Read only these functions at first:

- `repository.Scan`
- `scanState.inspect`
- `scanState.detectAgent`
- `builder.AddEvidence`
- `builder.AddEntity`
- `builder.Finish`

For this imaginary repository:

```text
fixture/
├── package.json
├── AGENTS.md
└── agents/
    └── support.yaml
```

Contents:

```json
{"dependencies":{"@langchain/core":"1.0.0"}}
```

```markdown
# Instructions
Run tests before committing.
```

```yaml
name: Support
model: example-model
```

Predict:

- entity kinds and names;
- relationships;
- confidence of each entity;
- evidence family for each file;
- which source bodies appear in the serialized snapshot.

Now create an equivalent test using `t.TempDir` and `writeFixture` in `internal/scanner/repository/scanner_test.go`. Assert your predictions. Run:

```sh
GOPROXY=off go test ./internal/scanner/repository -run TestLearningFixture -v
```

Keep or remove the test afterward; either is fine on the learning branch.

## Exercise 3: write a table-driven exporter test

Time: 30–45 minutes

In `internal/exporter/exporter_test.go`, add `TestValidFormat`.

It must test these cases:

| Input | Expected |
|---|---|
| `human` | true |
| `json` | true |
| `ndjson` | true |
| `cyclonedx` | true |
| empty string | false |
| `xml` | false |
| `JSON` | false |

Requirements:

- use one slice of test cases;
- use `t.Run` for every case;
- make the failure display input, actual value, and expected value.

Run:

```sh
GOPROXY=off go test ./internal/exporter -run TestValidFormat -v
```

Before checking the solution, explain why `JSON` is false.

## Exercise 4: prove the confidence rule

Time: 30–45 minutes

In `internal/scanner/builder/builder_test.go`, add a test proving:

> Two high-specificity observations from the same evidence family leave an entity `likely`, not `confirmed`.

Construct a snapshot and builder as existing tests do. Add two evidence records with:

- different methods and locators;
- the same `Family`;
- `Specificity: "high"`;
- no authoritative flag.

Add both refs to one entity and assert its confidence.

Then change the second family to a different value, rerun the test, and explain why it now fails. Restore the intended test.

Run:

```sh
GOPROXY=off go test ./internal/scanner/builder -run TestSameFamily -v
```

## Exercise 5: cancellation as an input

Time: 30–45 minutes

In `internal/scanner/repository/scanner_test.go`, add a test that:

1. creates a temporary repository with one interesting file;
2. creates and immediately cancels a context;
3. calls `Scan`;
4. asserts `errors.Is(err, context.Canceled)`.

You will need the standard-library `errors` import.

Run:

```sh
GOPROXY=off go test ./internal/scanner/repository -run TestRepositoryScanHonorsCanceledContext -v
```

Questions:

- Why is `errors.Is` better than comparing error strings?
- At which point in `Scan` is cancellation first checked?
- Does the scanner return a partial snapshot or an error?

## Exercise 6: safe refactoring

Time: 45–60 minutes

`writeHuman` counts entities by kind inline. Extract that loop into:

```go
func countEntityKinds(snapshot discovery.Snapshot) map[discovery.EntityKind]int
```

Requirements:

- `writeHuman` must use the helper;
- output must not change;
- add a focused unit test containing two agents and one runtime;
- run the existing exporter tests before and after;
- inspect `git diff` and confirm that no formatting behavior changed.

Run:

```sh
GOPROXY=off go test ./internal/exporter
git diff --check
```

Explain why returning a new map is safer than returning shared package state.

## Exercise 7: diagnose and fix a false positive

Time: 60–90 minutes

`tokenOutsideString` currently recognizes a substring, not a complete identifier. Prove whether this JavaScript line is incorrectly treated as an import:

```js
const requirement = "@langchain/core"
```

First add a failing repository-scanner test named:

```text
TestJavaScriptIdentifiersContainingImportKeywordsAreNotImports
```

The test should scan a temporary `main.js` containing both:

```js
const requirement = "@langchain/core"
const important = "ai"
```

It should assert that no framework entity is produced.

Then fix the smallest appropriate function. A valid token must not have an ASCII letter, digit, `_`, or `$` immediately before or after it. Preserve real matches such as:

```js
const sdk = require("@langchain/core")
const sdk = import("@langchain/core")
```

Add direct table-driven coverage for the token helper or repository-level fixtures for both true and false cases.

Run:

```sh
GOPROXY=off go test ./internal/scanner/repository
GOPROXY=off go test ./...
```

Before editing production code, write a two-sentence diagnosis naming the function and the missing condition.

## Exercise 8: a small cross-package feature

Time: 60–90 minutes

Add `jsonl` as an alias for `ndjson`.

Acceptance criteria:

- `exporter.ValidFormat("jsonl")` returns true;
- `exporter.Write(..., Format("jsonl"))` produces the same record sequence as NDJSON;
- CLI help and the invalid-format error mention `jsonl`;
- existing formats behave identically;
- tests cover validity and output;
- the complete Go suite passes offline.

Find every place with:

```sh
rg 'ndjson|ValidFormat|FormatNDJSON' internal README.md
```

Do not blindly replace text. Decide which matches define behavior, which define user-facing documentation, and which are unrelated tests.

Run:

```sh
GOPROXY=off go test ./internal/exporter ./internal/cli
GOPROXY=off go test ./...
git diff --check
```

Note: `internal/cli` currently has no tests. The minimum acceptable implementation tests the exporter thoroughly and verifies CLI wording by inspection. A stronger implementation adds a CLI test using `ExecuteWith` and in-memory buffers.

## Exercise 9: trace Hub ingestion without running PostgreSQL

Time: 60–90 minutes

No implementation is required.

Start at `Server.submitSnapshot` in `internal/hub/server.go` and finish at the end of `normalizeSnapshot` in `internal/hub/worker.go`.

Create a table with:

| Stage | Function | Transaction? | Data written | Failure result |
|---|---|---|---|---|

Include:

- authentication and scope;
- JSON body limit and decoding;
- schema and snapshot validation;
- organization/source/target checks;
- queue insertion;
- job claiming;
- sequence handling;
- source observations and organization aggregates;
- evidence history;
- full-snapshot misses;
- posture and change/webhook updates;
- successful raw-payload deletion;
- retry versus permanent failure.

Then answer:

1. Why does the HTTP handler return `202 Accepted`?
2. Why is the snapshot validated both before and inside the worker?
3. Why is `FOR UPDATE SKIP LOCKED` useful with multiple workers?
4. What happens after one, two, and three full misses?
5. Why can a source observation disappear while the organization entity remains?
6. Which operations share one transaction?

## Exercise 10: explain a change before asking AI

Time: 20 minutes

Choose one change you made above and write:

```text
Goal:
Current behavior:
Root cause or design location:
Files changed:
Control-flow change:
Data-model change:
Failure modes:
Tests proving it:
Privacy impact:
What I remain unsure about:
```

Only after completing this explanation, ask AI to review your work. Give it the explanation and request that it challenge incorrect assumptions rather than rewrite the solution immediately.

## Final self-test

You are ready to leave the kit when you can answer these without opening a file:

1. What makes an artifact authoritative?
2. Why are IDs organization-scoped?
3. Where is confidence calculated?
4. Where is the final privacy validation boundary?
5. What is the difference between `possible`, `likely`, and `confirmed`?
6. Why does `Snapshot.Digest` copy slices?
7. How does a canceled context stop a repository walk?
8. How would you run one package’s tests with the network disabled?
9. How would you prove that an AI-generated scanner change does not leak fixture content?
10. Which part of the system would you inspect first for an incorrect local scan result?
