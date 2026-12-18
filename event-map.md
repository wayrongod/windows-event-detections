# Windows Event ID notes

| Event ID | Source | Meaning | Why it matters |
|---|---|---|---|
| 4624 | Security | Successful logon | baseline / suspicious logons |
| 4625 | Security | Failed logon | brute force / password spray |
| 4688 | Security | Process creation | command line visibility (if enabled) |
| 4720 | Security | User account created | persistence / unauthorized account |
| 4732 | Security | User added to local security group | privilege escalation |
| 7045 | System | New service installed | persistence |
| 1102 | Security | Audit log cleared | defense evasion |
| 4104 | PowerShell | Script block logging | suspicious PowerShell |
