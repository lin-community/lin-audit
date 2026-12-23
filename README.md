# lin-audit

Pure-Lin static analyzer, manifest/lockfile dependency auditor, and C1–C20 hygiene checker for Lin workspaces. Outputs Terminal (rounded-box ANSI with `NO_COLOR` support), JSON, and SARIF 2.1.0 reports ready for GitHub Code Scanning.

Zero `unsafe`, zero FFI, and pure registry dependencies (`toml`, `semver`).

## Installation

### CLI

Install the `lin-audit` binary via `lin install`:

```sh
lin install lin-community/lin-audit
```

### Library

Add `lin-audit` to your `lin.toml` (using an underscore alias per C16):

```toml
[dependencies]
lin_audit = { pkg = "lin-community/lin-audit", version = ">=0.2.0" }
```

## Quick Start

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
			// Or emit machine-readable JSON / SARIF 2.1.0:
			_ = lin_audit.FormatJson(report)
			_ = lin_audit.FormatSarif(report)
		}
		.Err(e) => os.WriteStderr("error: " + e + "\n")
	}
}
```

A CLI entrypoint is provided at [`cmd/lin-audit/main.lin`](cmd/lin-audit/main.lin) (exposed as `[[bin]]` and kept outside library `src/` per C14).

## Public API

- `Severity`: `Info`, `Warn`, `Error` (`AsString()`, `SarifLevel()`, `Badge()`, `Equals(other)`)
- `Finding`: `{ ruleId: String; severity: Severity; file: String; line: I64; message: String }`
- `AuditOptions`: `{ maxFileLines: I64 = 600; maxTestLines: I64 = 800; allowUnsafe: Bool = false; allowFfi: Bool = false; checkC1ToC20: Bool = true }`
- `AuditReport`: `{ filesScanned: I64; findings: List[Finding] }` (`ErrorCount()`, `WarnCount()`, `InfoCount()`, `Passed()`)
- `AuditWorkspace(rootDir: String, opts: AuditOptions) -> AuditReport ! String`
- `FormatTerminal(report: AuditReport, noColor: Bool) -> String`
- `FormatJson(report: AuditReport) -> String`
- `FormatSarif(report: AuditReport) -> String`
- `RuleCatalog() -> List[RuleMeta]`
- `AuditManifestText(relPath, src, opts, findings)`
- `AuditLockfileText(relPath, src, findings)`
- `AuditFileEncoding(relPath, rawBytes, isLinFile, opts, findings) -> EncodingCheckResult`
- `AuditLinSourceText(relPath, src, opts, findings)`
- `CheckUtf8BomCrlf(data: Slice[U8]) -> EncodingCheckResult`

## Rules (17 Built-in)

| Rule ID | Severity | Description |
| :--- | :---: | :--- |
| `MANIFEST001` | `Error` | Local path dependency residue in `lin.toml` or `lin.lock`. |
| `MANIFEST002` | `Warn` | Missing or empty `[package]` metadata (`description`, `description_zh`, `license`, `lin`). |
| `MANIFEST003` | `Error` | Hyphenated registry dependency key without underscore inline-table alias (C16). |
| `MANIFEST004` | `Error` | Invalid SemVer version, leading `v` prefix, or lockfile constraint mismatch (`semver`). |
| `MANIFEST005` | `Error` | Hand-written `[package].pure` field (auto-detected by registry indexer). |
| `MANIFEST006` | `Error` | Malformed TOML in `lin.toml` or `lin.lock` (`toml`). |
| `HYGIENE001` | `Error` | UTF-8 BOM (`EF BB BF`) at start of file. |
| `HYGIENE002` | `Warn` | CRLF (`\r\n`) line endings detected. |
| `HYGIENE003` | `Warn` | Source file exceeds line limit (default `600` non-test / `800` test). |
| `HYGIENE004` | `Error` | Hardcoded local user path prefix or legacy repository URL leak. |
| `SAFE001` | `Error` | FFI import/attribute (`std.ffi`, `core.ffi`, `@Extern`, `@Link`) in non-test source. |
| `SAFE002` | `Error` | `unsafe` keyword in source when `allowUnsafe` is `false`. |
| `LIN001` | `Warn` | Deprecated `I64ToString` call; prefer `x.ToString()` (C15). |
| `LIN002` | `Error` | Top-level `const` `Array` declaration; prefer `.rodata` `Slice[T]` (C3). |
| `LIN003` | `Error` | `pub fun Main()` defined in library `src/` (C14). |
| `LIN004` | `Error` | Bare `for` loop immediately after `=>` in `match` arm (`ISSUE-071`). |
| `LIN005` | `Warn` | Early `return` inside `spawn` block may drop return value (C2 / `ISSUE-057`). |

## Performance Baselines

Measured on `aarch64-macos` with `lin 0.20.2` (`lin bench . --samples 5 --time 200ms`):

| Benchmark | Median | Throughput | B/op | allocs/op |
| :--- | :---: | :---: | :---: | :---: |
| `BenchScanSingleFile20KB` | `4.8 ms` | `4.1 MB/s` | `1 B` | `0` |
| `BenchAuditLockfile50Pkgs` | `4.7 ms` | `2.6 MB/s` | `183.4 KB` | `2168` |
| `BenchFormatSarif100` | `755.2 us` | `-` | `40.9 KB` | `307` |
| `BenchCheckUtf8BomCrlf` | `262.3 us` | `74.8 MB/s` | `0 B` | `0` |

## Known Limitations

- Lexical line-oriented scanner (with comment/string masking) rather than a full compiler AST parser; complex multi-line `match` or `spawn` constructs may require manual review.
- Symbolic links and `.git`, `.lin`, `node_modules`, and `target` directories are skipped during workspace traversal.
- `cmd/lin-audit/main.lin` is exposed via `[[bin]]` for `lin install lin-community/lin-audit` and `lin build cmd/lin-audit`.
- Requires Lin `>=0.21.0` (verified on `0.21.0`).

## Links

- Lin language: https://github.com/linlang-dev/lin
- License: Apache-2.0
