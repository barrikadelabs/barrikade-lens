# Barrikade Lens offline learning kit

This kit is a guided route from “I can ask AI to change this repository” to “I can explain, test, debug, and safely change its Go code.”

It was prepared from commit `5807301` on the `learn` branch. The Go modules were downloaded and the full Go test suite passed with network access disabled.

## What success looks like

You do not need to memorize the repository. By the end, aim to be able to:

- name the three Go programs and explain why each exists;
- trace a repository scan from command-line arguments to exported output;
- explain `Snapshot`, `Entity`, `Relationship`, and `Evidence`;
- predict the confidence assigned to a finding;
- write and run a table-driven Go test;
- diagnose a failing test before asking AI for help;
- make a small cross-package change and inspect its complete diff.

## Files in this kit

Read them in this order:

1. [ARCHITECTURE.md](ARCHITECTURE.md) — the system map and its invariants.
2. [REQUEST_FLOW.md](REQUEST_FLOW.md) — one local repository scan, function by function.
3. [GO_GLOSSARY.md](GO_GLOSSARY.md) — Go concepts tied to real files in this repository.
4. [EXERCISES.md](EXERCISES.md) — read, predict, test, debug, and implement.
5. [SOLUTIONS.md](SOLUTIONS.md) — answers and sample implementations. Keep this closed until you have attempted an exercise.

## Offline commands

Run commands from the repository root:

```sh
cd /Users/ishaan/Documents/Barrikade/Repos/barrikade-lens
```

Force Go to use only the downloaded module cache:

```sh
GOPROXY=off go test ./...
```

Run one package or one test:

```sh
GOPROXY=off go test ./internal/scanner/repository
GOPROXY=off go test ./internal/scanner/repository -run TestFrameworkImportsRespectSourceEcosystem -v
```

Compile all three Go programs without installing them:

```sh
GOPROXY=off go build ./cmd/...
```

Run a local repository scan:

```sh
GOPROXY=off go run ./cmd/barrikade-lens scan --scope repo --path . --format human
```

Use Go’s locally installed documentation:

```sh
go doc errors.Is
go doc context.Context
go doc ./pkg/discovery
go doc ./internal/scanner/builder.Builder
```

Inspect only your changes:

```sh
git status --short
git diff
git diff --check
```

Do not run `go clean -modcache` before travelling. That would remove the downloaded dependencies.

## Suggested flight plan

The sessions are deliberately short. Stop when your attention drops.

| Session | Time | Work |
|---|---:|---|
| 1 | 45 min | Read the architecture and redraw it from memory. |
| 2 | 60 min | Follow the repository-scan request flow in the editor. |
| 3 | 45 min | Work through the glossary with `go doc`. |
| 4 | 60–90 min | Complete Exercises 1–4. |
| 5 | 60–90 min | Complete Exercises 5–7. |
| 6 | 60–90 min | Attempt Exercise 8 or 9 and review your diff. |
| Landing | 20 min | Write the system explanation below from memory. |

You can split this across the outward and return flights. Understanding beats completion.

## Learning rules

1. Before running code, write down what you expect to happen.
2. When a test fails, read the first useful failure—not the final summary.
3. Explain a function’s input, output, state change, and failure modes in plain English.
4. Change one idea at a time and run the smallest relevant test.
5. Use the compiler and tests as feedback, not as slot machines.
6. Do not open `SOLUTIONS.md` until you have spent at least fifteen focused minutes on the exercise.
7. If you use AI after the trip, first show it your diagnosis and proposed change.

## Your landing-page explanation

Fill this in without looking at the repository:

> Barrikade Lens discovers ________________________________________________.
>
> The three Go programs are ______________________________________________.
>
> All discovery surfaces produce _________________________________________.
>
> A finding is confirmed when ____________________________________________.
>
> Sensitive data is prevented from leaving a collector by _________________.
>
> A local repository scan travels through _________________________________.
>
> The Hub stores both __________________________________ and ______________.
>
> The part I can now explain best is ______________________________________.
>
> The next part I want to understand is __________________________________.

## What does not work offline

The learning path in this kit needs neither PostgreSQL nor a running Hub. These areas require more setup:

- Hub integration tests need PostgreSQL and `LENS_TEST_DATABASE_URL`.
- Catalog refresh, enrollment, snapshot upload, OIDC, and GitHub App operations need network services.
- The React UI and npm launcher use the separate Node.js dependency tree.

You can still read and trace all of those components offline. The exercises concentrate on the standalone Go path because it gives fast, deterministic feedback.
