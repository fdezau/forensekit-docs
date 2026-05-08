# ForenseKit

**Digital Forensic Intelligence Tool**

A next-generation forensic toolkit built in Rust. Collect, analyze, verify, and manage digital forensic evidence from a single binary.

![ForenseKit](https://img.shields.io/badge/version-2.0-violet) ![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Windows%20%7C%20macOS-blue) ![Binary](https://img.shields.io/badge/binary-5.5MB-green) ![RAM](https://img.shields.io/badge/RAM-5.5MB-green) ![Deps](https://img.shields.io/badge/dependencies-0-brightgreen)

## Highlights

| Metric | Value |
|---|---|
| Binary size | **5.5 MB** |
| RAM usage | **5.5 MB** |
| Forensic modules | **30+** |
| Forensic checks | **85+** |
| External dependencies | **0** |
| Platforms | Linux, Windows, macOS |

## Features

### Collection & Analysis
- System, users, processes, network, and persistence artifacts
- Browser forensics across 8 engine families
- Dark web, VPN, cryptocurrency, messaging, cloud, and email forensics
- Anti-forensics detection, file carving, and pattern scanning
- Deepfake detection, IoT forensics, and ransomware indicators
- Compliance checks (GDPR, HIPAA)

### Evidence Integrity
- SHA-256 hashing on all collected artifacts
- Ed25519 digital signatures with vendor signing key
- Automatic Chain of Custody generation
- Tamper detection with per-file verification
- Signed evidence packages with independent verification

### Forensic Console (GUI)
- Web-based dashboard running on localhost
- Case management with SLA tracking and deadline extensions
- Keyword search with cross-case IOC correlation
- Evidence file viewer with syntax highlighting
- Forensic team management with industry-standard roles
- Private analyst workspace (work log, notes, tags)
- Export endpoints for reports and evidence

### Case Management
- Professional case identification and tracking system
- Organized case structure by contractor and subject
- Auto-generated executive summary
- Auto-generated remediation checklist
- Court-ready and technical report templates
- SLA tracking with extension history and audit trail

### Reports
- **Court-ready**: Executive summary, scope, methodology, findings, conclusions, limitations, analyst declaration with signature blocks
- **Technical**: Assessment overview, modules executed, files collected, integrity verification, remediation recommendations

## Quick Start

```bash
# Collect forensic artifacts
forensekit collect --contractor "ACME Corp" --subject "John Doe" --purpose legal --priority high

# Verify evidence package integrity
forensekit verify --package output/ACME-Corp/John-Doe/FK-FD-20260507-0001.tar.gz

# Launch forensic console (GUI)
forensekit console --port 8080 --output ./output

# Free evaluation (3 cases, limited capabilities)
forensekit collect --target linux-triage
```

## Evidence Verification

ForenseKit generates verifiable evidence packages. Any post-generation modification invalidates verification.

```
ForenseKit Evidence Verification
================================
Archive signature: VALID
Manifest signature: VALID
File hashes: VALID
Verification result: PASSED
```

If tampered:

```
File hashes: FAILED
Modified files:
- REPORT.txt
Verification result: FAILED
```

## Forensic Console

Launch the web-based forensic console:

```bash
forensekit console --port 8080 --output ./output
```

Access `http://localhost:8080` for:

- 📊 Dashboard with case statistics, SLA tracking, and risk scores
- 📁 Case browser organized by contractor and subject
- 🔍 Keyword search with cross-case correlation
- ✅ Evidence package verification with detailed results
- 📝 Private analyst workspace (never included in evidence packages)
- 📥 Export endpoints for reports and chain of custody

## Licensing

| Plan | Description |
|---|---|
| **Free Evaluation** | 3 cases, limited capabilities, GUI viewer (read-only) |
| **Personal CLI** | Full forensic collection from terminal (Starter / Professional / Complete) |
| **Personal CLI + GUI** | CLI + web-based forensic console (Starter / Professional / Complete) |
| **Enterprise** | Full modules, team management, all features |

Visit [forensekit.fdevpe.com](https://forensekit.fdevpe.com) for pricing and details.

## Download

ForenseKit is distributed as a single static binary. No installation required.

Contact us for access:
- 🌐 [forensekit.fdevpe.com](https://forensekit.fdevpe.com)
- 💬 [WhatsApp](https://wa.me/51969940820)
- 📧 contacto@fdevpe.com

## Built With

- **Rust** — Memory-safe, blazing fast
- **Axum** — Async web framework for the console
- **HTMX** — Interactive UI without heavy JavaScript
- **Ed25519** — Digital signatures for evidence integrity

---

© 2026 ForenseKit by [FDev](https://fdevpe.com). All rights reserved.
