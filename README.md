# Windows Event Log Analysis

A Windows Security Event Log + Splunk analysis lab project.


- Hostname: `WINDOWS-LAB`
- Username: `lab-user`
- Local/loopback address: `LAB-LOCALHOST`
- No password, API key, token, private key, or real public IP is intentionally included.
- `Security.evtx` and `System.evtx` are placeholders only. Keep original EVTX files private.

## Events

- 4625 — Failed logon
- 4624 — Successful logon
- 4688 — Process creation

## Project Structure

```text
Windows-Event-Log-Analysis/
├── README.md
├── logs/
│   ├── Security.evtx
│   └── System.evtx
├── screenshots/
│   ├── failed-login.png
│   ├── successful-login.png
│   ├── account-lockout.png
│   └── process-creation.png
├── analysis/
│   ├── login-analysis.md
│   ├── process-analysis.md
│   └── findings.md
└── splunk-queries.txt
```
