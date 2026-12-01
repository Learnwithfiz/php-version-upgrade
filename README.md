# RChanger Enterprise — Automated PHP Version Upgrade & SQA Intelligence

<div align="center">

[![Version](https://img.shields.io/badge/Release-v2.0.4-2563eb?style=for-the-badge)](https://phpversionupgrade.com)
[![AST Rules](https://img.shields.io/badge/Deterministic%20Rules-702%20Rules-0891b2?style=for-the-badge)](./RULES_CATALOG.md)
[![PHP Support](https://img.shields.io/badge/PHP%20Matrix-5.6%20%E2%86%92%208.5-6366f1?style=for-the-badge&logo=php&logoColor=white)](./ARCHITECTURE.md)
[![Offline](https://img.shields.io/badge/Security-100%25%20Offline%20Air--Gapped-10b981?style=for-the-badge)](./SECURITY.md)
[![Compliance](https://img.shields.io/badge/SQA-ISO%2025010%20%7C%20SARIF%202.1.0-8b5cf6?style=for-the-badge)](./SQA_DELIVERABLES.md)

**Automated PHP Version Update, PHP Version Upgrade & Legacy Codebase Modernization Tool (PHP 5.6–7.4 → PHP 8.2 / 8.5)**

[Official Website](https://phpversionupgrade.com) &bull; [Live Docs](https://phpversionupgrade.com/docs) &bull; [702 Rules Catalog](./RULES_CATALOG.md) &bull; [16 SQA Reports](./SQA_DELIVERABLES.md) &bull; [Free 3-File Sample Audit](https://wa.me/8801718465130?text=Hello%2C%20I%20would%20like%20a%20Free%203-File%20PHP%20Upgrade%20Sample%20Audit.)

</div>

---

> **Proprietary Distribution Notice:** This repository hosts the official documentation, architectural specification, rule catalog, CI/CD templates, and sample SQA deliverables for **RChanger Enterprise**. Core engine source code and compiled commercial binaries are proprietary, offline-licensed, and **not** published in public source repositories.

---

## Overview: Why RChanger Enterprise?

Organizations running mission-critical legacy PHP applications (**PHP 5.6, 7.0, 7.1, 7.2, 7.3, 7.4**) face a critical dilemma when trying to **update PHP version** or **change PHP version** to modern **PHP 8.2, 8.3, 8.4, or 8.5**:

1. **Manual refactoring takes 4–8 weeks** and introduces human bugs in database queries and financial logic.
2. **Generative AI / LLMs hallucinate**, mutate SQL clauses, alter rounding formulas, and violate strict NDA / data-privacy policies by uploading proprietary source code to the cloud.
3. **Standard analyzers** often require modern Composer / PSR-4 autoloaders and cannot guarantee SQL sink immutability on procedural or CodeIgniter 2.x/3.x monoliths.

**RChanger Enterprise (`v2.0.4`)** solves this with a **100% offline, air-gapped 5-stage deterministic AST compiler** featuring **702 verified rules**, **Law R0 SQL Query Sanctity**, and **16 boardroom-ready ISO 25010 / SARIF SQA deliverables**.

---

## Core Architectural Invariants (Sovereign Laws R0 – R4)

```mermaid
flowchart TD
    A["Legacy PHP Codebase (PHP 5.6 - 7.4 / CodeIgniter / Raw OOP)"] --> B["Stage 1: Cross-File AST Indexer & Topology Map"]
    B --> C["Stage 2: Law R0 SQL Sink & Byte-Span Freeze"]
    C --> D["Stage 3: Call Graph & Inheritance Signature Resolver"]
    D --> E["Stage 4: 3-Tier Deterministic AST Transformations (702 Rules)"]
    E --> F["Stage 5: Dual-Runtime Syntax & Token-Stream Gate (7.4 <-> 8.5)"]
    F -->|Verified Zero SQL Drift| G["Atomic Commit + Pre-Patch Backup + 16 SQA Reports"]
    F -->|Diverged| H["Instant Micro-Rollback to Pristine Snapshot"]
```

| Law | Principle | Engineering Guarantee |
| :--- | :--- | :--- |
| **Law R0** | **SQL Query Sanctity** | Locks every SQL literal, heredoc, and database sink (`mysqli`, `PDO`, `CI_DB`, `wpdb`) by byte-offset & token-stream oracle. **Zero SQL drift.** |
| **Law R1** | **Formula & Logic Lock** | Protects arithmetic, tax rounding, and financial billing branches from silent coercion mutations. |
| **Law R2** | **Dual-Runtime Compatibility** | Modernized code executes cleanly on **both PHP 7.4 and PHP 8.2–8.5** for zero-downtime rolling upgrades. |
| **Law R3** | **Atomic Pre-Patch Backup** | Automatically writes timestamped snapshots (`R_CHANGER_BACKUP_FILE/`) with 1-click rollback (`RESTORE_ALL_ORIGINAL_FILES.*` / `git apply -R`). |
| **Law R4** | **Never Guess Ambiguity** | Uncertain dynamic constructs (`$$var`, `$obj->$method()`, `eval`) are preserved untouched and flagged as `MANUAL_REVIEW`. |

---

## Comparison: RChanger v2.0.4 vs Rector vs PHPStan vs Manual Refactoring

| Capability | RChanger Enterprise v2.0.4 | Rector PHP | PHPStan / PHPCompatibility | Manual Refactoring |
| :--- | :--- | :--- | :--- | :--- |
| **SQL Query Sanctity (Law R0)** | **Guaranteed (Byte + Token Freeze)** | No | No (Read-only) | Prone to human error |
| **Non-Composer / Raw Procedural PHP** | **Native Zero-Config** | Requires PSR-4 / Composer | Requires Autoloader | High labor cost |
| **CodeIgniter 2.x / 3.x Super-Object** | **Deep Adapter & Dynamic Props** | Limited | Partial | Slow manual patching |
| **100% Offline & Air-Gapped Security** | **Yes (Standalone Local Binary)** | Composer / Packagist | Composer / Packagist | High dev exposure |
| **Dual PHP 7.4 ↔ 8.5 Compatibility** | **Yes (Deterministic Shims)** | Target-only rewrite | Analysis only | Complex dual-testing |
| **Formal SQA Deliverables** | **16 Audit Reports + SARIF 2.1.0** | Diff only | SARIF plugin | Manual spreadsheets |
| **Speed (100k–200k LOC)** | **~60 Seconds** | Hours (if autoloadable) | Minutes (report only) | 4 to 8 Weeks |

---

## Example AST Refactorings (PHP 5.6–7.4 → PHP 8.2 / 8.5)

### 1. CodeIgniter / Legacy Class Dynamic Properties & PHP 4 Constructor

**Before (Fails/Warns on PHP 8.0–8.5):**
```php
<?php
class OrderDatabase {
    function OrderDatabase($host, $user, $pass) {
        $this->conn = mysqli_connect($host, $user, $pass);
    }

    public function hydrate($data) {
        $this->subtotal = $data[subtotal];
    }
}
```

**After (Dual-Compatible PHP 7.4 ↔ 8.5 with Law R0):**
```php
<?php
#[\AllowDynamicProperties]
class OrderDatabase {
    public function __construct($host, $user, $pass) {
        $this->conn = mysqli_connect($host, $user, $pass);
    }

    public function hydrate($data) {
        $this->subtotal = $data['subtotal'] ?? null;
    }
}
```

### 2. PHP 8.4 / 8.5 Implicit Nullable & Null-Safe String/Count Guards

**Before:**
```php
<?php
function sanitizeSku(string $sku = null, array $meta = null) {
    $clean = trim($sku);
    return strtoupper($clean) . '-' . count($meta);
}
```

**After:**
```php
<?php
function sanitizeSku(?string $sku = null, ?array $meta = null) {
    $clean = trim((string) ($sku ?? ''));
    return strtoupper($clean) . '-' . (is_countable($meta) ? count($meta) : 0);
}
```

---

## Supported Platforms & Official v2.0.4 Artifacts

Download official signed packages from the [**RChanger Enterprise Portal**](https://phpversionupgrade.com/#platforms) and verify integrity with SHA-256:

| Platform | Package Name | Size | Prerequisites | Official SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 10/11 & Server** | `RChanger_Windows_Desktop_v2.0.4.zip` | `36.9 MB` | Zero (Portable PHP Bundled) | `AFA4E803660EFE25D87A549F4FCC989791883E03D88DAD9EC4A785166A62B174` |
| **Linux Server / Desktop** | `RChanger_Linux_Desktop_Server_v2.0.4.zip` | `7.5 MB` | Host PHP 8.0+ CLI | `79B9486D2464A49F1FA1EE9A0129F06D61DD00033FBE31754FDBFB5F5D881B4C` |
| **macOS Universal (M1–M4 & x64)** | `RChanger_macOS_Desktop_v2.0.4.zip` | `7.6 MB` | Homebrew PHP 8.0+ | `C3D44DD7964F05F406C46898765F55C19D1A9BAEAFBEA2873AEDE026D1E90DED` |
| **Docker & CI/CD Runners** | `RChanger_Docker_CICD_v2.0.4.zip` | `1.2 MB` | Docker / CI Runner | `9276F985A773C019BA8BFFB885FD63644CAE7B47F1F547CCEEAD3D5913E92689` |

---

## Quick-Start CLI & DevSecOps CI/CD Usage

```bash
# 1. Inspect local Hardware Node ID
./RChanger_Pro.exe --node-id

# 2. Read-only Dry Run Audit (0 files modified; generates 16 SQA reports)
./RChanger_Pro.exe --dir="C:\xampp\htdocs\legacy-app" --target=8.5 --dry-run

# 3. Surgical Single-File Upgrade
./RChanger_Pro.exe --file="C:\xampp\htdocs\legacy-app\Checkout.php" --target=8.5

# 4. Full Offline Upgrade + Atomic Rollback Backup
./RChanger_Pro.exe --dir="C:\xampp\htdocs\legacy-app" --target=8.5
```

See [`.github/workflows/rchanger-php-upgrade-example.yml`](./.github/workflows/rchanger-php-upgrade-example.yml) for a full DevSecOps PR quality-gate pipeline with automated rollback.

---

## Free 3-File Sample Proof of Concept

Want to verify refactoring accuracy on your own legacy PHP files before ordering an offline license?

1. Send **1 to 3 legacy PHP files** directly to our engineering desk via WhatsApp ([**+8801718465130**](https://wa.me/8801718465130)) or [open an audit request issue](./.github/ISSUE_TEMPLATE/free_audit_request.md).
2. We execute an offline AST scan and return the **PHP 8.2 / 8.5 refactored code diff** alongside an **ISO 25010 & SARIF compliance report** completely **FREE**.

---

## Commercial Licensing Plans (1-Year Annual Offline Node-Lock)

| Edition | Allocation | Price (Annual) | Highlights |
| :--- | :--- | :--- | :--- |
| **Personal** | 1 User &bull; 1 Node | **$149 / year** | Full Project + Single File Modes, 702 AST Rules, 16 SQA Reports |
| **Team Package** | 5 Users &bull; 5 Nodes | **$599 / year** | Multi-OS team nodes, CI/CD guidance, Priority WhatsApp & Email Desk |
| **Enterprise User** | 20 Nodes + Wildcard `*` | **$1,499 / year** | Ephemeral Docker, GitHub Actions & GitLab CI Exit Gates + Architecture Onboarding |
| **Custom Support** | Page-Wise / Hourly | **Custom Quote** | Managed legacy PHP / CodeIgniter upgrade & `MANUAL_REVIEW` resolution by senior engineers |

---

## Documentation Index

- [**ARCHITECTURE.md**](./ARCHITECTURE.md) — 5-Stage AST Compiler, Laws R0–R4, Dual-Runtime Shims & Rollback Design
- [**RULES_CATALOG.md**](./RULES_CATALOG.md) — 702-Rule Registry Breakdown, CodeIgniter & PHP 8.0–8.5 Verification
- [**SQA_DELIVERABLES.md**](./SQA_DELIVERABLES.md) — Complete Guide to All 16 ISO 25010 / SARIF 2.1.0 Reports
- [**CHANGELOG.md**](./CHANGELOG.md) — `v2.0.4` Release Notes & Empirical Verification Tallies
- [**SECURITY.md**](./SECURITY.md) — Air-Gapped Privacy Guarantee, Checksums & Disclosure Policy
