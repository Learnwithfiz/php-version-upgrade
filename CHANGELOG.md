# Changelog — RChanger Enterprise

All notable updates and verified releases of **RChanger Enterprise (`phpversionupgrade.com`)** are documented in this file.

---

## [v2.0.4] — 2026-12-01

### Added & Hardened
- **Expanded Catalog to `702` Deterministic Rules (`0` invariant violations):**
  - Added 17 verified Part 2 rules covering `LNG-01..05, 12, 14, 19`, `FNC-02, 06, 11, 13, 15, 16, 17, 28`, and `PLT-04`.
  - Distribution: `82 AUTO` AST handlers, `127 ASSIST` hunk-gated rules, `493 REPORT` diagnostics.
- **Empirical Verification Across Real PHP `7.4.33` & PHP `8.5.12`:**
  - Verified `85 PASS, 0 FAIL, 0 WRONG_CLAIM` across `PLT`, `OPS`, `LNG`, `FNC`, `CIF`, and `APP` integration suites.
  - Confirmed `FNC-18` (`get_defined_vars()` isolation for `$http_response_header`) runs cleanly with `exit=0` on both `7.4.33` and `8.5.12`.
  - Fixed `LNG-14` (`get_parent_class()`) edge cases inside traits, closures, static methods, and parentless classes.
  - Updated `CIF-02`, `LNG-19` (`DateMalformedStringException`), `LNG-05`, and `APP-06` parity checks.
- **SQA & Content-Hash `ASSIST` Gating:**
  - Removed regex `preg_replace*(` from SQA snippet remediators (`AstSnippetRemediator`), enforcing pure AST remediation.
  - Added line-shift-resilient content-hash `ASSIST` approval gating and Separation of Duties (SoD) checks.
- **Cross-Platform Release Builds Updated:**
  - Updated `Windows`, `Linux`, `macOS (Apple Silicon & Intel)`, and `Docker CI/CD` packages with unified SHA-256 digests.

---

## [v2.0.2] — 2026-11-20

### Added
- **Engine V2 Commercial Release:** Multi-pass AST compiler intelligence supporting PHP `5.6`–`7.4` → `8.2`–`8.5`.
- **Law R0 Token-Stream SQL Freeze** and `r0_mysql_compat_shim.php` bridge.
- **16 Automated SQA Deliverables:** ISO 25010 Dashboard, HTML Diff Viewer, OASIS SARIF 2.1.0, HMAC Attestation Certificate, and 1-Click Rollback scripts.
- **Cross-Platform Offline Licensing:** Native standalone Windows `.exe` + bundled PHP runtime, Linux ELF binaries, macOS ARM64/Intel Mach-O binaries, and Docker CI/CD runner.
