# json-schema

[English](README.md) | 简体中文

纯 Lin 实现的 **JSON Schema Draft 2020-12** 编译器与校验器，采用扁平 Arena、预编译正则、有界错误收集与确定性结构化诊断。

要求 Lin `>=0.22.0-rc.1`。依赖：`lin-community/regex >=0.1.1`。

## 功能特性

- **编译 / 校验彻底分离**：`Compile` 一次性解析 schema、校验关键字合法性、预编译全部 `pattern` / `patternProperties` 正则（对锚定 ASCII 字符类模式启用零分配 `@NoGC` `FastRegex` NFA 位集合匹配器，其余模式回退到 `lin-community/regex`），并将所有 schema 节点存入扁平 `List[SchemaNode]` Arena，节点间用 `I32` 索引连接。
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
- **可选 format 断言**：纯 Lin 实现 `email`、`uuid`、`date`、`date-time`、`uri`、`ipv4`、`ipv6`，热路径标注 `@NoGC`；通过 `assertFormat: true` 开启（Draft 2020-12 默认仅作注解）。
- **硬预算保护**：`SchemaLimits` 在 JSON 解析、节点分配、正则编译、递归与 `uniqueItems` 二次复杂度工作之前检查；重复 JSON 键由严格 `std.json` 直接拒绝。

## 近期变更（`0.1.5`）

- **紧凑 `FastNode` 与拆分规则边表**：编译期构建 36 字节 `FastNode` 与 `NumRule`/`StrRule`/`ArrRule`/`ObjRule`/`CombRule` 边表，融合 `required` 与 `properties` 查询（对象哈希查询减半）、按校验成本分层排序必填字段并加速纯字符串 `enum`（校验提速 **2.15×–2.90×**）。
- **O(n) 位并行 `FastRegex`**：为锚定 ASCII 模式预计算 128 项 `U64` 状态转移位掩码表（每字节 4 条指令，彻底消除内层状态循环）。
- **栈上路径跟踪与零分配接口（`0 breaking`）**：新增 `IsValid`、`IsValidWith`、`IsValidJson` 与 `ValidateInto`（合法实例 `0 B / 0 allocs`），新增 SIMD `CountCodePoints`、零分配流式 FNV-1a `JsonValueHash` 与同构字符串/整数 `uniqueItems` 快路径（200 项 `uniqueItems` 提速 **5.24×**）。

## 性能基准

Apple Silicon（`aarch64-macos`），`Lin 0.22.0-rc.1`（`--opt speed`）：

| 场景 | `json-schema 0.1.4` | `json-schema 0.1.5` | 加速比 | 分配（`0.1.5`） |
| --- | ---: | ---: | ---: | ---: |
| `BenchValidateSmallObjectValid` | 2.8 us（`604 B / 3`） | **1.3 us**（`IsValid` **1.1 us**） | **2.15×** *（`IsValid` 2.55×）* | `49 B / 1`（`IsValid`/`Into` `0 B / 0`） |
| `BenchValidateFailFastInvalid` | 2.7 us（`1.2 KB / 10`） | **963.4 ns** | **2.80×** | `383 B / 5` |
| `BenchValidate1000ArrayItems` | 2.5 ms（`48.6 MB/s`） | **1.1 ms**（`IsValid` **1.0 ms**，`115.7 MB/s`） | **2.27×** *（`IsValid` 2.50×）* | **`0 B / 0`** |
| `BenchValidateSmallObjectNoPattern` | 2.3 us（`610 B / 3`） | **1.1 us** | **2.09×** | `48 B / 1` |
| `Validate`（`uniqueItems`，200 字符串） | 159.1 us | **30.4 us** | **5.24×** | — |

## 安装与导入

```toml
[dependencies]
json_schema = { pkg = "lin-community/json-schema", version = "0.1.5" }
```

或执行 `lin add lin-community/json-schema --as json_schema`，随后：

```lin
import json_schema
```

## 快速开始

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

	// 单行便捷校验接口：
	match json_schema.ValidateText("{\"type\":\"integer\"}", "42") {
		.Ok(r) => Println("text valid=" + r.valid.ToString())
		.Err(e) => Println("error: " + e.ToString())
	}

	// 一次解析实例 JSON，多次校验：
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

## 公开 API

- 编译：
  - `Compile(schemaJson: String) -> CompiledSchema ! SchemaError`
  - `CompileWithLimits(schemaJson: String, limits: SchemaLimits) -> CompiledSchema ! SchemaError`
  - `CompileValue(schema: json.JsonValue) -> CompiledSchema ! SchemaError`
  - `CompileValueWithLimits(schema: json.JsonValue, limits: SchemaLimits) -> CompiledSchema ! SchemaError`
  - `CompileWithRegistry(schemaJson: String, registry: SchemaRegistry) -> CompiledSchema ! SchemaError`
  - `CompileWithRegistryAndLimits(schemaJson: String, registry: SchemaRegistry, limits: SchemaLimits) -> CompiledSchema ! SchemaError`
  - `CompileValueWithRegistry(schema: json.JsonValue, registry: SchemaRegistry) -> CompiledSchema ! SchemaError`
- 校验：
  - `Validate(compiled: CompiledSchema, value: json.Value) -> ValidationResult ! SchemaError`
  - `ValidateWith(compiled: CompiledSchema, value: json.Value, opts: ValidateOptions) -> ValidationResult ! SchemaError`
  - `ValidateInto(compiled: CompiledSchema, value: json.Value, opts: ValidateOptions, errors: List[ValidationError]) -> Bool ! SchemaError`
  - `IsValid(compiled: CompiledSchema, value: json.Value) -> Bool ! SchemaError`
  - `IsValidWith(compiled: CompiledSchema, value: json.Value, opts: ValidateOptions) -> Bool ! SchemaError`
  - `IsValidJson(compiled: CompiledSchema, jsonText: String) -> Bool ! SchemaError`
  - `ValidateJson(compiled: CompiledSchema, jsonText: String) -> ValidationResult ! SchemaError`
  - `ValidateJsonWith(compiled: CompiledSchema, jsonText: String, opts: ValidateOptions) -> ValidationResult ! SchemaError`
  - `ValidateText(schemaJson: String, jsonText: String) -> ValidationResult ! SchemaError`
- 类型与配置：
  - `CompiledSchema { nodes, regexes, root, limits }`、`SchemaNode`、`SchemaRegistry`（`New`/`Add`/`AddJson`/`Get`/`Len`）
  - `SchemaLimits`（`Default()`）、`ValidateOptions`（`Default()`/`FailFast()`/`WithFormatAssertions()`）
  - `ValidationResult`（`valid`/`errors`/`IsValid()`/`ErrorCount()`）、`ValidationError`、`SchemaError`、`SchemaErrorKind`、`FormatKind`
- Pointer / 相等工具：
  - `EncodeToken`、`DecodeToken`、`ParsePointer`、`FormatPointer`、`ResolvePointer`、`PercentDecode`、`JsonDeepEqual`、`JsonValueHash`
- Format 校验：
  - `ParseFormatKind`、`ValidateFormat`、`IsValidEmail`、`IsValidUuid`、`IsValidDate`、`IsValidDateTime`、`IsValidUri`、`IsValidIpv4`、`IsValidIpv6`

## 预算上限与安全策略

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

远程 `$ref` 策略：

```lin
import json_schema
import std.json

pub fun Main() {
	// 默认直接拒绝（不发起 HTTP/文件系统访问，防 SSRF）：
	match json_schema.Compile("{\"$ref\":\"http://169.254.169.254/latest/meta-data\"}") {
		.Ok(_) => Println("unexpected")
		.Err(e) => Println(e.kind.ToString()) // UnresolvedRef
	}

	// 显式本地注册后在零网络访问下解析：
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

## 源码布局

```text
src/
  errors.lin              # SchemaErrorKind / SchemaError / ValidationError / ValidationResult
  limits.lin              # SchemaLimits + ValidateOptions
  pointer.lin             # RFC 6901 pointer 编解码/解析 + JsonDeepEqual + 规范化 JsonValueHash
  format.lin              # 纯 Lin @NoGC format 校验器
  fast_regex.lin          # 零分配 @NoGC 锚定 ASCII NFA 位集合匹配器
  types.lin               # Flat Arena SchemaNode / CompiledSchema / SchemaRegistry / 编译辅助读取
  compiler.lin            # Compile / CompileValue / CompileWithRegistry
  compiler_keywords.lin   # 关键字编译辅助
  validator.lin           # Validate / ValidateJson / ValidateWith（只读热路径）
  validator_keywords.lin  # 关键字校验辅助
  json_schema_test.lin
  adversarial_test.lin
  differential_test.lin
  stress_test.lin
  json_schema_bench_test.lin
```

## 已知限制

- **仅实现 Draft 2020-12 高价值子集**：不支持远程/相对 `$id` 基准 URI、`$anchor`、`$dynamicRef` / `$recursiveRef`、`$vocabulary`、`unevaluatedProperties` / `unevaluatedItems`、`contentEncoding` / `contentMediaType` 与注解输出；未知关键字按规范忽略。
- **不做远程 `$ref` 拉取**：非本地引用必须由调用方显式注册到 `SchemaRegistry`。
- **正则方言**：`pattern` / `patternProperties` 对锚定 ASCII 字符类模式（最多 62 状态）使用零分配 `FastRegex` 匹配器，其余模式回退到 `lin-community/regex`（线性时间 Thompson NFA / PikeVM），不支持环视与反向引用；默认单条正则上限 1024 字节。
- **Format 为实用 RFC 校验**：`email` / `uri` 采用实用 RFC 5321 / RFC 3986 校验，未知 format 始终通过；默认仅注解，开启 `assertFormat` 才断言。
- **浮点 `multipleOf`**：整数走精确取模；非整数除数使用相对 `1e-12` 容差满足 JSON 十进制语义（`0.3` 为 `0.1` 倍数），非任意精度十进制。
- **错误截断**：达到 `maxErrors` 后截断并停止收集（不返回 `.LimitExceeded`）；命中 `maxEvalDepth` / `maxRefHops` / `maxUniqueItemsCheck` / 编译预算则返回 `.LimitExceeded`。
- **`CompiledSchema` 字段公开便于检查**：编译后请视为只读，不要修改 nodes / regexes，以维持无锁共享契约。
- **历史 `--race` 说明（`lin 0.20.2`）**：在 `lin 0.20.2` 上，高分配协程共享包含大量回退正则 `pattern` 的 `CompiledSchema` 可能触发运行期 race detector 误报；普通校验不受影响，包内并发压测覆盖不含 `pattern` 的共享 `CompiledSchema`，正则路径由标准向量、对抗、差分与 benchmark 覆盖。

## 历史性能基线

以下为 `0.1.3` `FastRegex` 优化前在隔离官方 **Lin 0.20.2**（`aarch64-macos`）、`lin-community/regex 0.1.1` 上采集的历史基线，命令 `lin bench . --samples 5 --time 200ms`：

| 基准用例 | 中位数 | 波动 | 均值 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchCompileMediumSchema` | 231.4 us | 4.3% | 235.0 us | 4.1 MB/s | 31.5 KB | 293 |
| `BenchValidateSmallObjectValid` | 130.1 us | 7.1% | 134.8 us | - | 9.8 KB | 175 |
| `BenchValidateFailFastInvalid` | 8.5 us | 7.5% | 8.8 us | - | 802 B | 10 |
| `BenchValidate1000ArrayItems` | 148.0 ms | 2.6% | 146.5 ms | 0.8 MB/s | 9.1 MB | 168390 |
| `BenchValidateSmallObjectNoPattern` | 11.6 us | 8.0% | 12.2 us | - | 224 B | 3 |

**基线瓶颈说明**：所有校验路径始终执行完整关键字、预算与安全检查。在 `0.20.2` 基线中，`BenchValidateSmallObjectValid` 与 `BenchValidate1000ArrayItems` 经过 `regex 0.1.1` 的 PikeVM，每次 `IsMatch` 按字符分配 VM frame/thread 列表（每条记录约 130 us）；去除正则的 `BenchValidateSmallObjectNoPattern` 显示 Flat Arena 校验本体为 **11.6 us / 3 allocs**。校验复杂度随实例规模线性增长（`TestScalingLinearArrayValidation` 断言 `t(10000)/t(1000) <= 20`）。可在 Lin `>=0.22.0` 上运行 `lin bench . --samples 5 --time 200ms` 测量 `0.1.3` `FastRegex` 路径性能。

## 开发与校验

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

测试覆盖 Draft 2020-12 风格标准向量、对抗预算/环/SSRF/深度/uniqueItems/maxErrors/重复键、快路径与朴素实现差分对拍（含 `FastRegex` 与 `regex.Regex` 对拍）、10,000 条记录压力测试（精准捕获 50 条非法 instancePath）、线性缩放与 8 协程共享 `CompiledSchema` 并发竞争测试。

## 许可证

Apache-2.0
