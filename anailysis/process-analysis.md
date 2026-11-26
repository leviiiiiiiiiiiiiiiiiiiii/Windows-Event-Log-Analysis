# Login Analysis

## Event ID 4625 — Failed Logon

Event ID 4625 indicates a failed Windows logon.

### Lab observations

- Event ID: `4625`
- Host: `WINDOWS-LAB`
- Source address: `LAB-LOCALHOST`
- Logon Type: `2`

### Interpretation

Logon Type 2 represents an interactive logon. Because the supplied lab sample uses the local/loopback address, the evidence does **not** prove a remote brute-force attack.

Useful fields for investigation:

- Account name
- Failure reason
- Logon type
- Source network address
- Timestamp

## Event ID 4624 — Successful Logon

Event ID 4624 indicates a successful logon.

Correlate 4624 and 4625 events by account, timestamp, logon type, and source address to determine whether suspicious failed attempts were followed by successful authentication.
