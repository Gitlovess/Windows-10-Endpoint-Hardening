# CIS Benchmark Notes — Windows 10

## Reference Document
- **Benchmark:** CIS Microsoft Windows 10 Enterprise Benchmark
- **Source:** https://www.cisecurity.org/cis-benchmarks
- **Level Applied:** Level 1 (Essential controls, minimal usability impact)

## Level 1 vs Level 2

| Level | Description | Used In Lab |
|-------|-------------|-------------|
| Level 1 | Essential security baseline, low performance/usability impact | ✅ Yes |
| Level 2 | High security, may affect usability — for sensitive environments | ❌ Not applied |

## Key Controls Applied from CIS Benchmark

### Account & Password Controls
- Minimum 14-character passwords (CIS recommendation)
- 24-password history to prevent recycling
- Complexity requirements enforced
- 5-attempt lockout threshold

### UAC Controls
- Admin Approval Mode enabled
- Secure Desktop elevation required
- Prevents privilege escalation by malware

### Services
- Disabled Print Spooler (CIS + PrintNightmare CVE-2021-34527)
- Disabled unnecessary Xbox services

### Audit Logging
- Credential validation logging enabled
- Logon/logoff events tracked
- Process creation auditing enabled

## How to Download CIS Benchmarks
1. Go to https://www.cisecurity.org/cis-benchmarks
2. Create a free CIS account
3. Search "Windows 10 Enterprise"
4. Download the PDF benchmark guide
