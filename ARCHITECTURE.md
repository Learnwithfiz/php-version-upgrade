# RChanger Enterprise Architecture (v2.0.4)

RChanger Enterprise (`phpversionupgrade.com`) is designed around a deterministic 5-stage static analysis and AST transformation pipeline that upgrades legacy **PHP 5.6–7.4** applications to **PHP 8.2–8.5** without modifying SQL queries or requiring external Composer autoloaders.

---

## 5-Stage Compiler Pipeline

1. **Pre-Parse Normalization & AST Indexer (`nikic/php-parser`):**
   - Normalizes legacy short open tags (`<?`) via `ShortOpenTagNormalizer` (`token_get_all`).
   - Indexes classes, inheritance chains, dynamic loader bindings (CodeIgniter super-objects), constants, and file dependencies across non-Composer monoliths.
2. **Law R0 SQL Sink & Byte-Span Freeze (`SqlSpanIndex`, `SqlSinkRegistry`):**
   - Identifies all SQL literals, concatenated strings, heredocs, and database sinks (`mysqli`, `PDO`, `CI_DB`, `wpdb`).
   - Locks SQL token ranges so no refactoring pass can alter query strings or database parameters.
   - Runs an independent post-transform `token_get_all` verification oracle (`SqlProtectionAnalyzer::verifyIndependentTokenDiff`) prior to writing any file.
3. **3-Tier Execution Gating (`RuleCatalogRegistry`, `AssistApprovalRegistry`):**
   - **`AUTO` (`82` Rules):** Deterministic syntactic fixes proven idempotent and dual-runtime safe (`SAFE_TRANSFORM`).
   - **`ASSIST` (`127` Rules):** Content-hash per-hunk gated remediations requiring explicit engineer approval (`AssistApprovalRegistry`).
   - **`REPORT` (`493` Rules):** Diagnostic detection rules, OWASP taint tracing, and Law R4 `MANUAL_REVIEW` advisories.
4. **Dual-Runtime Verification (Law R2: PHP 7.4 ↔ 8.5):**
   - Attributes such as `#[\AllowDynamicProperties]` and `#[\ReturnTypeWillChange]` are emitted as standalone single-line statements so PHP 7.4 parses `#` natively as a comment while PHP 8.2+ compiles it as an attribute.
   - Null-coalescing (`?? null`, `?? []`) and `is_countable()` shims prevent runtime `TypeError` / warnings across both runtimes.
5. **Atomic Backup, Quality Gate & SQA Packaging (`QualityGateEngine`):**
   - Saves pre-patch originals in `<file>.bak` and `R_CHANGER_BACKUP_FILE/`.
   - Verifies syntax integrity (`php -l`) per file; triggers automatic micro-rollback on any syntax divergence.
   - Generates **16 ISO 25010 / SARIF 2.1.0 / ISO 29119** deliverables and 1-click restoration scripts (`RESTORE_ALL_ORIGINAL_FILES.bat` / `.sh` and `rchanger_remediation.patch`).

---

## Zero-Telemetry Air-Gapped Execution

- Runs entirely in local workstation or CI runner memory.
- Verified hardware-locked offline licensing (`RCH1.` HMAC-SHA256 key format).
- Zero source code bytes, `.env` secrets, or database schemas ever leave the host machine.
