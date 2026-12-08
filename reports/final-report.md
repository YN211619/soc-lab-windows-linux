# Final Report – Windows & Linux SOC Lab with Wazuh

**Report date:** 8 December 2026  
**Documented test period:** 5–19 November 2026  
**Status:** Four technical scenarios completed  
**Platform:** UTM on Apple Silicon  
**SIEM/XDR:** Wazuh 4.14.9

---

## 1. Executive Summary

This project is a personal SOC laboratory built around Wazuh. It centralizes security events from two endpoints—Windows 11 Pro ARM64 and Ubuntu 24.04 ARM64—and provides a practical environment for monitoring, detection, investigation, and security configuration assessment.

Four scenarios were completed:

1. **Authentication Monitoring** – detection of failed Windows, local Linux, and SSH authentication attempts.
2. **File Integrity Monitoring (FIM)** – detection of file creation, modification, and deletion on Windows and Linux.
3. **Windows Events Monitoring** – monitoring of account management, PowerShell script blocks, and Windows service installation.
4. **Security Configuration Assessment (SCA)** – assessment against CIS-based policies and remediation of selected controls.

All test events were deliberately generated in the lab. They validate the configured collection and detection capabilities; they are not evidence of an actual intrusion.

## 2. Lab Objectives

- Deploy a centralized Wazuh platform.
- Connect and monitor one Windows endpoint and one Linux endpoint.
- Collect and analyse authentication and security logs.
- Configure file integrity monitoring for selected directories.
- Analyse Windows Security, System, and PowerShell Operational events.
- Assess endpoint security configurations with Wazuh SCA.
- Test selected remediations and measure their impact through follow-up scans.
- Document procedures, evidence, limitations, and results in a reproducible format.

## 3. Architecture and Environment

### 3.1 Logical Architecture

```text
                 Apple MacBook Air M4 – 16 GB RAM
                              UTM
                               |
             Private virtual network for the lab
                               |
          +--------------------+--------------------+
          |                    |                    |
  Wazuh Server           Windows Endpoint      Linux Endpoint
  Ubuntu Server 24.04    Windows 11 Pro         Ubuntu 24.04 LTS
  ARM64                  ARM64                  ARM64
  192.168.64.6           192.168.64.5           192.168.64.4
  Manager / Indexer /    Agent ID 001           Agent ID 002
  Dashboard
```

### 3.2 System Inventory

| Component | OS / Version | IP Address | Resources / Role |
|---|---|---|---|
| Host | MacBook Air M4, Apple Silicon | — | 16 GB unified memory; UTM virtualization |
| Wazuh Server | Ubuntu Server 24.04 LTS ARM64 | `192.168.64.6` | 8 GB RAM, 4 vCPU, 60 GB virtual disk; Manager, Indexer, Dashboard, and Filebeat |
| Windows Endpoint | Windows 11 Pro ARM64 | `192.168.64.5` | 4 GB RAM, 2 vCPU; agent `windows11-arm64`, ID `001` |
| Linux Endpoint | Ubuntu 24.04.4 LTS ARM64 | `192.168.64.4` | 2 GB RAM, 2 vCPU; agent `ubuntu-linux-arm64`, ID `002` |

**Wazuh version:** 4.14.9.  
**Infrastructure status during the scenarios:** `wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`, and `filebeat` were verified as active on the server; both agents were verified as connected.

### 3.3 Environment Notes

- Virtual machines are hosted locally in UTM.
- The Wazuh server uses an all-in-one installation.
- The endpoints are lab systems, not production systems.
- The Windows endpoint runs Windows 11 Pro, while the loaded SCA policy is the Windows 11 Enterprise benchmark v3.0.0. This edition mismatch must be considered when interpreting the results.

## 4. Scenario 01 – Authentication Monitoring

### Objective

Verify the collection and detection of failed authentication attempts on Windows and Linux, including SSH attempts.

### Tests and Observed Evidence

| Test Case | Endpoint / Source | Windows Event or Wazuh Rule | Result |
|---|---|---|---|
| Failed Windows sign-in | `windows11-arm64` | Windows Event ID `4625`, rule `60122`, level 5 | Detected |
| Local GDM/PAM authentication failure | `ubuntu-linux-arm64` | Rule `2501`, level 5 | Detected |
| SSH attempt with a non-existent user | Ubuntu, from Wazuh Server (`192.168.64.6`) | Rule `5710`; associated PAM event `5503` | Detected |
| Incorrect password for the valid account `ubuntusoc` | Ubuntu, from Wazuh Server (`192.168.64.6`) | Rules `5503` and `5760`, level 5 | Detected |

### Example DQL Queries

```text
agent.name: "windows11-arm64" AND rule.id: 60122
```

```text
agent.name: "ubuntu-linux-arm64" AND rule.id: 2501
```

```text
agent.name: "ubuntu-linux-arm64"
AND data.srcip: "192.168.64.6"
AND (rule.id: 5503 OR rule.id: 5760)
```

### Analysis

- Windows reported Security Event `4625`, corresponding to a failed sign-in attempt.
- Ubuntu reported a local GDM/PAM authentication failure and SSH authentication failures.
- A single SSH attempt can generate multiple alerts (for example, PAM and sshd events). Events should be correlated by PID, source IP address, username, and timestamp before counting attempts.
- An attempt using a non-existent username (`5710`) is different from an incorrect password for an existing account (`5760`).
- An initial SSH test from Ubuntu to its own IP address (`192.168.64.4`) was a local test using the endpoint's network address, not a connection originating from a separate remote machine.

**Conclusion:** The tested collection and detection rules for failed Windows, PAM, and SSH authentication worked as expected.

## 5. Scenario 02 – File Integrity Monitoring (FIM)

### Objective

Configure real-time monitoring of dedicated test directories and verify detection of file creation, modification, and deletion.

### Configuration

The following entries were added to the existing `<syscheck>` sections in `ossec.conf`:

**Ubuntu:**

```xml
<directories realtime="yes">/home/ubuntusoc/fim-lab</directories>
```

**Windows:**

```xml
<directories realtime="yes">C:\FIM-Lab</directories>
```

### Results

| Action | Endpoint | Wazuh Rule | Level | Result |
|---|---|---:|---:|---|
| File creation | Ubuntu and Windows | `554` – File added to the system | 5 | Detected on both endpoints |
| File modification | Ubuntu and Windows | `550` – Integrity checksum changed | 7 | Detected on both endpoints |
| File deletion | Ubuntu and Windows | `553` – File deleted | 7 | Detected on both endpoints |

The alerts included the monitored paths, event types, and file integrity metadata. During modification tests, Wazuh reported changes to file size, modification time, and MD5, SHA-1, and SHA-256 hashes.

### Example DQL Queries

```text
rule.groups: "syscheck"
AND syscheck.event: "added"
AND (agent.name: "ubuntu-linux-arm64" OR agent.name: "windows11-arm64")
```

```text
rule.groups: "syscheck"
AND syscheck.event: "modified"
AND (agent.name: "ubuntu-linux-arm64" OR agent.name: "windows11-arm64")
```

```text
rule.groups: "syscheck"
AND syscheck.event: "deleted"
AND (agent.name: "ubuntu-linux-arm64" OR agent.name: "windows11-arm64")
```

### Analysis and Limitations

- Testing was limited to the dedicated directories listed above; it did not cover every file on either system.
- A changed file hash proves that monitored content changed; by itself, it does not identify who caused the change or why.
- File creation, modification, and deletion alerts were received in `realtime` mode.

**Conclusion:** All three FIM event types were detected on both endpoints.

## 6. Scenario 03 – Windows Events Monitoring

### Objective

Extend monitoring and analysis to the Windows Security, System, and PowerShell Operational event channels.

### 6.1 Windows Account Management

The agent was already collecting the `Security` channel. A temporary local account, `wazuh-lab-user`, was created, enabled, modified, and then deleted during the test.

| Event ID | Event | Wazuh Rule | Level |
|---:|---|---:|---:|
| `4720` | User account created | `60109` | 8 |
| `4722` | User account enabled | `60109` | 8 |
| `4738` | User account changed (two events observed) | `60110` | 8 |
| `4726` | User account deleted | `60111` | 8 |

The events identified the target account, the actor (`winsoc`), the local domain (`WIN_PC1`), and account attributes. Windows was configured as a WORKGROUP machine and was not domain-joined.

Example DQL:

```text
agent.name: "windows11-arm64"
AND (data.win.system.eventID: 4720 OR data.win.system.eventID: 4722
OR data.win.system.eventID: 4738 OR data.win.system.eventID: 4726)
```

### 6.2 PowerShell Script Block Logging

PowerShell Script Block Logging was enabled with the policy value `EnableScriptBlockLogging = 1`. The following collector was added to `ossec.conf`:

```xml
<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

A controlled test using `New-ItemProperty` in the HKCU registry hive generated PowerShell Event `4104`. Wazuh triggered rule `91843`, level 3, with a description related to the use of `New-ItemProperty`.

Example DQL:

```text
agent.name: "windows11-arm64" AND data.win.system.eventID: 4104
```

Script Block Logging can record script contents. Secrets (passwords, tokens, and keys) must not be included in test scripts or published logs.

### 6.3 Windows Service Installation

A test service named `WazuhLabTest` (display name `Wazuh Lab Test Service`) was created with its startup type disabled. It was not started.

| Event | Wazuh Rule | Level | Result |
|---|---:|---:|---|
| Event ID `7045` – New Windows Service Created | `61138` | 5 | Detected |

The alert included the service name, declared binary path, `LocalSystem` account, and disabled startup type. The service was subsequently deleted; verification confirmed that it was no longer installed.

Example DQL:

```text
agent.name: "windows11-arm64" AND data.win.system.eventID: 7045
```

**Conclusion:** Account management events, PowerShell script blocks, and service installation events were collected and analysed in Wazuh.

## 7. Scenario 04 – Security Configuration Assessment

### Objective

Assess the security configurations of both endpoints using the available SCA policies, apply selected remediations, and compare the results before and after the changes.

### 7.1 Policies Used

| Endpoint | SCA Policy |
|---|---|
| Ubuntu 24.04.4 LTS | CIS Ubuntu 24.04 LTS Benchmark v1.0.0 |
| Windows 11 Pro | CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0 |

**Interpretation limitation:** The Windows benchmark targets the Enterprise edition, whereas the endpoint runs Windows 11 Pro. Individual checks must therefore be reviewed carefully; these results must not be presented as CIS certification of the Pro edition.

### 7.2 SCA Results Before and After Remediation

| Endpoint | Measurement | Passed | Failed | Not applicable | Pass rate among applicable checks |
|---|---|---:|---:|---:|---:|
| Ubuntu | Before remediation | 108 | 137 | 34 | 44.1% |
| Ubuntu | After remediation | 110 | 135 | 34 | 44.9% |
| Windows | Before remediation | 114 | 358 | 10 | 24.2% |
| Windows | After remediation | 120 | 352 | 10 | 25.4% |

The pass rate is calculated as `Passed / (Passed + Failed)`. `Not applicable` checks are excluded from the denominator.

### 7.3 Windows Remediations

Six checks moved from `Failed` to `Passed`:

| Check ID | Evaluated Setting | Applied / Verified Configuration |
|---:|---|---|
| `26000` | Enforce password history | 24 passwords |
| `26002` | Minimum password age | 1 day |
| `26003` | Minimum password length | 14 characters |
| `26004` | Relax minimum password length limits | Enabled |
| `26005` | Account lockout duration | 15 minutes |
| `26006` | Account lockout threshold | 5 attempts |

The local settings were applied on a standalone WORKGROUP machine. The lockout observation window remained at 10 minutes; the maximum password age remained at 42 days.

Reducing the lockout threshold to five attempts increases the risk of accidental or deliberate account lockout. This setting meets the recommendation in the benchmark used, but should be adapted to the operating context of a real organisation.

### 7.4 Ubuntu Remediations

Two checks moved from `Failed` to `Passed`:

| Check ID | Control | Remediation Performed |
|---:|---|---|
| `35510` | Ensure `/tmp` is a separate filesystem | Created a dedicated 2 GiB LVM logical volume, formatted as ext4 and mounted at `/tmp` |
| `35511` | Ensure the `nodev` option is set on `/tmp` | Added the `nodev` option to the permanent mount configuration |

The following entry was added to `/etc/fstab`:

```text
UUID=4f9225d6-6ecc-4af0-af17-9a9bf33e9075 /tmp ext4 defaults,nodev,relatime 0 2
```

After reboot, verification confirmed:

- `/tmp` mounted from `/dev/mapper/ubuntu--vg-tmp--lv`;
- ext4 filesystem with a size of 2 GiB;
- `nodev` mount option present;
- permissions `1777`, owner `root:root`;
- Wazuh agent active.

### 7.5 Remaining Failed Ubuntu Check

Check `35509` – *Ensure unused filesystems kernel modules are not available* – remained `Failed`.

The checks showed that the examined modules were not loaded at the time of diagnosis. Some modules were available for loading (`afs`, `ceph`, `cifs`, `exfat`, `gfs2`, `nfsd`); some module names were not found in the queried form (`ext`, `fscache`, `nfs_common`, `smbfs_common`); and `fat` and `fuse` were built into the kernel (`builtin`). The `findmnt` command used during the diagnosis did not find any of the targeted filesystem types mounted.

No modules were disabled during this project, in order to avoid a potentially disruptive change without a complete review of dependencies and future usage. The check is therefore recorded as a **remaining, unremediated finding**, not as achieved compliance or as a definitively confirmed false positive.

### 7.6 SCA Outcome

- Ubuntu: two checks remediated; `35509` remains failed.
- Windows: six checks remediated.
- The scores represent the results of the policies used, not an absolute measure of security. The two benchmarks are not directly comparable.

**Conclusion:** SCA helped identify configuration gaps, prioritise remediations, and verify their effect through a subsequent scan.

## 8. Consolidated Results

| Scenario | Validated Capabilities | Outcome |
|---|---|---|
| 01 – Authentication Monitoring | Windows, PAM/GDM, and SSH authentication failures | Detection tests successful |
| 02 – File Integrity Monitoring | File addition, modification, and deletion on Windows and Linux | FIM tests successful on both endpoints |
| 03 – Windows Events | Account management, PowerShell 4104, service installation 7045 | Collection and rule tests successful |
| 04 – Security Assessment | SCA and targeted remediations | 8 checks moved from Failed to Passed; 35509 remains unresolved |

## 9. Overall Lab Limitations

- The lab is intended for learning and demonstration; it is not a production SOC architecture.
- Security tests were controlled and performed on systems belonging to the lab.
- FIM monitors only the explicitly configured directories.
- Wazuh archives were not enabled (`logall=no`, `logall_json=no`); the searches described in this report rely primarily on alerts indexed in `wazuh-alerts-*`, not on a complete history of all raw events.
- Endpoint and server timestamps showed a one-hour difference during one test; time zones must be considered during event correlation.
- The CIS Windows Enterprise benchmark was applied to a Windows Pro endpoint; results must be interpreted with this qualification.
- Ubuntu check `35509` remains non-compliant / unremediated.
- Wazuh alerts and their MITRE ATT&CK mappings are not, by themselves, proof of malicious activity.

## 10. Technical Skills Demonstrated

- Deployment and operation of an all-in-one Wazuh platform.
- Integration and monitoring of Windows and Linux agents.
- Reading and analysing Windows EventChannel, Security, System, and PowerShell Operational logs.
- Analysing Linux PAM, GDM, and SSH logs.
- Using Discover and the DQL query language.
- Configuring real-time File Integrity Monitoring.
- Analysing file metadata and cryptographic hashes.
- Analysing Wazuh rules, alert levels, and event groups.
- Using the Security Configuration Assessment module.
- Remediating security settings and validating changes before and after.
- Documenting evidence, limitations, and residual findings.

## 11. Potential Improvements

- Revisit Ubuntu check `35509` after a thorough review of the relevant modules and their dependencies.
- Verify the suitability of the Windows Enterprise SCA policy for Windows Pro, or use an edition-appropriate policy if available.
- Build dedicated dashboards for authentication, FIM, and Windows events.
- Consider an appropriate retention and archiving policy if raw-event preservation is required.
- Add screenshots with sensitive data redacted to each scenario directory.
- Document an alert triage and investigation workflow based on a sequence of events.

## 12. References

- [Official Wazuh documentation](https://documentation.wazuh.com/current/index.html)
- [Wazuh – File Integrity Monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)
- [Wazuh – Security Configuration Assessment](https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/index.html)
- [Wazuh – Windows agent](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)
- [Wazuh – Ruleset repository](https://github.com/wazuh/wazuh-ruleset)

---

**End of report.**
