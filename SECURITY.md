# Security & Offline Privacy Policy

## 1. 100% Offline, Air-Gapped Execution Model

**RChanger Enterprise** executes 100% locally inside your workstation, private server, or isolated CI/CD container memory:
- **Zero Cloud Telemetry:** No source code, `.env` secrets, credentials, SQL queries, or customer data are ever transmitted over the internet.
- **Cryptographic Verification:** All official downloadable archives publish SHA-256 digests at [https://phpversionupgrade.com/#platforms](https://phpversionupgrade.com/#platforms). Always verify your downloaded binary checksum before execution.
- **Hardware Node-Lock Keys (`RCH1.`):** Offline keys are cryptographically signed using HMAC-SHA256 and verified locally without phone-home activation servers.

## 2. Supported Versions

| Version | Security & Rule Support |
| :--- | :--- |
| **`v2.0.4`** | Supported (Active — 702 AST Rules) |
| `< v2.0.4` | Upgrade recommended |

## 3. Reporting a Vulnerability

If you discover a security concern in RChanger binaries, packaging, checksums, or `phpversionupgrade.com` infrastructure, please report it confidentially rather than opening a public issue:

- **Security & Engineering Email:** `support@phpversionupgrade.com`
- **Direct WhatsApp Engineering Desk:** `+8801718465130`

We respond to verified vulnerability disclosures within **24 hours**.
