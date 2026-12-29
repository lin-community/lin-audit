# lin-audit

[English](README.md) | 简体中文

纯 Lin 实现的工作区静态检查、依赖审计与 C1–C20 规范扫描库（兼 CLI 包装器）。支持圆角细框终端报表（尊重 `NO_COLOR`）、JSON 以及可直接接入 GitHub Code Scanning 的 SARIF 2.1.0 报告。

零 `unsafe`、零 FFI，仅依赖纯注册表包 `toml` 与 `semver`。

## 安装

### 命令行工具（CLI）

通过 `lin install` 直接安装 `lin-audit` 可执行文件：

```sh
lin install lin-community/lin-audit
```

### 作为库引入

由于包名包含连字符，按 C16 规范在 `lin.toml` 中使用下划线内联表别名引入：

```toml
[dependencies]
lin_audit = { pkg = "lin-community/lin-audit", version = ">=0.5.0" }
```

## 快速开始

```lin
import lin_audit
import std.os

pub fun RunAudit(rootDir: String) {
	let opts = lin_audit.AuditOptions{
		maxFileLines: 600
		maxTestLines: 800
		allowUnsafe: false
		allowFfi: false
		checkC1ToC20: true
	}
	match lin_audit.AuditWorkspace(rootDir, opts) {
		.Ok(report) => {
			os.WriteStdout(lin_audit.FormatTerminal(report, false))
			_ = lin_audit.FormatJson(report)
			_ = lin_audit.FormatSarif(report)
		}
		.Err(e) => os.WriteStderr("error: " + e.ToString() + "\n")
	}
}
```

命令行入口位于 [`cmd/lin-audit/main.lin`](cmd/lin-audit/main.lin)（已声明为 `[[bin]]`，遵循 C14 与库 `src/` 隔离）。

### 语义 API 与行为边界 Diff（`lin-audit diff`）

支持对比官方 `lin audit --json` 报告、`.lins.lock` 快照、前后两次 `lin inspect --format json` 快照以及 `lin-audit --json` 审计报告，自动识别破坏性公开 API 变更、安全约束移除（`@NoGC`/`@NoAlloc`/`@NoBlocking`/`@Pure`）、新增能力导入（`std.ffi`/`std.net`/`std.http`/`std.process`/`std.os`/`std.fs`/`std.tls`）、新增 FFI 属性（`@Extern`/`@Link`），并前向兼容 `schemaVersion >= 2` 的函数级 `effects` 扩展：

```sh
lin inspect . --format json > after-inspect.json
lin-audit diff --before-inspect before-inspect.json --after-inspect after-inspect.json \
  --fail-on-breaking --fail-on-risk
```

同时支持 `--before-official-audit <a.json> --after-official-audit <b.json>`、`--before-lins-lock <a.lock> --after-lins-lock <b.lock>`、`--before-audit <a.json> --after-audit <b.json>` 以及 `--json` 输出供 CI / AI Agent 消费。

## 公开 API

- `Severity`：`Info`、`Warn`、`Error`（提供 `AsString()`、`SarifLevel()`、`Badge()`、`Equals(other)`）
- `Finding`：`{ ruleId: String; severity: Severity; file: String; line: I64; message: String }`
- `AuditOptions`：`{ maxFileLines: I64 = 600; maxTestLines: I64 = 1200; allowUnsafe: Bool = false; allowFfi: Bool = false; checkC1ToC20: Bool = true }`
- `AuditReport`：`{ filesScanned: I64; findings: List[Finding] }`（提供 `ErrorCount()`、`WarnCount()`、`InfoCount()`、`Passed()`）
- `AuditError`：`EmptyRootDir`、`NotFound(String)`、`NotADirectory(String)`、`MaxDepthExceeded(String)`、`Io(String)`（提供 `ToString()`）
- `AuditWorkspace(rootDir: String, opts: AuditOptions) -> AuditReport ! AuditError`
- `FormatTerminal(report: AuditReport, noColor: Bool) -> String`
- `FormatJson(report: AuditReport) -> String`
- `FormatSarif(report: AuditReport) -> String`
- `RuleCatalog() -> List[RuleMeta]`
- `AuditManifestText` / `AuditLockfileText` / `AuditFileEncoding` / `AuditLinSourceText` / `CheckUtf8BomCrlf`
- `DiffError` / `ChangeSeverity` / `DiffEntry` / `BehaviorDiffReport`（提供 `BreakingCount()`、`RiskCount()`、`AdditiveCount()`、`InfoCount()`、`Passed()`）
- `DiffInspectJson(beforeJson: String, afterJson: String) -> BehaviorDiffReport ! DiffError`
- `DiffAuditJson(beforeJson: String, afterJson: String) -> BehaviorDiffReport ! DiffError`
- `DiffOfficialAuditJson(beforeJson: String, afterJson: String) -> BehaviorDiffReport ! DiffError`
- `DiffLinsLock(beforeLock: String, afterLock: String) -> BehaviorDiffReport`
- `MergeBehaviorDiffs(a: BehaviorDiffReport, b: BehaviorDiffReport) -> BehaviorDiffReport`
- `FormatDiffTerminal(report: BehaviorDiffReport, noColor: Bool) -> String`
- `FormatDiffJson(report: BehaviorDiffReport) -> String`

## 内置规则（19 条）

`0.5.0` 已去除与官方 `lin lint` / 编译器重复的规则（`LIN001`、`LIN004`、`LIN005`），并在字节级扫描路径引入 SIMD 加速。

| 规则编号 | 级别 | 说明 |
| :--- | :---: | :--- |
| `MANIFEST001` | `Error` | `lin.toml` 或 `lin.lock` 残留本地路径依赖。 |
| `MANIFEST002` | `Warn` | `[package]` 缺少或为空：`description`、`description_zh`、`license`、`lin`。 |
| `MANIFEST003` | `Error` | 含连字符的注册表依赖未起下划线内联表别名（C16）。 |
| `MANIFEST004` | `Error` | 非法 SemVer 版本号、版本号带 `v` 前缀或 `lin.lock` 版本不满足约束。 |
| `MANIFEST005` | `Error` | 在 `lin.toml` 手写 `pure` 字段（应由索引器自动识别）。 |
| `MANIFEST006` | `Error` | `lin.toml` 或 `lin.lock` TOML 语法错误。 |
| `MANIFEST007` | `Error` | `[dependencies]` 出现 `^0.x` 约束（覆盖直接字符串与 inline-table），建议改为 `>=0.x.y`。 |
| `HYGIENE001` | `Error` | 文件开头存在 UTF-8 BOM（`EF BB BF`）。 |
| `HYGIENE002` | `Warn` | 检测到 CRLF（`\r\n`）行尾。 |
| `HYGIENE003` | `Warn` | 源码行数超过限制（默认非测试 `600` 行 / 测试 `800` 行）。 |
| `HYGIENE004` | `Error` | 存在本机用户绝对路径前缀或旧仓库地址泄漏。 |
| `HYGIENE005` | `Warn` | 文件名匹配 `*_part<N>.lin`，建议拆分为语义化文件名。 |
| `SAFE001` | `Error` | 非测试源码出现 `std.ffi` / `core.ffi` / `@Extern` / `@Link`。 |
| `SAFE002` | `Error` | 在 `allowUnsafe = false` 时出现 `unsafe`。 |
| `SAFE003` | `Error` | 非测试 `unsafe` 块或语句在同行或前 3 行非空行缺少 `// SAFETY:`（即使 `allowUnsafe = true` 仍强制报错）。 |
| `SEC001` | `Error` | 非测试源码存在高危硬编码密钥字面量（私钥头、`ghp_`、`AKIA[0-9A-Z]{16}`、`sk-live-`、`sk-proj-`）；跳过测试、基准与注释。 |
| `API001` | `Warn` | 非测试 `pub fun` 返回类型含裸 `! String`，建议使用具名错误枚举。 |
| `LIN001` | `Warn` | 调用即将废弃的 `I64ToString`，建议改为 `x.ToString()`（C15）。 |
| `LIN002` | `Error` | 顶层 `const Array` 声明，建议改为 `.rodata Slice[T]`（C3）。 |
| `LIN003` | `Error` | 库目录 `src/` 内定义了 `pub fun Main()`（C14）。 |

## 性能基线（Performance Baselines）

历史基线实测环境：`aarch64-macos` / `lin 0.21.0`（`lin bench . --samples 5 --time 200ms`）：

| 基准项 | 中位数（Median） | 吞吐（Throughput） | B/op | allocs/op |
| :--- | :---: | :---: | :---: | :---: |
| `BenchScanSingleFile20KB` | `1.2 ms` | `16.4 MB/s` | `1.0 KB` | `44` |
| `BenchAuditLockfile50Pkgs` | `1.3 ms` | `9.2 MB/s` | `182.0 KB` | `2146` |
| `BenchFormatSarif100` | `224.3 us` | `-` | `45.6 KB` | `407` |
| `BenchCheckUtf8BomCrlf` | `22.5 us` | `871.4 MB/s` | `0 B` | `0` |

## 已知限制（Known Limitations）

- 基于行扫描与注释/字符串掩码的轻量词法分析器，而非完整编译器 AST 解析；极复杂的跨行 `match` / `spawn` 建议结合人工复核。
- 遍历工作区时自动跳过符号链接以及 `.git`、`.lin`、`node_modules`、`target` 目录。
- `cmd/lin-audit/main.lin` 已通过 `[[bin]]` 暴露，可直接通过 `lin install lin-community/lin-audit` 或 `lin build cmd/lin-audit` 构建。
- 最低兼容 Lin `>=0.22.0`。

## 相关链接

- Lin 官方仓库：https://github.com/linlang-dev/lin
- 开源协议：Apache-2.0
