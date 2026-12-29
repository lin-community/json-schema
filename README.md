# json-schema

English | [简体中文](README.zh-CN.md)

Pure-Lin **JSON Schema Draft 2020-12** compiler and validator with a Flat Arena, precompiled regex patterns, bounded error collection, and deterministic structured diagnostics.

Requires Lin `>=0.22.0-rc.1`. Dependencies: `lin-community/regex >=0.1.1`.

## Features

- **Compile / Validate separation**: `Compile` parses the schema once, validates schema keywords, precompiles every `pattern` / `patternProperties` regex (using a zero-allocation `@NoGC` `FastRegex` NFA bitset matcher for anchored ASCII patterns, falling back to `lin-community/regex` otherwise), and stores all schema nodes in a flat `List[SchemaNode]` arena linked by `I32` node indices.
- **Immutable shareable result**: `CompiledSchema` is fully read-only by convention after compilation and is shared lock-free across coroutines.
- **Draft 2020-12 Core + Validation subset**:
  - Boolean schemas (`true` / `false`), `type` (single name or array; strict `integer` vs `number` rule: `Int` always matches `integer`, finite `Float` matches `integer` only when it has no fractional part, so `1.0` passes and `1.5` / `1.0000000000000002` fail), `enum`, `const`.
  - Numeric: `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf` (compile-time rejects `multipleOf <= 0`; exact integer path and floating decimal tolerance so `0.3` is a multiple of `0.1` and `0.0075` of `0.0001`).
  - String: `minLength` / `maxLength` counted in **UTF-8 Unicode code points** (`minLength: 2` matches `"你好"`), `pattern` via precompiled regex, optional `format` assertions.
  - Array: `prefixItems`, `items` (including `items: false`), `minItems`, `maxItems`, `uniqueItems` (deep JSON equality with hash buckets), `contains`, `minContains`, `maxContains`.
  - Object: `properties`, `patternProperties`, `additionalProperties`, `required`, `minProperties`, `maxProperties`, `propertyNames`, `dependentRequired`, `dependentSchemas` (properties compiled in sorted order for deterministic paths and binary lookup).
  - Combinators: `allOf`, `anyOf`, `oneOf`, `not`, `if` / `then` / `else`.
  - Local references: `$defs` / `definitions` with RFC 6901 JSON Pointer `$ref` (`~0` / `~1` escapes, percent-encoded fragment decoding), structural recursion and runtime depth/ref-hop guards. Pure-ref cycles are rejected with `.CycleDetected`; indirect recursion through combinators is controlled at runtime with `.LimitExceeded`.
- **No remote fetching (SSRF-safe by construction)**: non-local `$ref` URIs are never fetched over HTTP or from the filesystem; they must be explicitly registered in a `SchemaRegistry` by the caller, otherwise compilation returns `.UnresolvedRef`.
- **Structured validation errors**: `ValidationResult { valid, errors }` with `ValidationError { instancePath, schemaPath, keyword, message }` using RFC 6901 escaped instance paths (e.g. `/users/3/email`, `/a~1b`).
- **Two execution modes**: default `CollectAll` (up to `limits.maxErrors`, default 64) and `failFast` (stop on first error; fast rejection path).
- **Optional format assertions**: `email`, `uuid`, `date`, `date-time`, `uri`, `ipv4`, `ipv6` implemented in pure Lin with `@NoGC` hot paths; enabled with `assertFormat: true` (Draft 2020-12 default is annotation-only).
- **Hard resource budgets**: `SchemaLimits` checked before JSON parse, node allocation, regex compilation, recursion, and quadratic `uniqueItems` work; duplicate JSON keys are rejected through strict `std.json`.

## Recent Changes (`0.1.5`)

- **Compact `FastNode` + Split Side-Tables**: Precomputes compact 36-byte `FastNode` entries plus split `NumRule`/`StrRule`/`ArrRule`/`ObjRule`/`CombRule` tables, fused `required` + `properties` lookups (cutting object hash lookups in half), cost-tier property ordering, and string-only `enum` fast paths (**2.15×–2.90×** faster validation).
- **O(n) Bit-Parallel `FastRegex`**: Precomputes a 128-entry `U64` transition bitmask table per anchored ASCII pattern (4 CPU instructions per byte, zero inner state loop).
- **Stack Path Tracking & Zero-Alloc APIs (`0 breaking`)**: Added `IsValid`, `IsValidWith`, `IsValidJson`, and `ValidateInto` (`0 B / 0 allocs` on valid instances), SIMD `CountCodePoints`, streaming zero-alloc FNV-1a `JsonValueHash`, and homogeneous string/int `uniqueItems` fast paths (**5.24×** faster `uniqueItems` on 200 items).

## Benchmarks

Apple Silicon (`aarch64-macos`), `Lin 0.22.0-rc.1` (`--opt speed`):

| Workload | `json-schema 0.1.4` | `json-schema 0.1.5` | Speedup | Allocs (`0.1.5`) |
| --- | ---: | ---: | ---: | ---: |
| `BenchValidateSmallObjectValid` | 2.8 us (`604 B / 3`) | **1.3 us** (`IsValid` **1.1 us**) | **2.15×** *(2.55× `IsValid`)* | `49 B / 1` (`0 B / 0` `IsValid`/`Into`) |
| `BenchValidateFailFastInvalid` | 2.7 us (`1.2 KB / 10`) | **963.4 ns** | **2.80×** | `383 B / 5` |
| `BenchValidate1000ArrayItems` | 2.5 ms (`48.6 MB/s`) | **1.1 ms** (`IsValid` **1.0 ms**, `115.7 MB/s`) | **2.27×** *(2.50× `IsValid`)* | **`0 B / 0`** |
| `BenchValidateSmallObjectNoPattern` | 2.3 us (`610 B / 3`) | **1.1 us** | **2.09×** | `48 B / 1` |
| `Validate` (`uniqueItems`, 200 strings) | 159.1 us | **30.4 us** | **5.24×** | — |

## Installation

```toml
[dependencies]
json_schema = { pkg = "lin-community/json-schema", version = "0.1.5" }
```

Or with the CLI: `lin add lin-community/json-schema --as json_schema`, then:

```lin
import json_schema
```

## Quick Start

```lin
import json_schema
import std.json

pub fun Main() {
	let schemaJson = "{\"type\":\"object\",\"required\":[\"name\",\"age\"],\"properties\":{\"name\":{\"type\":\"string\",\"minLength\":2,\"maxLength\":40},\"age\":{\"type\":\"integer\",\"minimum\":18,\"maximum\":120}}}"
	let compiled = match json_schema.Compile(schemaJson) {
		.Ok(c) => c
		.Err(e) => {
			Println("schema error: " + e.ToString())
			return
		}
	}

	match json_schema.ValidateJson(compiled, "{\"name\":\"Lin\",\"age\":34}") {
		.Ok(r) => Println("valid=" + r.IsValid().ToString())
		.Err(e) => Println("validation error: " + e.ToString())
	}

	// One-line convenience for scripts and tests:
	match json_schema.ValidateText("{\"type\":\"integer\"}", "42") {
		.Ok(r) => Println("text valid=" + r.valid.ToString())
		.Err(e) => Println("error: " + e.ToString())
	}

	// Parse an instance value once, validate many times:
	match json.Parse("{\"name\":\"A\",\"age\":12}") {
		.Ok(value) => {
			let opts = json_schema.ValidateOptions{ failFast: true }
			match json_schema.ValidateWith(compiled, value, opts) {
				.Ok(r) => Println("valid=" + r.valid.ToString() + " errs=" + r.ErrorCount().ToString())
				.Err(e) => Println("error: " + e.ToString())
			}
		}
		.Err(_) => {}
	}
}
```

## Public API

- Compilation:
  - `Compile(schemaJson: String) -> CompiledSchema ! SchemaError`
  - `CompileWithLimits(schemaJson: String, limits: SchemaLimits) -> CompiledSchema ! SchemaError`
  - `CompileValue(schema: json.JsonValue) -> CompiledSchema ! SchemaError`
  - `CompileValueWithLimits(schema: json.JsonValue, limits: SchemaLimits) -> CompiledSchema ! SchemaError`
  - `CompileWithRegistry(schemaJson: String, registry: SchemaRegistry) -> CompiledSchema ! SchemaError`
  - `CompileWithRegistryAndLimits(schemaJson: String, registry: SchemaRegistry, limits: SchemaLimits) -> CompiledSchema ! SchemaError`
  - `CompileValueWithRegistry(schema: json.JsonValue, registry: SchemaRegistry) -> CompiledSchema ! SchemaError`
- Validation:
  - `Validate(compiled: CompiledSchema, value: json.Value) -> ValidationResult ! SchemaError`
  - `ValidateWith(compiled: CompiledSchema, value: json.Value, opts: ValidateOptions) -> ValidationResult ! SchemaError`
  - `ValidateInto(compiled: CompiledSchema, value: json.Value, opts: ValidateOptions, errors: List[ValidationError]) -> Bool ! SchemaError`
  - `IsValid(compiled: CompiledSchema, value: json.Value) -> Bool ! SchemaError`
  - `IsValidWith(compiled: CompiledSchema, value: json.Value, opts: ValidateOptions) -> Bool ! SchemaError`
  - `IsValidJson(compiled: CompiledSchema, jsonText: String) -> Bool ! SchemaError`
  - `ValidateJson(compiled: CompiledSchema, jsonText: String) -> ValidationResult ! SchemaError`
  - `ValidateJsonWith(compiled: CompiledSchema, jsonText: String, opts: ValidateOptions) -> ValidationResult ! SchemaError`
  - `ValidateText(schemaJson: String, jsonText: String) -> ValidationResult ! SchemaError`
- Types and options:
  - `CompiledSchema { nodes, regexes, root, limits }`, `SchemaNode`, `SchemaRegistry` (`New`, `Add`, `AddJson`, `Get`, `Len`)
  - `SchemaLimits` (`Default()`), `ValidateOptions` (`Default()`, `FailFast()`, `WithFormatAssertions()`)
  - `ValidationResult` (`valid`, `errors`, `IsValid()`, `ErrorCount()`), `ValidationError`, `SchemaError`, `SchemaErrorKind`, `FormatKind`
- Pointer and equality helpers:
  - `EncodeToken`, `DecodeToken`, `ParsePointer`, `FormatPointer`, `ResolvePointer`, `PercentDecode`, `JsonDeepEqual`, `JsonValueHash`
- Format validators:
  - `ParseFormatKind`, `ValidateFormat`, `IsValidEmail`, `IsValidUuid`, `IsValidDate`, `IsValidDateTime`, `IsValidUri`, `IsValidIpv4`, `IsValidIpv6`

## Limits and Security

| Limit / option | Default | Behavior |
| :--- | :---: | :--- |
| `maxSchemaBytes` | `4194304` (4 MiB) | Checked before schema JSON parsing / registry `AddJson` |
| `maxNodes` | `4096` | Checked before pushing each Flat Arena node |
| `maxEvalDepth` | `128` | Applied to schema JSON parse depth, compile nesting, and runtime evaluation depth |
| `maxRefHops` | `64` | Applied to `$ref` chains during compilation and runtime ref hops |
| `maxErrors` | `64` | Validation error list is truncated; result stays `valid = false` |
| `maxUniqueItemsCheck` | `10000` | Longer arrays with `uniqueItems: true` return `.LimitExceeded` |
| `maxRegexBytes` | `1024` | Longer `pattern` / `patternProperties` regex keys return `.LimitExceeded` |
| `ValidateOptions.failFast` | `false` | Default collects all errors; `true` stops after first error |
| `ValidateOptions.assertFormat` | `false` | Format remains annotation-only until enabled |

Remote `$ref` policy:

```lin
import json_schema
import std.json

pub fun Main() {
	// Rejected by default (no HTTP/filesystem fetch, SSRF-safe):
	match json_schema.Compile("{\"$ref\":\"http://169.254.169.254/latest/meta-data\"}") {
		.Ok(_) => Println("unexpected")
		.Err(e) => Println(e.kind.ToString()) // UnresolvedRef
	}

	// Explicit local registration resolves without any network access:
	var registry = json_schema.SchemaRegistry.New()
	registry.AddJson("https://example.com/common.json", "{\"$defs\":{\"positive\":{\"type\":\"integer\",\"minimum\":1}}}")
	match json_schema.CompileWithRegistry("{\"$ref\":\"https://example.com/common.json#/$defs/positive\"}", registry) {
		.Ok(c) => {
			match json_schema.ValidateJson(c, "5") {
				.Ok(r) => Println("valid=" + r.valid.ToString())
				.Err(e) => Println(e.ToString())
			}
		}
		.Err(e) => Println(e.ToString())
	}
}
```

## Source Layout

```text
src/
  errors.lin              # SchemaErrorKind / SchemaError / ValidationError / ValidationResult
  limits.lin              # SchemaLimits + ValidateOptions
  pointer.lin             # RFC 6901 pointer codec/resolution + JsonDeepEqual + canonical JsonValueHash
  format.lin              # pure-Lin @NoGC format validators
  fast_regex.lin          # zero-alloc @NoGC anchored ASCII NFA bitset matcher
  types.lin               # Flat Arena SchemaNode / CompiledSchema / SchemaRegistry / compile helper readers
  compiler.lin            # Compile / CompileValue / CompileWithRegistry
  compiler_keywords.lin   # keyword compilation helpers
  validator.lin           # Validate / ValidateJson / ValidateWith (read-only hot path)
  validator_keywords.lin  # keyword validation helpers
  json_schema_test.lin
  adversarial_test.lin
  differential_test.lin
  stress_test.lin
  json_schema_bench_test.lin
```

## Known Limitations

- **Draft 2020-12 subset only**: no remote/relative `$id` URI base resolution, `$anchor`, `$dynamicRef`/`$recursiveRef`, `$vocabulary`, `unevaluatedProperties`/`unevaluatedItems`, `contentEncoding`/`contentMediaType`, or annotations output. Unsupported keywords are ignored as unknown keywords per the specification.
- **No remote `$ref` fetching**: non-local refs require explicit `SchemaRegistry` registration by caller.
- **Regex dialect**: `pattern` and `patternProperties` use the zero-alloc `FastRegex` matcher for anchored ASCII character-class patterns (up to 62 states) and fall back to `lin-community/regex` (linear-time Thompson NFA / PikeVM); lookaround and backreferences are not supported, and patterns are limited to 1024 UTF-8 bytes by default.
- **Format validators are practical RFC checks, not exhaustive protocol validators**: `email` / `uri` use pragmatic RFC 5321 / RFC 3986 validation; unknown `format` names always pass; `format` is annotation-only unless `assertFormat = true`.
- **Float `multipleOf`**: exact integer modulo for integer values; non-integer floating divisors use relative `1e-12` tolerance to match JSON decimal semantics (`0.3` is a multiple of `0.1`), not arbitrary-precision decimals.
- **Error truncation**: reaching `maxErrors` truncates the error list and stops further collection; it does not raise `.LimitExceeded`, while hitting `maxEvalDepth` / `maxRefHops` / `maxUniqueItemsCheck` / compile budgets does return `.LimitExceeded`.
- **`CompiledSchema` fields are public for introspection**: treat compiled nodes/regexes as immutable after `Compile`; mutating them violates the lock-free sharing contract.
- **Historical `--race` caveat (`lin 0.20.2`)**: on `lin 0.20.2`, sharing a `CompiledSchema` containing many fallback regex `pattern`s across allocation-heavy coroutines could trigger a runtime race-detector false positive. Ordinary validation is unaffected, and the package concurrency stress test covers shared `CompiledSchema` without `pattern` while regex paths are covered by vectors, adversarial, differential, and benchmark tests.

## Historical Performance Baseline

Measured as a historical baseline on isolated official **Lin 0.20.2** (`aarch64-macos`) with `lin-community/regex 0.1.1` (prior to the `0.1.3` `FastRegex` optimization), command:

```bash
lin bench . --samples 5 --time 200ms
```

| Benchmark | Median | +/- | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchCompileMediumSchema` | 231.4 us | 4.3% | 235.0 us | 4.1 MB/s | 31.5 KB | 293 |
| `BenchValidateSmallObjectValid` | 130.1 us | 7.1% | 134.8 us | - | 9.8 KB | 175 |
| `BenchValidateFailFastInvalid` | 8.5 us | 7.5% | 8.8 us | - | 802 B | 10 |
| `BenchValidate1000ArrayItems` | 148.0 ms | 2.6% | 146.5 ms | 0.8 MB/s | 9.1 MB | 168390 |
| `BenchValidateSmallObjectNoPattern` | 11.6 us | 8.0% | 12.2 us | - | 224 B | 3 |

**Baseline bottleneck note**: all validation paths enforce every keyword, limit, and budget. In that `0.20.2` baseline, `BenchValidateSmallObjectValid` and `BenchValidate1000ArrayItems` went through `regex 0.1.1`'s PikeVM, which allocated per-character VM frame/thread lists on each `IsMatch` call (~130 us per record). `BenchValidateSmallObjectNoPattern` shows the Flat Arena validation path at **11.6 us / 3 allocs** for the same object without regexes. Validation complexity is linear in instance size (`TestScalingLinearArrayValidation` asserts `t(10000)/t(1000) <= 20`). Re-run `lin bench . --samples 5 --time 200ms` on Lin `>=0.22.0` to measure the `0.1.3` `FastRegex` path.

## Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

Tests cover standard Draft 2020-12 style vectors, adversarial budgets/cycles/SSRF/depth/uniqueItems/maxErrors/duplicate-key cases, fast-vs-naive differential tests (including `FastRegex` vs `regex.Regex`), 10k-record stress with 50 exact invalid instance paths, linear scaling, and 8-coroutine shared `CompiledSchema` race stress.

## License

Apache-2.0
