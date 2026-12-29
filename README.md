# lin-audit

English | [简体中文](README.zh-CN.md)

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
lin_audit = { pkg = "lin-community/lin-audit", version = ">=0.5.0" }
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
		.Err(e) => os.WriteStderr("error: " + e.ToString() + "\n")
	}
}
```

A CLI entrypoint is provided at [`cmd/lin-audit/main.lin`](cmd/lin-audit/main.lin) (exposed as `[[bin]]` and kept outside library `src/` per C14).

### Semantic API & Behavior Diff (`lin-audit diff`)

Compare official `lin audit --json` reports, `.lins.lock` snapshots, two `lin inspect --format json` snapshots, and/or two `lin-audit --json` reports to catch breaking public API changes, removed safety constraints (`@NoGC`/`@NoAlloc`/`@NoBlocking`/`@Pure`), newly added capability imports (`std.ffi`/`std.net`/`std.http`/`std.process`/`std.os`/`std.fs`/`std.tls`), newly introduced FFI attributes (`@Extern`/`@Link`), and forward-compatible function `effects` expansions (`schemaVersion >= 2`):

```sh
lin inspect . --format json > after-inspect.json
lin-audit diff --before-inspect before-inspect.json --after-inspect after-inspect.json \
  --fail-on-breaking --fail-on-risk
```

Also supports `--before-official-audit <a.json> --after-official-audit <b.json>`, `--before-lins-lock <a.lock> --after-lins-lock <b.lock>`, `--before-audit <a.json> --after-audit <b.json>`, and `--json` for machine-readable CI/AI output.

## Public API

- `Severity`: `Info`, `Warn`, `Error` (`AsString()`, `SarifLevel()`, `Badge()`, `Equals(other)`)
- `Finding`: `{ ruleId: String; severity: Severity; file: String; line: I64; message: String }`
- `AuditOptions`: `{ maxFileLines: I64 = 600; maxTestLines: I64 = 1200; allowUnsafe: Bool = false; allowFfi: Bool = false; checkC1ToC20: Bool = true }`
- `AuditReport`: `{ filesScanned: I64; findings: List[Finding] }` (`ErrorCount()`, `WarnCount()`, `InfoCount()`, `Passed()`)
- `AuditError`: `EmptyRootDir`, `NotFound(String)`, `NotADirectory(String)`, `MaxDepthExceeded(String)`, `Io(String)` (`ToString()`)
- `AuditWorkspace(rootDir: String, opts: AuditOptions) -> AuditReport ! AuditError`
- `FormatTerminal(report: AuditReport, noColor: Bool) -> String`
- `FormatJson(report: AuditReport) -> String`
- `FormatSarif(report: AuditReport) -> String`
- `RuleCatalog() -> List[RuleMeta]`
- `AuditManifestText(relPath, src, opts, findings)`
- `AuditLockfileText(relPath, src, findings)`
- `AuditFileEncoding(relPath, rawBytes, isLinFile, opts, findings) -> EncodingCheckResult`
- `AuditLinSourceText(relPath, src, opts, findings)`
- `CheckUtf8BomCrlf(data: Slice[U8]) -> EncodingCheckResult`
- `DiffError` / `ChangeSeverity` / `DiffEntry` / `BehaviorDiffReport` (`BreakingCount()`, `RiskCount()`, `AdditiveCount()`, `InfoCount()`, `Passed()`)
- `DiffInspectJson(beforeJson: String, afterJson: String) -> BehaviorDiffReport ! DiffError`
- `DiffAuditJson(beforeJson: String, afterJson: String) -> BehaviorDiffReport ! DiffError`
- `DiffOfficialAuditJson(beforeJson: String, afterJson: String) -> BehaviorDiffReport ! DiffError`
- `DiffLinsLock(beforeLock: String, afterLock: String) -> BehaviorDiffReport`
- `MergeBehaviorDiffs(a: BehaviorDiffReport, b: BehaviorDiffReport) -> BehaviorDiffReport`
- `FormatDiffTerminal(report: BehaviorDiffReport, noColor: Bool) -> String`
- `FormatDiffJson(report: BehaviorDiffReport) -> String`

## Rules (19 Built-in)

In `0.5.0`, rules overlapping with official `lin lint` / compiler checks (`LIN001`, `LIN004`, `LIN005`) were deduplicated, and byte-level scanning uses SIMD fast paths.

| Rule ID | Severity | Description |
| :--- | :---: | :--- |
| `MANIFEST001` | `Error` | Local path dependency residue in `lin.toml` or `lin.lock`. |
| `MANIFEST002` | `Warn` | Missing or empty `[package]` metadata (`description`, `description_zh`, `license`, `lin`). |
| `MANIFEST003` | `Error` | Hyphenated registry dependency key without underscore inline-table alias (C16). |
| `MANIFEST004` | `Error` | Invalid SemVer version, leading `v` prefix, or lockfile constraint mismatch (`semver`). |
| `MANIFEST005` | `Error` | Hand-written `[package].pure` field (auto-detected by registry indexer). |
| `MANIFEST006` | `Error` | Malformed TOML in `lin.toml` or `lin.lock` (`toml`). |
| `MANIFEST007` | `Error` | `^0.x` caret constraint in `[dependencies]` (direct string or inline-table); prefer `>=0.x.y`. |
| `HYGIENE001` | `Error` | UTF-8 BOM (`EF BB BF`) at start of file. |
| `HYGIENE002` | `Warn` | CRLF (`\r\n`) line endings detected. |
| `HYGIENE003` | `Warn` | Source file exceeds line limit (default `600` non-test / `800` test). |
| `HYGIENE004` | `Error` | Hardcoded local user path prefix or legacy repository URL leak. |
| `HYGIENE005` | `Warn` | Mechanical `*_part<N>.lin` filename; split into semantic filenames. |
| `SAFE001` | `Error` | FFI import/attribute (`std.ffi`, `core.ffi`, `@Extern`, `@Link`) in non-test source. |
| `SAFE002` | `Error` | `unsafe` keyword in source when `allowUnsafe` is `false`. |
| `SAFE003` | `Error` | Non-test `unsafe` block or expression missing `// SAFETY:` on same line or previous 3 non-empty lines (always enforced even when `allowUnsafe` is `true`). |
| `SEC001` | `Error` | High-risk hardcoded secret literal (private key header, `ghp_`, `AKIA[0-9A-Z]{16}`, `sk-live-`, `sk-proj-`) in non-test source; skips tests, benches, and comments. |
| `API001` | `Warn` | Non-test `pub fun` return type contains bare `! String`; prefer a typed error enum. |
| `LIN001` | `Warn` | Deprecated `I64ToString` call; prefer `x.ToString()` (C15). |
| `LIN002` | `Error` | Top-level `const` `Array` declaration; prefer `.rodata` `Slice[T]` (C3). |
| `LIN003` | `Error` | `pub fun Main()` defined in library `src/` (C14). |

## Performance Baselines

Historical baseline measured on `aarch64-macos` with `lin 0.21.0` (`lin bench . --samples 5 --time 200ms`):

| Benchmark | Median | Throughput | B/op | allocs/op |
| :--- | :---: | :---: | :---: | :---: |
| `BenchScanSingleFile20KB` | `1.2 ms` | `16.4 MB/s` | `1.0 KB` | `44` |
| `BenchAuditLockfile50Pkgs` | `1.3 ms` | `9.2 MB/s` | `182.0 KB` | `2146` |
| `BenchFormatSarif100` | `224.3 us` | `-` | `45.6 KB` | `407` |
| `BenchCheckUtf8BomCrlf` | `22.5 us` | `871.4 MB/s` | `0 B` | `0` |

## Known Limitations

- Lexical line-oriented scanner (with comment/string masking) rather than a full compiler AST parser; complex multi-line `match` or `spawn` constructs may require manual review.
- Symbolic links and `.git`, `.lin`, `node_modules`, and `target` directories are skipped during workspace traversal.
- `cmd/lin-audit/main.lin` is exposed via `[[bin]]` for `lin install lin-community/lin-audit` and `lin build cmd/lin-audit`.
- Requires Lin `>=0.22.0`.

## Links

- Lin language: https://github.com/linlang-dev/lin
- License: Apache-2.0
