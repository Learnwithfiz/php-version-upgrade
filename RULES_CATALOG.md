# RChanger Enterprise v2.0.4 — 702-Rule Registry & Verification Matrix

RChanger Enterprise enforces a **702-Rule Catalog** governed by `RuleCatalogRegistry::validateInvariants()` (**0 invariant violations**).

---

## Catalog Distribution Summary (`702 Total Rules`)

| Execution Mode | Count | Policy |
| :--- | :---: | :--- |
| **`AUTO`** | **82** | Deterministic AST handlers automatically applied in safe migration mode |
| **`ASSIST`** | **127** | Content-hash hunk-gated transformations requiring approval |
| **`REPORT`** | **493** | Static diagnostics, taint flows, semantic shifts & `MANUAL_REVIEW` flags |
| **Total Registered Rules** | **702** | Verified with 0 catalog invariant violations |

### Assurance Class Breakdown
- **Class A (`56` rules):** Pure syntactic / structural fixes with mathematically invariant semantics.
- **Class B (`153` rules):** Version-guarded, polyfilled, or signature-sensitive transformations (`26` gated in `AUTO`, `127` in `ASSIST`).
- **Class D (`493` rules):** Diagnostic & reporting advisories (`REPORT`).

---

## Core Modernization Categories

### 1. PHP 8.0 – 8.5 Language & Type Compatibility
- **PHP 4 Constructors (`F-01_OLD_CONSTRUCTOR` / `NX-CI-006A`):** Renames class-named constructors in global classes cleanly to `__construct()`.
- **Dynamic Properties (`F-03_ALLOW_DYNAMIC_PROPERTIES`):** Attaches `#[\AllowDynamicProperties]` to legacy DTOs, controllers, and CodeIgniter classes for PHP 8.2–8.5 safety.
- **Unquoted & Undefined Array Keys (`F-02_UNQUOTED_ARRAY_KEY`, `UAK_UNDEFINED_ARRAY_KEY`):** Quotes bare keys and wraps unsafe array reads with `?? null` (preserving reference targets safely).
- **Nullable Parameters (`PHP84_IMPLICIT_NULLABLE`):** Converts implicit nullable types (`string $x = null`) to explicit nullable (`?string $x = null`) for PHP 8.4 / 8.5 compliance.
- **Null-Safe Internal Calls (`NULLARG_STRING_SAFETY`, `COUNT_SAFETY`, `FOREACH_SAFETY`):** Guards `trim()`, `strlen()`, `htmlspecialchars()`, `explode()`, `count()`, and `foreach()` targets.
- **Interface Compatibility (`RETURN_TYPE_WILL_CHANGE`):** Annotates `ArrayAccess`, `IteratorAggregate`, `Countable`, and `JsonSerializable` overrides with `#[\ReturnTypeWillChange]`.
- **`get_parent_class()` & `get_defined_vars()` Isolation (`LNG-14`, `FNC-18`):** Handles PHP 8.3–8.5 deprecations cleanly including traits, closures, and `$http_response_header`.

### 2. CodeIgniter 2.x / 3.x & Legacy Monolith Modernization
- Tracks CI super-object property injection (`$this->load->model()`, `get_instance()->db`).
- Protects Active Record & Query Builder chains (`$this->db->query()`, `$this->db->where()`) under **Law R0**.
- Bridges legacy `mysql_*` database calls cleanly via R0-safe MySQLi shims without mutating SQL syntax.

### 3. Semantic Shift & Security Taint Detection (OWASP & CWE)
- **Loose Comparison Shifts (`0 == "admin"`):** Flags PHP 7 vs PHP 8 comparison behavior changes.
- **Strict Array Search Advisories:** Flags `in_array()` / `array_search()` missing `$strict = true` in auth contexts.
- **Native DB Driver Shifts:** Detects `===` comparisons against MySQLi/PDO columns that return `int`/`float` instead of `string` in PHP 8.1+.
- **Inter-Procedural Taint Analysis:** Traces untrusted HTTP inputs to SQL, `shell_exec`, `unserialize`, and XSS sinks.

---

## Empirical Execution Verification (Rev 5 — Real PHP `7.4.33` ↔ `8.5.12`)

- **Part 1 Playbook Matrix:** `101` core rules (`OOP 15`, `REM 14`, `TYPE 23`, `DB 12`, `LIB 19`, `SEC 12`, `PRJ 6`).
- **Part 2 Empirical Runner (`100` Rules across `PLT`, `OPS`, `LNG`, `FNC`, `CIF`, `APP`):** **`85 PASS, 0 FAIL, 0 WRONG_CLAIM`**, with `15` external-container rules marked `CANNOT_TEST` (MySQL/Redis/SMTP/Apache).
- **Syntax Lint Gate:** **92 files checked in `v2/src/` — 0 errors**.
