# Findings

## 1. Failed Logons — Event 4625

The lab sample contains repeated failed authentication events.

The observed source is `LAB-LOCALHOST` with Logon Type `2`.

**Assessment:** The sample demonstrates failed authentication but does not provide enough evidence to call it a remote brute-force attack.

## 2. Successful Logons — Event 4624

Successful authentication events can be correlated with nearby failed attempts using account, timestamp, source address, and logon type.

## 3. Process Creation — Event 4688

Process creation telemetry can be used to investigate suspicious process lineage and execution behavior.

## Overall

This project demonstrates a SOC workflow for Windows authentication and process-event analysis in Splunk. The public copy is anonymized and does not contain the original EVTX databases.
