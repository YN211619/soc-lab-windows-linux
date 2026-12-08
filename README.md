# SOC Lab — Windows & Linux Security Monitoring

A hands-on Security Operations Center (SOC) home lab built with Wazuh on Apple Silicon. The project demonstrates endpoint monitoring, security-event analysis, file-integrity monitoring, and security-configuration assessment across Windows 11 and Ubuntu Linux virtual machines.

> **Project status:** Four technical scenarios implemented and tested. The repository documents the observed results, configuration choices, and known limitations. All security tests were controlled exercises on lab-owned virtual machines.

## 1. Project overview

The lab uses an all-in-one Wazuh server to collect and analyse telemetry from one Windows endpoint and one Linux endpoint. The work is organised into four reproducible scenarios, with queries, rule IDs, observations, and remediation notes recorded in the corresponding scenario folders.

The project is intended as a defensive learning and portfolio project. It is not a production-ready SOC deployment, and the results should not be interpreted as evidence of a real compromise.

## 2. Objectives

- Build and document a small virtual environment for security monitoring.
- Deploy Wazuh and connect Windows and Linux endpoints.
- Collect and analyse authentication, system, PowerShell, and file-integrity events.
- Implement and validate practical detection scenarios.
- Assess endpoint security configurations against available CIS-based SCA policies.
- Investigate alerts using Wazuh Dashboard, Discover, and DQL.
- Record observed results, evidence, limitations, and remediation steps.
- Produce reproducible technical documentation suitable for a cybersecurity portfolio.

## 3. Implemented architecture

The lab runs on an Apple Silicon MacBook Air M4 with 16 GB of unified memory, using UTM for virtualisation.

| Component | Operating system / version | Role | Lab IP |
|---|---|---|---|
| Host | MacBook Air M4, 16 GB | Physical host and virtualisation platform | — |
| Wazuh server | Ubuntu Server 24.04 LTS ARM64; Wazuh 4.14.9 | All-in-one Wazuh server: manager, indexer, dashboard, and Filebeat | `192.168.64.6` |
| Linux endpoint | Ubuntu 24.04.4 LTS ARM64; Wazuh agent 4.14.9 | Linux security-event and file-integrity monitoring | `192.168.64.4` |
| Windows endpoint | Windows 11 Pro ARM64; Wazuh agent 4.14.9 | Windows Security, System, PowerShell, and file-integrity monitoring | `192.168.64.5` |
| Virtualisation | UTM | Runs the lab virtual machines | — |
| Version control | Git and GitHub | Stores configuration notes, scenarios, and reports | — |

The Wazuh server is deployed as an all-in-one installation. The Windows and Linux agents report to the central manager. The IP addresses above are the addresses observed during the lab exercises; detailed network notes are maintained in [`docs/network-design.md`](docs/network-design.md).

## 4. Completed security scenarios

Each scenario includes its objective, procedure, observed results, relevant Wazuh rules or event IDs, DQL queries, and limitations.

### Scenario 01 – Authentication Monitoring

**Scope:** failed authentication on Windows and Linux, including local Linux authentication and SSH.

Observed detections included:

- Windows Security Event ID `4625`, Wazuh rule `60122`.
- Linux GDM/PAM authentication failure, Wazuh rule `2501`.
- SSH attempt using a non-existent username, Wazuh rule `5710`.
- SSH authentication failure for an existing account, Wazuh rules `5503` and `5760`.

The exercises were deliberately generated. Multiple alerts from the same SSH attempt were correlated using the process ID, source address, and timestamps rather than counted as independent attempts.

Details: [`scenarios/01-authentication-monitoring/`](scenarios/01-authentication-monitoring/)

### Scenario 02 – File Integrity Monitoring (FIM)

**Scope:** real-time monitoring of dedicated test directories on both endpoints.

| Endpoint | Monitored directory |
|---|---|
| Ubuntu | `/home/ubuntusoc/fim-lab` |
| Windows | `C:\FIM-Lab` |

Creation, modification, and deletion were detected on both endpoints:

| Operation | Wazuh rule | Observed level |
|---|---:|---:|
| File added | `554` | 5 |
| Integrity checksum changed | `550` | 7 |
| File deleted | `553` | 7 |

The modification alerts included before/after file attributes and cryptographic hashes. These controlled tests confirmed real-time FIM collection on the two configured directories; they did not test every file on either operating system.

Details: [`scenarios/02-file-integrity/`](scenarios/02-file-integrity/)

### Scenario 03 – Windows Events Monitoring

**Scope:** Windows account-management events, PowerShell Script Block Logging, and service installation.

| Windows Event ID | Activity | Wazuh rule |
|---:|---|---:|
| `4720` | User account created | `60109` |
| `4722` | User account enabled | `60109` |
| `4738` | User account changed | `60110` |
| `4726` | User account deleted | `60111` |
| `4104` | PowerShell script block logged | `91843` for the tested `New-ItemProperty` command |
| `7045` | New Windows service installed | `61138` |

The PowerShell Operational event channel was explicitly added to the Wazuh agent configuration, and Script Block Logging was enabled. A test service was created in a disabled state, detected, and then removed. It was not started.

Details: [`scenarios/03-windows-events/`](scenarios/03-windows-events/)

### Scenario 04 – Security Configuration Assessment (SCA)

**Scope:** assess endpoint configuration with the CIS-based policies available in Wazuh, apply selected remediations, and rescan.

Baseline and post-remediation results:

| Endpoint and policy | Baseline Passed / Failed / N/A | After remediation Passed / Failed / N/A | Remediations validated |
|---|---:|---:|---:|
| Ubuntu 24.04 – CIS Ubuntu 24.04 LTS Benchmark v1.0.0 | `108 / 137 / 34` | `110 / 135 / 34` | 2 |
| Windows 11 Pro – CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0 | `114 / 358 / 10` | `120 / 352 / 10` | 6 |

Ubuntu remediations validated:

- Check `35510`: `/tmp` placed on a separate 2 GiB ext4 logical volume.
- Check `35511`: `nodev` enabled on the `/tmp` mount.

Ubuntu check `35509` (unused filesystem kernel modules) remained failed. The investigation found some candidate modules built into the kernel and others not loaded. No potentially disruptive kernel-module disabling was performed; this remains a documented exception requiring careful review.

Windows remediations validated:

- `26000`: password history set to 24.
- `26002`: minimum password age set to 1 day.
- `26003`: minimum password length set to 14 characters.
- `26004`: relaxed minimum password length limits enabled.
- `26005`: account lockout duration set to 15 minutes.
- `26006`: account lockout threshold set to 5 attempts, with a 10-minute observation window.

**Windows benchmark limitation:** the available policy is the CIS Windows 11 Enterprise benchmark, while the endpoint runs Windows 11 Pro. The results are useful for the lab assessment, but Enterprise-specific checks must be interpreted for applicability to Pro; the two policies and operating systems are not directly comparable.

SCA percentages are calculated as `Passed / (Passed + Failed)`, excluding `Not applicable` checks. They are useful for tracking changes within each policy, not for ranking Windows against Ubuntu.

Details: [`scenarios/04-security-assessment/`](scenarios/04-security-assessment/)

## 5. Repository structure

```text
soc-lab-windows-linux/
│
├── README.md
│
├── docs/
│   ├── project-scope.md
│   ├── environment.md
│   ├── architecture.md
│   ├── network-design.md
│   └── limitations.md
│
├── diagrams/
│   └── architecture.mmd
│
├── setup/
│   ├── wazuh/
│   │   ├── installation.md
│   │   └── troubleshooting.md
│   │
│   ├── linux/
│   │   └── agent-installation.md
│   │
│   └── windows/
│       └── agent-installation.md
│
├── scenarios/
│   ├── 01-authentication-monitoring/
│   ├── 02-file-integrity/
│   ├── 03-windows-events/
│   └── 04-security-assessment/
│
└── reports/
    ├── incident-report-template.md
    └── final-report.md
```

## 6. Tools and technologies

- **Wazuh 4.14.9:** endpoint monitoring, alert analysis, FIM, and SCA.
- **Ubuntu Server 24.04 LTS ARM64:** central Wazuh server.
- **Ubuntu 24.04.4 LTS ARM64:** Linux monitored endpoint.
- **Windows 11 Pro ARM64:** Windows monitored endpoint.
- **UTM:** virtual machine platform on Apple Silicon.
- **PowerShell and Linux shell:** configuration, controlled testing, and validation.
- **Wazuh Dashboard / Discover / DQL:** event search and investigation.
- **Git and GitHub:** version control and project documentation.

## 7. Security, scope, and responsible use

- All security tests were performed on lab-owned virtual machines.
- The exercises were controlled validation tests, not real attacks or incident response cases.
- The lab is for educational and defensive purposes; it is not a production-ready SOC deployment.
- No real credentials, private keys, access tokens, or sensitive personal information should be committed to the repository.
- Screenshots and logs must be reviewed and sanitised before publication.
- Expected results are distinguished from events and results actually observed in the lab.

## 8. Known limitations

- The lab runs on a 16 GB Apple Silicon host. VM memory allocations are constrained, so only the VMs needed for a given exercise should be run when host memory pressure becomes an issue.
- The Windows SCA policy targets Windows 11 Enterprise but was evaluated on Windows 11 Pro. Policy applicability must be considered when interpreting failed checks.
- Ubuntu SCA check `35509` remains failed; no potentially disruptive filesystem kernel modules were disabled merely to obtain a passing result.
- FIM real-time monitoring was validated only for the two dedicated test directories, not for the entire filesystems.
- Wazuh archives are not enabled in this installation (`logall=no` and `logall_json=no`); the documented event investigations use indexed Wazuh alerts.
- The Dashboard uses a self-signed certificate in this lab environment.
- Test events do not demonstrate that an actual threat or compromise occurred.

Further implementation notes: [`docs/limitations.md`](docs/limitations.md).

## 9. Documentation and reproducibility

The repository records the configuration, software versions, test procedures, observed rule IDs and event IDs, DQL searches, SCA results, and remediation decisions. Scenario-specific details are maintained in the four scenario folders.

Before reproducing an exercise, review its prerequisites and confirm that the command or configuration change is appropriate for the target operating system and edition. Create VM snapshots before system-level remediation where practical.

## 10. References

- [Wazuh documentation](https://documentation.wazuh.com/current/index.html)
- [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html)
- [Wazuh Security Configuration Assessment](https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/)
- [Wazuh File Integrity Monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [UTM – official download and licensing information](https://getutm.app/)

---

This README reflects the lab implementation and results documented through 19 November 2026. Update it when the environment, policies, or verified results change.
