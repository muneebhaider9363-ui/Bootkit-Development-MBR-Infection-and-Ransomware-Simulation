# x86-MBR-Bootkit-Simulation

> **Pre-Boot Storage Integrity, Sector Subversion & Defensive Controls**

<div align="center">

[![Assembly](https://img.shields.io/badge/Language-x86_16--bit_ASM-blue.svg)](#)
[![NASM](https://img.shields.io/badge/Assembler-NASM-orange.svg)](https://www.nasm.us/)
[![VirtualBox](https://img.shields.io/badge/Hypervisor-VirtualBox-183A61.svg)](https://www.virtualbox.org/)
[![Security](https://img.shields.io/badge/Focus-Firmware_%26_Storage_Defense-darkred.svg)](#)
[![Status](https://img.shields.io/badge/Scope-Academic_Lab-green.svg)](#)

*An academic lab evaluation demonstrating how unencrypted BIOS-era boot sectors can be altered offline or via raw disk tooling, and why UEFI Secure Boot and full-disk encryption are required.*

</div>

---

## Project Overview

This repository documents a controlled research exercise on low-level storage security. Legacy BIOS environments treat early disk sectors as an implicit trust boundary, so operating-system credentials alone do not prevent pre-kernel modification when block images are exposed.

### Key Highlights

- **Pre-Boot Risk Modeling** - Examines how sector-level edits precede kernel initialization and disrupt availability.
- **Sandboxed Hypervisor Workflow** - Uses snapshot-backed virtual disks to avoid touching host storage.
- **Sector Layout Analysis** - Maps early block boundaries and partition-table impact during raw image inspection.
- **Control Verification** - Contrasts legacy BIOS behavior against Secure Boot and hardware encryption defenses.

---

## Technical Architecture

### System Design Overview

```text
┌───────────────────┐     ┌────────────────────┐     ┌───────────────────┐
│ VirtualBox VM     │────▶│ Raw Disk Image     │────▶│ Sector Inspection │
│ (Snapshot Guard)  │     │ (Clone / Remount)  │     │ (Offset Check)    │
└───────────────────┘     └────────────────────┘     └─────────┬─────────┘
                                                               │
                                         ┌─────────────────────┴─────────────────────┐
                                         ▼ (Pre-Kernel Path)                         ▼ (Defensive Controls)
                              ┌─────────────────────┐                     ┌─────────────────────┐
                              │ Boot Interruption   │                     │ UEFI Secure Boot &  │
                              │ (Availability Loss) │                     │ Disk Encryption     │
                              └─────────────────────┘                     └─────────────────────┘
```

### Sector & Control Matrix

| Layer | Primary Focus | Observed Risk | Primary Control |
| :--- | :--- | :--- | :--- |
| **Firmware / Boot** | Early sector execution | Pre-OS boot disruption | UEFI Secure Boot, signed bootloaders |
| **Block Storage** | Partition & header layout | Structural availability loss | Full-disk encryption, TPM key binding |
| **Hypervisor Host** | Disk image management | Unauthorized offline edits | Access controls, immutable snapshots |

---

## Technology Stack

- **[NASM](https://www.nasm.us/)** - Flat binary assembly for fixed-size lab artifacts
- **[VirtualBox](https://www.virtualbox.org/)** - Isolated VM hosting, snapshots, and disk conversion utilities
- **Raw Disk & Hex Utilities** - Offline image inspection and sector-offset verification
- **Git / GitHub** - Version control and documentation

---

## Repository Structure

```text
x86-MBR-Bootkit-Simulation/
├── README.md
├── docs/
└── lab-notes/
```

---

## Development Workflow

### 1. Snapshot & Export

Clone a snapshotted virtual disk into a working raw image inside an isolated lab directory before running any inspection steps.

### 2. Build & Inspect

Assemble fixed-size test binaries with `nasm -f bin` and verify sector boundaries with hex inspection utilities prior to remounting.

### 3. Remount & Revert

Attach the test image to the lab VM to observe boot behavior, then restore the clean snapshot when testing concludes.

---

## Demonstration & Results

- **Boot Interruption** - Unverified early-sector changes prevented normal OS startup in the guest VM.
- **Structural Impact** - Overwriting partition-table offsets caused availability failures even without destructive file erasures.
- **Recovery Boundary** - Snapshot reversion remained necessary once primary partition metadata was altered.

---

## Limitations

- **Firmware Scope** - Legacy 16-bit real-mode assumptions do not apply directly to UEFI-native environments.
- **Tooling Differences** - Cross-platform disk utilities vary in block-handling flags and require strict size checks.
- **Scale Constraints** - Compact lab images do not capture multi-terabyte storage performance trade-offs.

---

## Defensive Mitigations

- **UEFI & Secure Boot** - Enforce signature verification before executing pre-boot code.
- **Full-Disk Encryption** - Pair hardware encryption with TPM-backed keys so unauthorized sector edits cannot yield valid plaintext.
- **Hypervisor Hardening** - Restrict administrative access to disk-cloning commands and VM storage paths.

---

## Future Enhancements

- **Modern Firmware Research** - Evaluate UEFI/GPT attestation and measured-boot policies.
- **Automated Verification** - Add repeatable integrity checks and clean snapshot-restore automation for lab runs.
- **Telemetry Correlation** - Document host-side auditing for unauthorized storage handle requests.

---

## Security & Ethics

This project is strictly for **authorized academic and defensive study**.

- **Isolated Lab Only** - Conducted exclusively on synthetic virtual disks and disposable snapshots.
- **Legal Compliance** - Unauthorized boot-sector modification violates laws such as the CFAA and PECA.
- **No Production Use** - Never apply low-level disk modification workflows to production hardware or unowned systems.

---

## License & Disclaimer

Provided for educational review without warranty. Authors assume no liability for misuse or unauthorized execution outside controlled environments.
