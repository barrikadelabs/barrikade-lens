# Go glossary using Barrikade Lens

This is not a complete language guide. It covers the Go features you will repeatedly encounter in this repository.

## Module, package, and import

`go.mod` declares the module:

```go
module github.com/barrikadelabs/barrikade-lens
```

Every `.go` file starts with a package declaration. Files in one directory normally form one package and can use each other’s unexported names.

An uppercase first letter exports a name from its package:

- `discovery.Snapshot` is exported;
- `repository.scanState` is private to the `repository` package.

Go’s `internal` rule prevents outside modules from importing this repository’s `internal/...` packages. `pkg/discovery` is the intentionally reusable contract.

Read:

- `cmd/barrikade-lens/main.go`
- `pkg/discovery/types.go`
- `internal/scanner/repository/scanner.go`

## `var`, `const`, `:=`, and zero values

`var` declares variables. `const` declares compile-time constants. `:=` declares and initializes at least one new local variable.

```go
var snapshot discovery.Snapshot
snapshot, err := repository.Scan(...)
```

The second form uses short declaration. The first form matters when a variable must be assigned in multiple switch branches.

Every Go type has a zero value:

- numbers: `0`;
- booleans: `false`;
- strings: `""`;
- pointers, maps, slices, functions, interfaces, and channels: `nil`;
- structs: every field’s zero value.

This repository often uses an empty ID to mean “the caller did not provide this option; calculate a default.” See `repository.Scan`.

## Struct and composite literal

A struct groups named fields:

```go
type Dependencies struct {
    In  io.Reader
    Out io.Writer
    Err io.Writer
}
```

A composite literal constructs one:

```go
Dependencies{In: os.Stdin, Out: os.Stdout, Err: os.Stderr}
```

Named fields are safer than positional fields when a struct evolves.

Read:

- `internal/cli/root.go`
- `pkg/discovery/types.go`
- `internal/detector/pack.go`

## Function and multiple return values

Go functions commonly return a result and an error:

```go
func Scan(ctx context.Context, options Options) (discovery.Snapshot, error)
```

The caller must handle both. An early `return discovery.Snapshot{}, err` returns the zero-value snapshot with the error.

`_` discards a value:

```go
relative, _ := filepath.Rel(root, path)
```

Discarding an error is a judgment call. Ask whether failure is genuinely impossible, harmless, or already handled elsewhere.

## Method and receiver

A method is a function attached to a type:

```go
func (s *Snapshot) Validate() error
```

`s` is the receiver.

- `*Snapshot` is a pointer receiver. The method can mutate the original object.
- `Snapshot` is a value receiver. The method starts with a copy of the struct value.

`Snapshot.Digest` uses a value receiver because it must not mutate the original. `Snapshot.Normalize` uses a pointer because sorting and trimming are intentional mutations.

Read:

- `pkg/discovery/digest.go`
- `pkg/discovery/validation.go`
- `internal/scanner/builder/builder.go`

## Pointer

`&value` takes an address. `*Type` is a pointer type. Go usually inserts method-call dereferencing automatically.

Pointers are useful for:

- mutating one shared value, as in `MergeSnapshots(target *Snapshot, ...)`;
- distinguishing “not supplied” from a type’s zero value, as in `Enabled *bool`;
- avoiding a large copy.

`nil` pointer access panics, so follow where a pointer can originate and whether it is checked.

Read:

- `pkg/discovery/merge.go`
- `internal/scanner/mcpconfig/parser.go`

## Slice

A slice is a variable-length view over an array:

```go
[]string
[]discovery.Entity
```

Important operations:

```go
items = append(items, item)
for index, item := range items { ... }
copy := append([]Evidence(nil), original...)
```

Slices can share backing storage. `Snapshot.Digest` explicitly copies slices before sorting them so it does not reorder the original snapshot.

`nil` and empty slices often behave alike, but JSON may encode them differently (`null` versus `[]`). `NewTargetSnapshot` initializes graph slices to empty for a stable contract.

## Map

A map stores key/value pairs:

```go
map[string]any
map[string]struct{}
map[discovery.EntityKind]int
```

Reading a missing key returns the value type’s zero value. The two-result form distinguishes missing from present:

```go
value, exists := attributes[key]
```

`map[string]struct{}` is a memory-efficient set because the empty struct occupies no payload space.

Map iteration order is deliberately unspecified. Code sorts derived slices when deterministic output matters.

Read:

- `internal/scanner/builder/builder.go`
- `pkg/discovery/merge.go`
- `internal/exporter/exporter.go`

## `any`, type assertion, and type switch

`any` is an alias for `interface{}` and can hold a value of any type. JSON-like attributes use `map[string]any`.

A type assertion safely asks what is inside:

```go
endpoint, ok := entity.Attributes["endpoint"].(string)
```

A type switch handles several possibilities:

```go
switch typed := value.(type) {
case map[string]any:
case []any:
case string:
}
```

The `ok` result matters. Without it, a failed assertion panics.

Read:

- `pkg/discovery/validation.go`, function `validateAttributes`
- `internal/scanner/mcpconfig/parser.go`, function `Find`
- `internal/exporter/exporter.go`, function `writeCycloneDX`

## Interface

An interface describes behavior rather than storage. A type satisfies it implicitly by implementing its methods.

Examples:

- `io.Reader` and `io.Writer` make CLI input/output replaceable;
- `catalog.Provider` allows HTTP, file, Git, and directory catalog implementations;
- `kubernetes.Interface` allows the controller to use a real or fake Kubernetes client.

There is no `implements` declaration.

Read:

- `internal/cli/root.go`, `Dependencies`
- `internal/catalog/provider.go`, `Provider`
- `internal/kubecontroller/controller.go`

## Error handling

Errors are ordinary values implementing:

```go
type error interface {
    Error() string
}
```

Common patterns:

```go
if err != nil {
    return err
}

return fmt.Errorf("load configuration: %w", err)

if errors.Is(err, os.ErrNotExist) { ... }

var exitError exitError
if errors.As(err, &exitError) { ... }
```

`%w` preserves the underlying error for `errors.Is` and `errors.As`. `%v` only formats it.

Read:

- `internal/cli/root.go`, `ExecuteWith`
- `internal/managed/collector.go`, `Runner.Run`
- `internal/hub/worker.go`, `processOne`

## `defer`

`defer` schedules a call for when the surrounding function returns:

```go
file, err := os.Open(path)
if err != nil { ... }
defer file.Close()
```

It is used for files, HTTP bodies, database transactions, timers, and cancellation functions.

Deferred calls run in last-in-first-out order. In long loops, deferring inside every iteration can retain resources until the whole function returns.

## Closure

A closure is a function value that captures surrounding variables.

The Cobra `RunE` handlers capture flag variables declared in `newScanCommand`. `managed.Runner.Run` defines `scanAndUpload`, which captures configuration, the pack, the client, and `lastDigest`.

Closures are powerful but can hide inputs. When tracing one, list every captured variable.

Read:

- `internal/cli/root.go`, `newScanCommand`
- `internal/managed/collector.go`, `Runner.Run`

## Variadic parameter

A variadic parameter accepts zero or more values:

```go
func (b *Builder) AddEntity(..., refs ...string) string
```

Inside the function, `refs` is a slice. To pass an existing slice as individual arguments, use `refs...`.

## `context.Context`

Context carries cancellation and deadlines across call boundaries. It should normally be the first parameter and is not stored indefinitely in a struct.

The repository scanner checks:

```go
select {
case <-ctx.Done():
    return ctx.Err()
default:
}
```

HTTP and database calls receive the request context so work stops when the request is cancelled.

Do not use `context.Background()` inside a request path merely to ignore cancellation. A deliberate exception is a bounded graceful-shutdown context after the root context has already been cancelled.

Read:

- `internal/scanner/repository/scanner.go`, `Scan`
- `cmd/lens-hub/main.go`, `run`
- `internal/hub/server.go`

## Goroutine and channel

`go f()` starts `f` concurrently in a goroutine.

`cmd/lens-hub/main.go` starts workers and the HTTP server concurrently, then receives from either:

- the cancellation channel `ctx.Done()`;
- an error channel fed by those goroutines.

Channels communicate values and synchronize goroutines:

```go
errChannel := make(chan error, 5)
go func() { errChannel <- worker.Run(ctx) }()
```

The buffer size prevents the first few senders from blocking immediately during shutdown.

## `select`

`select` waits on multiple channel operations. It is the concurrency equivalent of a switch.

`managed.Runner.Run` selects among:

- context cancellation;
- filesystem events and watcher errors;
- debounce and maximum-delay timers;
- periodic process reconciliation;
- periodic full reconciliation.

Only one ready case is chosen per iteration.

## Timer and ticker

- `time.NewTicker` emits repeatedly until stopped.
- `time.NewTimer` emits once and may be reset.

Always consider cleanup (`Stop`), drained channels, and what cancellation should do. The managed collector’s debounce logic is a useful nontrivial example.

## JSON/YAML tags

Tags control serialized field names and optional behavior:

```go
AccessToken string `json:"access_token,omitempty"`
```

`omitempty` omits a zero-valued field. Tags do not validate content; validation is separate.

Detector structs have both `yaml` and `json` tags because packs may be represented in either form.

## Embedded file

`//go:embed` compiles file content into the binary:

```go
//go:embed builtin.yaml
var builtinData []byte
```

The detector pack and SQL migrations remain available when the compiled binary runs without the source checkout.

Read:

- `internal/detector/builtin.go`
- `internal/hub/database.go`

## Generic function

This repository uses a small generic helper:

```go
func copyMap[T ~string](source map[string]T) map[string]T
```

`T ~string` permits types whose underlying type is `string`. One implementation can copy `map[string]string` and compatible named-string maps.

Read `internal/kubecontroller/controller.go`.

## Filesystem paths

Use `filepath` for operating-system paths and `path` for slash-separated logical paths.

Important functions here:

- `filepath.Abs` establishes the scan root;
- `filepath.Rel` creates a privacy-safe relative locator;
- `filepath.Clean` normalizes a path;
- `filepath.ToSlash` creates portable serialized locators;
- `filepath.FromSlash` creates platform-native test fixture paths;
- `filepath.WalkDir` performs the bounded repository walk.

String-prefix checks alone are usually unsafe for deciding whether a filesystem path is inside another path.

## Testing

Go discovers functions named `TestXxx(t *testing.T)` in `_test.go` files.

Useful patterns in this repository:

- `t.TempDir()` creates an automatically removed temporary directory;
- `t.Helper()` makes failure lines point at the caller of a helper;
- `t.Run(name, func(t *testing.T) {...})` creates table-driven subtests;
- `t.Fatal` stops the current test;
- `t.Errorf` reports a failure and continues;
- fuzz tests repeatedly generate input around an invariant.

Read:

- `internal/scanner/repository/scanner_test.go`
- `pkg/discovery/validation_test.go`
- `pkg/discovery/privacy_test.go`

## Database transaction

The Hub uses `pgx.Tx`. The usual pattern is:

```go
tx, err := pool.BeginTx(ctx, pgx.TxOptions{})
if err != nil { ... }
defer tx.Rollback(ctx)
// statements
return tx.Commit(ctx)
```

The deferred rollback is harmless after a successful commit. It protects every earlier return path.

`FOR UPDATE SKIP LOCKED` is SQL, not Go: concurrent workers lock different pending queue rows instead of waiting for the same one.

## A reading checklist for any function

Ask:

1. What package owns it?
2. Which arguments are inputs, and which pointers may be mutated?
3. What are the zero-value/default behaviors?
4. What state is captured from an outer closure?
5. Which errors stop the operation, and which become partial coverage?
6. Which resources are deferred?
7. Can cancellation reach it?
8. Which test proves its main invariant?
