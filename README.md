<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-yaml/brand/main/social/go-ruby-yaml-yaml.png" alt="go-ruby-yaml/yaml" width="720"></p>

# yaml — go-ruby-yaml

[![Docs](https://img.shields.io/badge/docs-mkdocs--material-DC2626)](https://go-ruby-yaml.github.io/docs/)
[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue)](LICENSE)
[![Go](https://img.shields.io/badge/go-1.26.4%2B-00ADD8)](https://go.dev/dl/)
[![Coverage](https://img.shields.io/badge/coverage-100%25-1a7f37)](#tests--coverage)
[![yaml-test-suite](https://img.shields.io/badge/yaml--test--suite-402%2F402-1a7f37)](https://github.com/yaml/yaml-test-suite)

**A pure-Go (no cgo) reimplementation of Ruby's [Psych](https://docs.ruby-lang.org/en/master/Psych.html)
YAML emitter and loader** — the deterministic, interpreter-independent core of
MRI 4.0.5's `Psych.dump` / `Psych.load`. It serialises a tree of Ruby values to a
Psych-compatible YAML document and parses one back, so `Load(Dump(x))` round-trips
the structures Ruby programs (and Puppet's `state.yaml` / `last_run_summary.yaml`)
persist — **without any Ruby runtime**.

It is the YAML backend for
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby), but is a
**standalone, reusable** module with no dependency on the Ruby runtime — a sibling
of [go-ruby-regexp](https://github.com/go-ruby-regexp/regexp) (the Onigmo engine)
and [go-ruby-erb](https://github.com/go-ruby-erb/erb) (the ERB compiler).

> **What it is — and isn't.** Emitting and parsing YAML for the Ruby value model
> (scalar typing, block/flow layout, anchors/aliases, the `!ruby/object:` tag
> grammar) is fully deterministic and needs **no interpreter**, so it lives here
> as pure Go. Binding the documents to live Ruby objects — instantiating a class,
> reading an object's instance variables — is the host's job; this library hands
> back a small, explicit value model (`*Object`, `*Range`, `Symbol`, …) the host
> maps to and from its own objects.

## Features

Faithful port of Psych's emit + load, validated against the `ruby` binary on
every supported platform:

- **Block + flow** mappings and sequences, with Psych's default layout (a block
  sequence under a key aligns its dashes with the key; nested mappings indent two
  deeper; a dash child continues on the dash line).
- **Every scalar style** — plain, single-quoted, double-quoted (with the `\n \t
  \r \0 \xNN \" \\` escapes), and literal (`|` / `|-` / `|+`) and folded (`>`)
  block scalars, indent-correct at any depth.
- **Psych implicit typing** — `null` / `~`, booleans, integers (decimal, `0x`
  hex, `0o` octal, `0b` binary, `_` separators, and big integers), floats
  (`.inf` / `-.inf` / `.nan`, exponents), and ISO-8601 timestamps.
- **Symbols** — the bare `:name` form and the `!ruby/symbol` tag.
- **Anchors & aliases** — a value shared (or cyclic) in the graph is emitted once
  behind `&N` and referenced thereafter with `*N`; the loader resolves them.
- **`!ruby/object:Class`** mappings of instance variables (deterministic key
  order — host-supplied `Order`, else lexicographic), plus `!ruby/range`,
  `!ruby/class` / `!ruby/module`, and `!ruby/regexp`.
- **Complex / nil mapping keys** via the explicit `? key` / `: value` form.
- **Document markers** (`---`, `...`), comments, and `#coding` headers.

CGO-free, dependency-free, **100% test coverage**, `gofmt` + `go vet` clean, and
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x).

## Relationship to gopkg.in/yaml.v3

The obvious question — *why hand-roll a YAML parser instead of layering the Ruby
value model over the reference [`gopkg.in/yaml.v3`](https://pkg.go.dev/gopkg.in/yaml.v3)?*
— was answered by a **control run** (yaml.v3 v3.0.1) that fed the reference parser's
`Node` tree into this package's own scalar-resolution and `!ruby/*` tag mapping, then
replayed the emitter corpus and the full `yaml/yaml-test-suite` (402 tests). The
reference is a spec-compliant **YAML 1.2** implementation; Psych is bug-for-bug
**YAML 1.1** — and the two diverge in ways that break the load-bearing contract:

- **The emitter cannot move.** `yaml.Marshal(2.0)` and `yaml.Marshal(2)` both emit
  `"2"` — yaml.v3 has no way to keep a Ruby `Float 2.0` distinct from `Integer 2`,
  so a persisted `Float` would silently become an `Integer` on the next round-trip.
  This package's emitter writes `2.0` vs `2`, which is exactly what rbgo's
  `require "yaml"` state / run-summary persistence depends on.
- **No Ruby value model.** yaml.v3 decodes `:name` to the String `":name"` (no
  `Symbol`) and has no `!ruby/object:` / `!ruby/range` reconstruction.
- **The parser cannot move either.** Swapping the hand-rolled block parser for
  yaml.v3 changed **115 accept/reject verdicts** on the suite — **61 regressions**
  against the required Psych verdict versus 54 fixes, a net conformance loss that
  also breaks the shrink-only ratchet. yaml.v3 *rejects* documents Psych accepts (a
  `%YAML 1.2` directive, a nil-keyed explicit mapping) and *accepts* malformed
  block structure Psych rejects (a stray flow close, junk after a flow collection),
  in both directions, so no fallback combinator recovers parity.

The reference round-trips **100 %** of *this* emitter's output — that equivalence is
real and reassuring — but it is not a drop-in replacement for the Psych-faithful
parser or emitter. These invariants are pinned by `TestPsychModelInvariants`
(`psychmodel_invariants_test.go`); see it before proposing a wrap. This mirrors the
sibling verdict for [go-ruby-hcl2](https://github.com/go-ruby-hcl2/hcl2) (the Ruby
value model does not fit `zclconf/go-cty`).

## Install

```sh
go get github.com/go-ruby-yaml/yaml
```

## Usage

```go
package main

import (
	"fmt"

	"github.com/go-ruby-yaml/yaml"
)

func main() {
	// Build a Ruby value tree from the package's value model.
	m := yaml.NewMap()
	m.Set(yaml.Symbol("checked"), true)
	m.Set("hosts", []any{"web", "db"})
	m.Set("range", &yaml.Range{Begin: 1, End: 5})

	doc, _ := yaml.Dump(m) // Psych.dump
	fmt.Print(doc)
	// ---
	// :checked: true
	// hosts:
	// - web
	// - db
	// range: !ruby/range
	//   begin: 1
	//   end: 5
	//   excl: false

	v, _ := yaml.Load(doc) // Psych.load — mappings come back as *yaml.Map
	fmt.Printf("%T\n", v)  // *yaml.Map
}
```

## Ruby value model

YAML round-trips an `any` drawn from a small, fixed set of Go types, so a host can
map its own object graph to and from this package:

| Ruby             | Go (Dump accepts)                | Go (Load returns)   |
| ---------------- | -------------------------------- | ------------------- |
| `nil`            | `nil`                            | `nil`               |
| `true` / `false` | `bool`                           | `bool`              |
| `Integer`        | `int`, `int64`, `*big.Int`       | `int64` / `*big.Int`|
| `Float`          | `float64`, `float32`             | `float64`           |
| `String`         | `string`                         | `string`            |
| `Symbol`         | `yaml.Symbol`                    | `yaml.Symbol`       |
| `Array`          | `[]any`                          | `[]any`             |
| `Hash`           | `*yaml.Map`, `map[string]any`, `map[Symbol]any` | `*yaml.Map` (ordered) |
| `Time`           | `time.Time`                      | `time.Time`         |
| `Range`          | `*yaml.Range`                    | `*yaml.Range`       |
| object           | `*yaml.Object`                   | `*yaml.Object`      |
| `Class`/`Module` | `yaml.Class` / `yaml.Module`     | `yaml.Class` / `yaml.Module` |
| `Regexp`         | `*yaml.Regexp`                   | `*yaml.Regexp`      |

A plain Go map is emitted in sorted-key order; a `*yaml.Map` preserves insertion
order, and `Load` always returns mappings as `*yaml.Map` so key order round-trips.

## API

```go
// Dump serialises a Ruby value to a Psych-compatible document (Psych.dump /
// Object#to_yaml). A value outside the model returns an error.
func Dump(v any, opts ...Option) (string, error)

// Load parses a Psych-compatible document (Psych.load / YAML.load). It applies
// NO allow-list and will materialise any class the document names: it is
// Psych.unsafe_load's counterpart.
func Load(s string) (any, error)

// SafeLoad parses like Load, then enforces Psych.safe_load's restriction. It
// ALWAYS restricts: with no options it permits no class at all, which is
// Psych.safe_load's own default (permitted_classes: []). The restriction covers
// everything Psych's class loader gates -- Symbol (values and keys), time.Time,
// Range, Regexp and the class named by a !ruby/class tag -- not just
// !ruby/object:. An unpermitted class is reported as a *DisallowedClassError;
// it is never degraded to a plain mapping.
func SafeLoad(s string, opts ...Option) (any, error)

func WithPermittedClasses(names ...string) Option // Psych permitted_classes:
func WithPermittedSymbols(names ...string) Option // Psych permitted_symbols:
func WithAliases(allowed bool) Option             // Psych aliases: (default false)

// SafeLoad's refusals. Each message is its Psych exception's own, so a host
// binding can surface it verbatim.
type DisallowedClassError   struct { Name   string } // Psych::DisallowedClass
type AliasesNotEnabledError struct{}                 // Psych::AliasesNotEnabled
type AnchorNotDefinedError  struct { Anchor string } // Psych::AnchorNotDefined

type Symbol string
type Class  string
type Module string
type Regexp struct { Source, Flags string }
type Range  struct { Begin, End any; Exclusive bool }
type Object struct { Class string; IVars map[string]any; Order []string }
type Map    struct { /* insertion-ordered Hash */ }
func NewMap() *Map
func (m *Map) Set(key, val any)
func (m *Map) Get(key any) (any, bool)
func (m *Map) Pairs() []Pair
func (m *Map) Len() int
```

## Tests & coverage

The loader is validated against the upstream
[yaml-test-suite](https://github.com/yaml/yaml-test-suite) on its accept/reject
axis and passes **all 402/402 tests** — **308/308 well-formed documents load** and
**94/94 ill-formed inputs are rejected** (0 panics, 0 known gaps). Every case is
run on every lane and the pass rate is held by a ratchet test that fails on any
regression.

The suite pairs those deterministic, ruby-free tests (which alone hold coverage at
100%, so the qemu cross-arch and Windows lanes pass the gate) with a **differential
MRI oracle**: a wide corpus is dumped here and parsed by the system `ruby`
(`Psych.parse` + `YAML.unsafe_load`), and MRI-dumped documents are loaded here —
round-tripping anchors, `!ruby/object`, `Time`, big integers, and ranges in both
directions. The oracle scripts `$stdout.binmode` so Windows text-mode never
pollutes the bytes, and skip themselves where `ruby` is absent.

```sh
COVERPKG=$(go list ./... | paste -sd, -)
go test -race -coverpkg="$COVERPKG" -coverprofile=cover.out ./...
go tool cover -func=cover.out | tail -1   # 100.0%
```

## License

BSD-3-Clause — see [LICENSE](LICENSE). Copyright the go-ruby-yaml/yaml authors.

## WebAssembly

Being pure Go (CGO=0), this library also compiles to **WebAssembly** — both
`GOOS=js GOARCH=wasm` (browser / Node.js) and `GOOS=wasip1 GOARCH=wasm` (WASI).
CI builds both targets on every push, alongside the six 64-bit native/qemu arches.

```sh
GOOS=js     GOARCH=wasm go build ./...   # browser / Node
GOOS=wasip1 GOARCH=wasm go build ./...   # WASI (wasmtime, wasmer, wasmedge, …)
```
