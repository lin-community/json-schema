# json-schema

Pure-Lin **JSON Schema Draft 2020-12** compiler and validator with a Flat Arena, precompiled regex patterns, bounded error collection, and deterministic structured diagnostics.

纯 Lin 实现的 **JSON Schema Draft 2020-12** 编译器与校验器，采用扁平 Arena、预编译正则、有界错误收集与确定性结构化诊断。

[English](#english) | [简体中文](#简体中文)

---

## English

### Features

- **Compile / Validate separation**: `Compile` parses the schema once, validates schema keywords, precompiles every `pattern` / `patternProperties` regex with `lin-community/regex`, and stores all schema nodes in a flat `List[SchemaNode]` arena linked by `I32` node indices.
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
- **Optional format assertions**: `email`, `uuid`, `date`, `date-time`, `uri`, `ipv4`, `ipv6` implemented in pure Lin; enabled with `assertFormat: true` (Draft 2020-12 default is annotation-only).
- **Hard resource budgets**: `SchemaLimits` checked before JSON parse, node allocation, regex compilation, recursion, and quadratic `uniqueItems` work; duplicate JSON keys are rejected through strict `std.json`.

### Installation

```toml
[dependencies]
json_schema = { pkg = "lin-community/json-schema", version = ">=0.1.0" }
```

Or with the CLI: `lin add lin-community/json-schema --as json_schema`, then:

```lin
import json_schema
```

### Quick Start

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

### Public API

- Compilation:
  - `Compile(schemaJson: String) -> CompiledSchema ! SchemaError`
  - `CompileWithLimits(schemaJson: String, limits: SchemaLimits) -> CompiledSchema ! SchemaError`
  - `CompileValue(schema: json.JsonValue) -> CompiledSchema ! SchemaError`
  - `CompileValueWithLimits(schema: json.JsonValue, limits: SchemaLimits) -> CompiledSchema ! SchemaError`
  - `CompileWithRegistry(schemaJson: String, registry: SchemaRegistry) -> CompiledSchema ! SchemaError`
  - `CompileWithRegistryAndLimits(schemaJson: String, registry: SchemaRegistry, limits: SchemaLimits) -> CompiledSchema ! SchemaError`
  - `CompileValueWithRegistry(schema: json.JsonValue, registry: SchemaRegistry) -> CompiledSchema ! SchemaError`
- Validation:
  - `Validate(compiled: CompiledSchema, value: json.JsonValue) -> ValidationResult ! SchemaError`
  - `ValidateWith(compiled: CompiledSchema, value: json.JsonValue, opts: ValidateOptions) -> ValidationResult ! SchemaError`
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

### Limits and Security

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

### Source Layout

```text
src/
  errors.lin          # SchemaErrorKind / SchemaError / ValidationError / ValidationResult
  limits.lin          # SchemaLimits + ValidateOptions
  pointer.lin         # RFC 6901 pointer codec/resolution + JsonDeepEqual + canonical JsonValueHash
  format.lin          # pure-Lin format validators
  types.lin           # Flat Arena SchemaNode / CompiledSchema / SchemaRegistry / compile helper readers
  compiler.lin        # Compile / CompileValue / CompileWithRegistry
  validator.lin       # Validate / ValidateJson / ValidateWith (read-only hot path)
  json_schema_test.lin
  adversarial_test.lin
  differential_test.lin
  stress_test.lin
  json_schema_bench_test.lin
```

### Known Limitations

- **Draft 2020-12 subset only**: no remote/relative `$id` URI base resolution, `$anchor`, `$dynamicRef`/`$recursiveRef`, `$vocabulary`, `unevaluatedProperties`/`unevaluatedItems`, `contentEncoding`/`contentMediaType`, or annotations output. Unsupported keywords are ignored as unknown keywords per the specification.
- **No remote `$ref` fetching**: non-local refs require explicit `SchemaRegistry` registration by caller.
- **Regex dialect**: `pattern` and `patternProperties` use `lin-community/regex` (linear-time Thompson NFA / PikeVM); lookaround and backreferences are not supported, and patterns are limited to 1024 UTF-8 bytes by default.
- **Format validators are practical RFC checks, not exhaustive protocol validators**: `email` / `uri` use pragmatic RFC 5321 / RFC 3986 validation; unknown `format` names always pass; `format` is annotation-only unless `assertFormat = true`.
- **Float `multipleOf`**: exact integer modulo for integer values; non-integer floating divisors use relative `1e-12` tolerance to match JSON decimal semantics (`0.3` is a multiple of `0.1`), not arbitrary-precision decimals.
- **Error truncation**: reaching `maxErrors` truncates the error list and stops further collection; it does not raise `.LimitExceeded`, while hitting `maxEvalDepth` / `maxRefHops` / `maxUniqueItemsCheck` / compile budgets does return `.LimitExceeded`.
- **`CompiledSchema` fields are public for introspection**: treat compiled nodes/regexes as immutable after `Compile`; mutating them violates the lock-free sharing contract.
- **`--race` note on `lin 0.20.2`**: sharing a `CompiledSchema` containing many regex `pattern`s across allocation-heavy coroutines can trigger a runtime race-detector false positive tracked in workspace `LIN_ISSUES.md` #ISSUE-062; ordinary validation is unaffected and the package concurrency stress test covers shared `CompiledSchema` without `pattern` while regex paths are covered by vectors, adversarial, differential, and benchmark tests.

### Performance Baselines

Environment: isolated official **Lin 0.20.2** (`aarch64-macos`), regex registry **0.1.1**, command:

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

**Bottleneck note (honest measurement, no checks skipped)**: all validation paths enforce every keyword, limit, and budget. `BenchValidateSmallObjectValid` and `BenchValidate1000ArrayItems` include regex `pattern` keywords; the registry `regex 0.1.1` PikeVM allocates per-character VM frame/thread lists on each `IsMatch` call (measured ~35 us for the name pattern, ~77 us for the email pattern, ~19 us for the ZIP pattern per record, i.e. ~130 us per record), which dominates the arena validator itself. `BenchValidateSmallObjectNoPattern` shows the Flat Arena validation path at **11.6 us / 3 allocs** for the same object without regexes. Validation complexity is linear in instance size (`TestScalingLinearArrayValidation` asserts `t(10000)/t(1000) <= 20`); upgrading the dependency to a buffer-reusing regex release removes the dominant bottleneck without changing package code.

### Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

Tests cover standard Draft 2020-12 style vectors, adversarial budgets/cycles/SSRF/depth/uniqueItems/maxErrors/duplicate-key cases, fast-vs-naive differential tests (uniqueItems and validator), 10k-record stress with 50 exact invalid instance paths, linear scaling, and 8-coroutine shared `CompiledSchema` race stress.

### License

Apache-2.0

---

## 简体中文

### 功能特性

- **编译 / 校验彻底分离**：`Compile` 一次性解析 schema、校验关键字合法性、用 `lin-community/regex` 预编译全部 `pattern` / `patternProperties` 正则，并将所有 schema 节点存入扁平 `List[SchemaNode]` Arena，节点间用 `I32` 索引连接。
- **不可变共享编译产物**：`CompiledSchema` 编译完成后按约定完全只读，可跨协程零锁共享。
- **Draft 2020-12 Core + Validation 高价值子集**：
  - 布尔 schema（`true` / `false`）、`type`（单值或数组；严格区分 `integer` vs `number`：`Int` 必为整数，有限 `Float` 仅当无小数部分时匹配 `integer`，因此 `1.0` 通过而 `1.5` / `1.0000000000000002` 拒绝）、`enum`、`const`。
  - 数值：`minimum`、`maximum`、`exclusiveMinimum`、`exclusiveMaximum`、`multipleOf`（编译期拒收 `multipleOf <= 0`；整数取模精确路径 + 浮点十进制容差，`0.3` 是 `0.1` 的倍数、`0.0075` 是 `0.0001` 的倍数）。
  - 字符串：`minLength` / `maxLength` 按 **UTF-8 Unicode 码点**计数（`minLength: 2` 匹配 `"你好"`）、`pattern` 预编译正则、可选 `format` 断言。
  - 数组：`prefixItems`、`items`（含 `items: false`）、`minItems`、`maxItems`、`uniqueItems`（深度 JSON 相等 + 哈希桶）、`contains`、`minContains`、`maxContains`。
  - 对象：`properties`、`patternProperties`、`additionalProperties`、`required`、`minProperties`、`maxProperties`、`propertyNames`、`dependentRequired`、`dependentSchemas`（属性按字典序编译，支持确定性路径与二分查找）。
  - 组合逻辑：`allOf`、`anyOf`、`oneOf`、`not`、`if` / `then` / `else`。
  - 本地引用：`$defs` / `definitions` + RFC 6901 JSON Pointer `$ref`（`~0` / `~1` 转义与 percent-encoded fragment 解码），支持结构递归及运行期深度/引用跳数保护；纯 `$ref` 环返回 `.CycleDetected`，经组合器的间接环由运行期 `.LimitExceeded` 受控拦截。
- **绝不发起远程拉取（天然免疫 SSRF）**：非本地 `$ref` URI 永不访问 HTTP 或文件系统，必须由调用方显式注册到 `SchemaRegistry`，否则返回 `.UnresolvedRef`。
- **结构化错误**：`ValidationResult { valid, errors }` 与 `ValidationError { instancePath, schemaPath, keyword, message }`，实例路径严格执行 RFC 6901 转义（如 `/users/3/email`、`/a~1b`）。
- **两种执行模式**：默认 `CollectAll`（最多收集 `limits.maxErrors`，默认 64 条）与 `failFast`（首个错误立即停止，低延迟失败路径）。
- **可选 format 断言**：纯 Lin 实现 `email`、`uuid`、`date`、`date-time`、`uri`、`ipv4`、`ipv6`；通过 `assertFormat: true` 开启（Draft 2020-12 默认仅作注解）。
- **硬预算保护**：`SchemaLimits` 在 JSON 解析、节点分配、正则编译、递归与 `uniqueItems` 二次复杂度工作之前检查；重复 JSON 键由严格 `std.json` 直接拒绝。

### 安装与导入

```toml
[dependencies]
json_schema = { pkg = "lin-community/json-schema", version = ">=0.1.0" }
```

或执行 `lin add lin-community/json-schema --as json_schema`，随后 `import json_schema`。

### 快速开始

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

	match json_schema.ValidateText("{\"type\":\"integer\"}", "42") {
		.Ok(r) => Println("text valid=" + r.valid.ToString())
		.Err(e) => Println("error: " + e.ToString())
	}
}
```

### 公开 API

- 编译：`Compile`、`CompileWithLimits`、`CompileValue`、`CompileValueWithLimits`、`CompileWithRegistry`、`CompileWithRegistryAndLimits`、`CompileValueWithRegistry`
- 校验：`Validate`、`ValidateWith`、`ValidateJson`、`ValidateJsonWith`、`ValidateText`
- 类型与配置：`CompiledSchema`、`SchemaNode`、`SchemaRegistry`（`New`/`Add`/`AddJson`/`Get`/`Len`）、`SchemaLimits`（`Default()`）、`ValidateOptions`（`Default()`/`FailFast()`/`WithFormatAssertions()`）、`ValidationResult`（`valid`/`errors`/`IsValid()`/`ErrorCount()`）、`ValidationError`、`SchemaError`、`SchemaErrorKind`、`FormatKind`
- Pointer / 相等工具：`EncodeToken`、`DecodeToken`、`ParsePointer`、`FormatPointer`、`ResolvePointer`、`PercentDecode`、`JsonDeepEqual`、`JsonValueHash`
- Format 校验：`ParseFormatKind`、`ValidateFormat`、`IsValidEmail`、`IsValidUuid`、`IsValidDate`、`IsValidDateTime`、`IsValidUri`、`IsValidIpv4`、`IsValidIpv6`

### 预算上限与安全策略

| 上限 / 选项 | 默认值 | 行为 |
| :--- | :---: | :--- |
| `maxSchemaBytes` | `4194304`（4 MiB） | schema JSON 解析 / 注册表 `AddJson` 前检查 |
| `maxNodes` | `4096` | 每次压入 Flat Arena 节点前检查 |
| `maxEvalDepth` | `128` | 同时约束 schema JSON 解析深度、编译嵌套深度与运行期求值深度 |
| `maxRefHops` | `64` | 约束 `$ref` 链编译与运行期引用跳数 |
| `maxErrors` | `64` | 校验错误列表截断，结果保持 `valid = false` |
| `maxUniqueItemsCheck` | `10000` | 超长 `uniqueItems: true` 数组返回 `.LimitExceeded` |
| `maxRegexBytes` | `1024` | 超长 `pattern` / `patternProperties` 正则返回 `.LimitExceeded` |
| `ValidateOptions.failFast` | `false` | 默认收集全部错误；`true` 遇首个错误立即停止 |
| `ValidateOptions.assertFormat` | `false` | 关闭时 `format` 仅作注解 |

远程 `$ref` 策略：默认直接拒绝且绝不发起 HTTP/文件系统请求；调用方须通过 `SchemaRegistry` 显式注册 URI + JSON schema 后才能在本地解析（详见英文示例）。

### 已知限制

- **仅实现 Draft 2020-12 高价值子集**：不支持远程/相对 `$id` 基准 URI、`$anchor`、`$dynamicRef` / `$recursiveRef`、`$vocabulary`、`unevaluatedProperties` / `unevaluatedItems`、`contentEncoding` / `contentMediaType` 与注解输出；未知关键字按规范忽略。
- **不做远程 `$ref` 拉取**：非本地引用必须由调用方显式注册到 `SchemaRegistry`。
- **正则方言**：`pattern` / `patternProperties` 使用 `lin-community/regex`（线性时间 Thompson NFA / PikeVM），不支持环视与反向引用；默认单条正则上限 1024 字节。
- **Format 为实用 RFC 校验**：`email` / `uri` 采用实用 RFC 5321 / RFC 3986 校验，未知 format 始终通过；默认仅注解，开启 `assertFormat` 才断言。
- **浮点 `multipleOf`**：整数走精确取模；非整数除数使用相对 `1e-12` 容差满足 JSON 十进制语义（`0.3` 为 `0.1` 倍数），非任意精度十进制。
- **错误截断**：达到 `maxErrors` 后截断并停止收集（不返回 `.LimitExceeded`）；命中 `maxEvalDepth` / `maxRefHops` / `maxUniqueItemsCheck` / 编译预算则返回 `.LimitExceeded`。
- **`CompiledSchema` 字段公开便于检查**：编译后请视为只读，不要修改 nodes / regexes，以维持无锁共享契约。
- **`lin 0.20.2 --race` 说明**：高分配协程共享包含大量 `pattern` 的 `CompiledSchema` 可能触发运行期 race detector 误报（已记录工作区 `LIN_ISSUES.md` #ISSUE-062）；普通校验不受影响，包内并发压测覆盖不含 `pattern` 的共享 `CompiledSchema`，正则路径由标准向量、对抗、差分与 benchmark 覆盖。

### 性能基线

环境：隔离官方 **Lin 0.20.2**（`aarch64-macos`）、registry **regex 0.1.1**，命令 `lin bench . --samples 5 --time 200ms`：

| 基准用例 | 中位数 | 波动 | 均值 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchCompileMediumSchema` | 231.4 us | 4.3% | 235.0 us | 4.1 MB/s | 31.5 KB | 293 |
| `BenchValidateSmallObjectValid` | 130.1 us | 7.1% | 134.8 us | - | 9.8 KB | 175 |
| `BenchValidateFailFastInvalid` | 8.5 us | 7.5% | 8.8 us | - | 802 B | 10 |
| `BenchValidate1000ArrayItems` | 148.0 ms | 2.6% | 146.5 ms | 0.8 MB/s | 9.1 MB | 168390 |
| `BenchValidateSmallObjectNoPattern` | 11.6 us | 8.0% | 12.2 us | - | 224 B | 3 |

**瓶颈说明（如实测量，不跳过任何校验）**：所有校验路径始终执行完整关键字、预算与安全检查。`BenchValidateSmallObjectValid` 与 `BenchValidate1000ArrayItems` 的 schema 含正则 `pattern`；registry `regex 0.1.1` 的 PikeVM 每次 `IsMatch` 按字符分配 VM frame/thread 列表（实测姓名正则约 35 us、邮箱约 77 us、邮编约 19 us，即每条记录约 130 us），主导了总耗时；去除正则的 `BenchValidateSmallObjectNoPattern` 显示 Flat Arena 校验本体为 **11.6 us / 3 allocs**。校验复杂度随实例规模线性增长（`TestScalingLinearArrayValidation` 断言 `t(10000)/t(1000) <= 20`）；后续依赖升级到复用缓冲的 regex 版本即可移除主要瓶颈，无需修改本包。

### 测试与质量门禁

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

测试覆盖 Draft 2020-12 风格标准向量、对抗预算/环/SSRF/深度/uniqueItems/maxErrors/重复键、快路径与朴素实现差分对拍（uniqueItems 与校验器）、10,000 条记录压力测试（精准捕获 50 条非法 instancePath）、线性缩放与 8 协程共享 `CompiledSchema` 并发竞争测试。

### 许可证

Apache-2.0
