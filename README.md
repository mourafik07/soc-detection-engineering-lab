# SOC Detection Engineering & MITRE ATT&CK Mapping Lab

Home lab for practising detection engineering: a few VMs, Sysmon and PowerShell logging on a Windows box, Wazuh as the SIEM, and custom rules mapped to ATT&CK.

The loop I follow: run the technique, check the logs are actually there, write the rule, test it, tune out the noise, update the coverage sheet.

## Lab environment

| VM | Role | Key configuration |
|---|---|---|
| Ubuntu Server 22.04 | Wazuh manager, indexer and dashboard | Custom rules in `detections/wazuh/` |
| Windows 11 | Victim endpoint | Wazuh agent, Sysmon (SwiftOnSecurity-based config), PowerShell Script Block and Module logging, advanced audit policy |
| Kali Linux | Attacker | Hosts payload files over HTTP for download tests, runs scans |

```
 Kali (attacker) ──HTTP──> Windows 11 (Sysmon + PS logging + Wazuh agent) ──> Wazuh manager ──> Alerts
```

Setup steps are in [`docs/lab-setup.md`](docs/lab-setup.md).

## Detection coverage

| Rule | Detection | ATT&CK | Log source |
|---|---|---|---|
| 100100 | PowerShell encoded command | T1059.001, T1027 | Sysmon 1 |
| 100101 | PowerShell download cradle (Invoke-WebRequest, DownloadString, WebClient) | T1105, T1059.001 | Sysmon 1 |
| 100102 | Hidden window with execution policy bypass | T1059.001, T1564.003 | Sysmon 1 |
| 100103 | Download-and-execute in script block | T1059.001, T1105 | PowerShell 4104 |
| 100110 | AMSI bypass strings in script block | T1562.001 | PowerShell 4104 |
| 100120 | certutil download (`-urlcache`) | T1105 | Sysmon 1 |
| 100121 | certutil decode | T1140 | Sysmon 1 |
| 100130 | mshta remote/inline script | T1218.005 | Sysmon 1 |
| 100131 | regsvr32 remote scriptlet | T1218.010 | Sysmon 1 |
| 100132 | rundll32 script or DLL from user-writable path | T1218.011 | Sysmon 1 |
| 100133 | bitsadmin transfer | T1197, T1105 | Sysmon 1 |
| 100140 | Office application spawning a shell or LOLBin | T1204.002, T1566.001 | Sysmon 1 |
| 100190 | 3+ techniques on one host in 10 minutes (correlation) | – | Wazuh alerts |

The full mapping with tactics, test commands and status is in [`docs/mitre-coverage.csv`](docs/mitre-coverage.csv). Sigma versions of the core rules are in `detections/sigma/` for portability to Splunk, Sentinel or Elastic.

## Dashboard

A browser dashboard for Wazuh alerts from this lab: alerts per rule, ATT&CK coverage (which techniques fired and which rules haven't been tested yet), hosts, and likely false positives from software-management tools. Open your own `alerts.json` or try it with synthetic demo data.

- Live demo: https://mourafik07.github.io/soc-dashboard/?demo
- Source: [mourafik07.github.io/soc-dashboard](https://github.com/mourafik07/mourafik07.github.io/tree/main/soc-dashboard)

## Detection engineering workflow

1. **Simulate**: run the technique from `simulations/test-commands.md` on the Windows VM.
2. **Verify telemetry**: confirm the Sysmon or 4104 event exists in Wazuh before writing any rule.
3. **Write the rule**: in Wazuh XML and Sigma, with ATT&CK IDs.
4. **Test**: `wazuh-logtest` with the raw event, then re-run the simulation end to end.
5. **Tune**: run normal admin activity for a day and record false positives in `docs/tuning-log.md`.
6. **Document**: update coverage and write up the investigation in `investigations/`.

## Repository layout

```
detections/wazuh/   Wazuh rules (100100-100199)
detections/sigma/   Sigma rules
docs/               Lab setup, ATT&CK coverage matrix, tuning log
simulations/        Safe test commands per technique
investigations/     Alert investigation write-ups
results/            Screenshots and exported alerts
```

## License

MIT
