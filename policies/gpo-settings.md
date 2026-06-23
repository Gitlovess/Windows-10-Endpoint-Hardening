# Group Policy Settings Applied

## Path: gpedit.msc

### Password Policy
`Computer Configuration → Windows Settings → Security Settings → Account Policies → Password Policy`

| Setting | Value |
|---------|-------|
| Enforce password history | 24 passwords remembered |
| Maximum password age | 365 days |
| Minimum password age | 1 day |
| Minimum password length | 14 characters |
| Password must meet complexity requirements | Enabled |
| Store passwords using reversible encryption | Disabled |

### Account Lockout Policy
`Computer Configuration → Windows Settings → Security Settings → Account Policies → Account Lockout Policy`

| Setting | Value |
|---------|-------|
| Account lockout duration | 15 minutes |
| Account lockout threshold | 5 invalid attempts |
| Reset account lockout counter after | 15 minutes |

### UAC Security Options
`Computer Configuration → Windows Settings → Security Settings → Local Policies → Security Options`

| Setting | Value |
|---------|-------|
| Admin Approval Mode for built-in Administrator | Enabled |
| Behavior of elevation prompt for administrators | Prompt for credentials on secure desktop |
| Behavior of elevation prompt for standard users | Prompt for credentials on secure desktop |

---

## Path: secpol.msc

### Advanced Audit Policies
`Security Settings → Advanced Audit Policy Configuration → Audit Policies`

| Category | Subcategory | Setting |
|----------|-------------|---------|
| Account Logon | Credential Validation | Success + Failure |
| Account Management | User Account Management | Success + Failure |
| Logon/Logoff | Logon | Success + Failure |
| Logon/Logoff | Account Lockout | Success + Failure |
| Detailed Tracking | Process Creation | Success |

---

## Apply All Policies
```cmd
gpupdate /force
```
