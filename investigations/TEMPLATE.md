# Investigation: <alert name>

| | |
|---|---|
| **Date** | |
| **Rule** | e.g. 100120 certutil download |
| **Host / user** | |
| **ATT&CK** | |
| **Verdict** | True positive / Benign true positive / False positive |
| **Severity** | |

## 1. Alert summary
What fired, when, and on which host.

## 2. Triage
- Process tree (parent → child), command line, user, integrity level
- Was the activity expected? (change ticket, admin activity, simulation)

## 3. Investigation
- Network: destination IP/domain, reputation (VirusTotal, OpenCTI, MISP)
- Files: path, hash, signer, reputation
- Related events on the host ±15 minutes (Sysmon 3 network, 11 file create, 13 registry)
- Same indicators on other hosts?

## 4. Indicators of compromise

| Type | Value | Reputation |
|---|---|---|
| | | |

## 5. Conclusion and response
Verdict with reasoning. Containment taken or recommended (isolate host, block IOC, reset credentials).

## 6. Detection improvement
Any tuning, new rule or new log source this investigation showed is needed.
