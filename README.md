<div align="center">

# ZERO TRUST DEVICE ACCESS

**Compliance · Conditional Access · App protection (MAM)**

![Status](https://img.shields.io/badge/status-planned-555555?style=flat-square)
![Stack](https://img.shields.io/badge/stack-Intune%20%C2%B7%20Conditional%20Access%20%C2%B7%20Defender-111111?style=flat-square)

</div>

---

### 01 · Problem
Staff use company and personal devices to reach email and files. Access must depend on device health, and company data on personal phones must stay contained.

### 02 · Environment
| Item | Detail |
|:--|:--|
| Licenses | Microsoft 365 E5 trial (Intune, Entra ID P2, Defender for Endpoint) |
| Devices | Windows 11 VMs enrolled in Intune, unenrolled iPhone or iPad |
| Tools | Intune admin center, Entra admin center, Defender portal |

### 03 · Architecture
<sub>Diagram goes in `docs/architecture.png`.</sub>

### 04 · Build
<sub>Configuration steps and screenshots, added as the work happens. Screenshots live in `docs/screenshots/`.</sub>

### 05 · Testing
<sub>How it was proven, including what failed first.</sub>

### 06 · Lessons learned
<sub>What would change in production.</sub>

### 07 · Files
| Path | Contents |
|:--|:--|
| `configs/` | Exported policies and configs |
| `scripts/` | PowerShell and automation |
| `docs/` | Diagrams and screenshots |

---

### Progress
Each phase is an [issue](../../issues) with its own checklist.

| Phase | Status |
|:--|:--|
| Plan | Open |
| Document | Open |
| Build | Open |
| Test | Open |
| Debrief | Open |

---

<div align="center">
<sub>Lab-built. No employer data.</sub>
</div>
