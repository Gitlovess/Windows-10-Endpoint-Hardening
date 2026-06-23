# 🛡️ Windows 10 Endpoint Hardening Lab

Enterprise-grade Windows 10 security hardening using **CIS Benchmark** standards, **Group Policy**, and **Sysmon** forensic logging — simulating real-world SOC endpoint defense on legacy infrastructure.

> **Lab 3** of the SOC Home Lab Series

---

## 🎯 Why This Matters

Millions of Windows 10 machines remain in active use across healthcare, government, and critical infrastructure — even after Microsoft ended support. Because Windows 11 has strict hardware requirements, replacing legacy machines is often too expensive, making Windows 10 a prime attacker target.

**Hardening = reducing the attack surface so that even if network defenses fail, the endpoint holds.**

---

## 🧪 Lab Architecture

```
┌─────────────────────────────────────────┐
│          VirtualBox Environment         │
│                                         │
│  ┌──────────────────────────────────┐   │
│  │  pfSense Firewall (Lab 2)        │   │
│  │  Gateway: 192.168.56.254         │   │
│  └──────────────┬───────────────────┘   │
│                 │                       │
│  ┌──────────────▼───────────────────┐   │
│  │  Windows 10 Endpoint             │   │
│  │                                  │   │
│  │  ✅ CIS Benchmark Hardened       │   │
│  │  ✅ Group Policy Configured      │   │
│  │  ✅ Sysmon Deployed              │   │
│  │  ✅ Advanced Audit Policies      │   │
│  │  ✅ Services Attack Surface Cut  │   │
│  └──────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

---

## 🔧 Tools & Standards

| Tool / Standard | Purpose |
|----------------|---------|
| **CIS Benchmarks** | Industry-standard security configuration guide |
| **Group Policy Editor** (`gpedit.msc`) | Password, lockout, UAC policy enforcement |
| **Local Security Policy** (`secpol.msc`) | Advanced audit and credential logging |
| **Microsoft Sysmon** | Forensic-level process, network, registry logging |
| **SwiftOnSecurity Config** | Community Sysmon configuration (battle-tested) |
| **Event Viewer** (`eventvwr.msc`) | Log analysis and alert verification |
| **Services Console** (`services.msc`) | Attack surface reduction via service hardening |

---

## 📋 Hardening Steps

### 1. CIS Benchmark Reference

- Downloaded **Windows 10 Enterprise Benchmark** from [cisecurity.org](https://www.cisecurity.org/cis-benchmarks)
- Used **Level 1** controls (essential, low usability impact) as baseline
- Level 1 = mandatory for any enterprise deployment

---

### 2. Password Policy (via `gpedit.msc`)

```
Computer Configuration → Windows Settings → Security Settings
→ Account Policies → Password Policy
```

| Policy | Value Set | Rationale |
|--------|-----------|-----------|
| Password History | 24 passwords | Prevents credential recycling |
| Maximum Password Age | 365 days | Forces annual rotation |
| Minimum Password Length | 14 characters | CIS Level 1 requirement |
| Password Complexity | Enabled | Requires upper, lower, number, symbol |

---

### 3. Account Lockout Policy (via `gpedit.msc`)

```
Computer Configuration → Windows Settings → Security Settings
→ Account Policies → Account Lockout Policy
```

| Policy | Value Set | Rationale |
|--------|-----------|-----------|
| Lockout Threshold | 5 attempts | Blocks brute-force automation |
| Lockout Duration | 15 minutes | Auto-unlocks without admin intervention |
| Reset Counter After | 15 minutes | Clears failed attempt count |

**Apply immediately:**
```cmd
gpupdate /force
```

---

### 4. UAC Hardening (via `gpedit.msc`)

```
Computer Configuration → Windows Settings → Security Settings
→ Local Policies → Security Options
```

- **Admin Approval Mode** enabled for built-in Administrator
- **Elevation prompts** set to require credentials on **Secure Desktop**
- Secure Desktop = darkened screen that malware **cannot interact with**

---

### 5. Services Hardening (via `services.msc`)

Unnecessary services increase attack surface. Disabled:

| Service | Reason |
|---------|--------|
| **Print Spooler** | PrintNightmare exploit (CVE-2021-34527) |
| **Xbox Gaming Services** | Non-essential, unnecessary exposure |

---

### 6. Sysmon Deployment

Default Windows logging is too sparse for SOC detection. Sysmon fills the gap.

**Install Sysmon with SwiftOnSecurity config:**

```powershell
# Download Sysmon from Microsoft Sysinternals
# Download SwiftOnSecurity sysmonconfig-export.xml from GitHub

# Deploy Sysmon with the config
sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

**What Sysmon logs:**
- Process creation with full command lines
- Network connections (source/destination IP + port)
- Registry modifications
- File creation events

**Expand log retention:**
- Sysmon log size → **1 GB**
- Windows Security/System logs → **100 MB**
- Retention mode → **Archive when full** (never overwrite)

---

### 7. Advanced Audit Policies (via `secpol.msc`)

```
Security Settings → Advanced Audit Policy Configuration
```

| Category | Setting |
|----------|---------|
| Credential Validation | Success + Failure |
| Account Lockout | Success + Failure |
| Logon/Logoff | Success + Failure |
| Process Creation | Success |

---

## ✅ Validation Tests

### Test 1 — Weak Password Rejection
Attempted to set a 7-character simple password → **Blocked by Windows**
Confirms minimum length and complexity policy is active.

### Test 2 — Account Lockout (Event ID 4740)
Entered wrong password 5 times consecutively → **Account locked for 15 minutes**

Verified in Event Viewer:
```
Windows Logs → Security → Filter: Event ID 4740
```
Confirmed lockout event logged with timestamp and source.

### Test 3 — Sysmon Process Logging
Ran commands from terminal:
```cmd
whoami
ping google.com
```
Verified in Event Viewer:
```
Applications and Services Logs → Microsoft → Windows → Sysmon → Operational
```
Sysmon logged full executable path, command arguments, and network destination.

---

## 📁 Repository Structure

```
windows-hardening-lab/
├── README.md                  # This file
├── docs/
│   └── cis-benchmark-notes.md # Key CIS controls applied
├── policies/
│   └── gpo-settings.md        # All Group Policy values configured
└── screenshots/
    └── .gitkeep               # Evidence screenshots
```

---

## 🎯 Skills Demonstrated

- CIS Benchmark Level 1 implementation on Windows 10
- Group Policy hardening (password, lockout, UAC policies)
- Attack surface reduction via service hardening
- Sysmon deployment with community config (SwiftOnSecurity)
- Advanced audit policy configuration
- Forensic log analysis in Windows Event Viewer
- Security event validation (Event ID 4740 lockout detection)
- Enterprise log retention configuration

---

## 📌 References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [SwiftOnSecurity Sysmon Config](https://github.com/SwiftOnSecurity/sysmon-config)
- [Microsoft Security Event IDs](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)
- [PrintNightmare CVE-2021-34527](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2021-34527)

---

## 🔗 SOC Home Lab Series

| Lab | Project | Status |
|-----|---------|--------|
| Lab 1 | [NSM Stack — TShark + Zeek + Suricata IDS](https://github.com/Gitlovess/nsm-lab) | ✅ Complete |
| Lab 2 | [pfSense Firewall + Suricata IPS](https://github.com/Gitlovess/pfSense-Suricata-IPS-lab) | ✅ Complete |
| Lab 3 | Windows 10 Endpoint Hardening (this repo) | ✅ Complete |
