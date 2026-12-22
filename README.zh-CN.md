# json-schema

纯 Lin **JSON Schema Draft 2020-12** 编译器与校验器，采用扁平 Arena、预编译正则、有界错误收集与确定性结构化诊断。

[English](README.md) | [简体中文](#简体中文)

## 简体中文

详见 [README.md](README.md) 的中文章节；以下为完整独立中文说明。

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

### 已知限制

- **仅实现 Draft 2020-12 高价值子集**：不支持远程/相对 `$id` 基准 URI、`$anchor`、`$dynamicRef` / `$recursiveRef`、`$vocabulary`、`unevaluatedProperties` / `unevaluatedItems`、`contentEncoding` / `contentMediaType` 与注解输出；未知关键字按规范忽略。
- **不做远程 `$ref` 拉取**：非本地引用必须由调用方显式注册到 `SchemaRegistry`。
- **正则方言**：`pattern` / `patternProperties` 使用 `lin-community/regex`（线性时间 Thompson NFA / PikeVM），不支持环视与反向引用；默认单条正则上限 1024 字节。
- **Format 为实用 RFC 校验**：`email` / `uri` 采用实用 RFC 5321 / RFC 3986 校验，未知 format 始终通过；默认仅注解，开启 `assertFormat` 才断言。
- **浮点 `multipleOf`**：整数走精确取模；非整数除数使用相对 `1e-12` 容差满足 JSON 十进制语义（`0.3` 为 `0.1` 倍数），非任意精度十进制。
- **错误截断**：达到 `maxErrors` 后截断并停止收集（不返回 `.LimitExceeded`）；命中 `maxEvalDepth` / `maxRefHops` / `maxUniqueItemsCheck` / 编译预算则返回 `.LimitExceeded`。
- **`CompiledSchema` 字段公开便于检查**：编译后请视为只读，不要修改 nodes / regexes，以维持无锁共享契约。
- **`lin 0.20.2 --race` 说明**：高分配协程共享包含大量 `pattern` 的 `CompiledSchema` 可能触发运行期 race detector 误报（已记录工作区 `LIN_ISSUES.md` #ISSUE-062）；普通校验不受影响，包内并发压测覆盖不含 `pattern` 的共享 `CompiledSchema`。

### 性能基线

环境：隔离官方 **Lin 0.20.2**（`aarch64-macos`）、registry **regex 0.1.1**，命令 `lin bench . --samples 5 --time 200ms`：

| 基准用例 | 中位数 | 波动 | 均值 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchCompileMediumSchema` | 231.4 us | 4.3% | 235.0 us | 4.1 MB/s | 31.5 KB | 293 |
| `BenchValidateSmallObjectValid` | 130.1 us | 7.1% | 134.8 us | - | 9.8 KB | 175 |
| `BenchValidateFailFastInvalid` | 8.5 us | 7.5% | 8.8 us | - | 802 B | 10 |
| `BenchValidate1000ArrayItems` | 148.0 ms | 2.6% | 146.5 ms | 0.8 MB/s | 9.1 MB | 168390 |
| `BenchValidateSmallObjectNoPattern` | 11.6 us | 8.0% | 12.2 us | - | 224 B | 3 |

**瓶颈说明（如实测量，不跳过任何校验）**：所有校验路径始终执行完整关键字、预算与安全检查。`BenchValidateSmallObjectValid` 与 `BenchValidate1000ArrayItems` 的 schema 含正则 `pattern`；registry `regex 0.1.1` 的 PikeVM 每次 `IsMatch` 按字符分配 VM frame/thread 列表（实测姓名正则约 35 us、邮箱约 77 us、邮编约 19 us，即每条记录约 130 us），主导了总耗时；去除正则的 `BenchValidateSmallObjectNoPattern` 显示 Flat Arena 校验本体为 **11.6 us / 3 allocs**。校验复杂度随实例规模线性增长（`TestScalingLinearArrayValidation` 断言 `t(10000)/t(1000) <= 20`）；后续依赖升级到复用缓冲的 regex 版本即可移除主要瓶颈。

### 测试与质量门禁

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

### 许可证

Apache-2.0
