# Scenario 04 – Security Configuration Assessment (SCA)

**Date:** 19 November 2026
**Wazuh:** 4.14.9
**Status:** Completed with one documented technical exception on Ubuntu (`35509`)

## 1. Objective

To assess the security configuration of Windows and Ubuntu endpoints using Wazuh’s Security Configuration Assessment (SCA) module, remediate a targeted set of CIS controls, and then compare the results before and after remediation.

SCA results represent compliance checks against a baseline policy. They do not, on their own, constitute an absolute measure of security levels or evidence of exploitation.

## 2. Environment and policies assessed

| Item | Ubuntu | Windows |
|---|---|---|
| Agent | `ubuntu-linux-arm64` (ID `002`) | `windows11-arm64` (ID `001`) |
| IP address | `192.168.64.4` | `192.168.64.5` |
| System | Ubuntu 24.04 LTS ARM64 | Windows 11 Pro ARM64 |
| SCA Policy | CIS Ubuntu 24.04 LTS Benchmark v1.0.0 | CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0 |
| Last benchmark scan | 19/11/2026 15:48:32 | 19/11/2026 15:02:26 |

**Comparison limitation:** the two endpoints use different benchmarks. Furthermore, the installed Windows benchmark is designed for the Enterprise edition, whilst the laboratory endpoint uses Windows 11 Pro. The percentages are therefore useful for tracking the progress of each endpoint relative to its own baseline, but do not allow for a direct comparison between Windows and Ubuntu.

## 3. Before and after results

The ‘Passed’ percentages are calculated based on the applicable checks (`Passed + Failed`), excluding `Not applicable`.

### Ubuntu 24.04 LTS

| Metric | Before | After | Change |
|---|---:|---:|---:|
| Passed | 108 | 110 | +2 |
| Failed | 137 | 135 | -2 |
| Not applicable | 34 | 34 | 0 |
| Applicable checks | 245 | 245 | 0 |
| Pass rate | 44.1% | 44.9% | +0.8 percentage points |

### Windows 11 Pro

| Metric | Before | After | Change |
|---|---:|---:|---:|
| Passed | 114 | 120 | +6 |
| Failed | 358 | 352 | -6 |
| Not applicable | 10 | 10 | 0 |
| Applicable checks | 472 | 472 | 0 |
| Pass rate | 24.2% | 25.4% | +1.3 percentage points |

**Results:** eight additional checks have changed from ‘Failed’ to ‘Passed’ in the monitored results: six on Windows and two on Ubuntu. The ‘Not applicable’ totals remained unchanged.

## 4. Windows Remedial Actions

The Windows endpoint is a standalone machine (not joined to a domain or `WORKGROUP` workgroup). The settings were adjusted locally.

### Password policy

Command used:

```powershell
net accounts /uniquepw:24 /minpwage:1 /minpwlen:14
```

Results verified using `net accounts`:

| Setting | Value after remediation |
|---|---:|
| Password history | 24 |
| Minimum password age | 1 day |
| Minimum length | 14 characters |

### Account lockout policy

Command used:

```powershell
net accounts /lockoutthreshold:5 /lockoutduration:15 /lockoutwindow:10
```

Results verified with `net accounts`:

| Setting | Value after remediation |
|---|---:|
| Lockout threshold | 5 attempts |
| Lockout duration | 15 minutes |
| Watch window | 10 minutes |

The **Relax minimum password length limits** setting has also been enabled in `secpol.msc` under `Account Policies > Password Policy`.

### Validated Windows checks

| Check ID | Check | Result after remediation |
|---|---|---|
| `26000` | Enforce password history – 24 passwords or more | Passed |
| `26002` | Minimum password age – 1 day or more | Passed |
| `26003` | Minimum password length – 14 characters or more | Passed |
| `26004` | Relax minimum password length limits | Passed |
| `26005` | Account lockout duration – 15 minutes or more | Passed |
| `26006` | Account lockout threshold – 5 or fewer attempts, but not 0 | Passed |

**Operational precaution:** the five-attempt lockout threshold may result in accidental lockouts or be exploited to cause a local denial of service. The duration and time window have been set to 15 and 10 minutes respectively. These settings should be adjusted to suit the machine’s intended use.

## 5. Ubuntu Workarounds

### Checks `35510` and `35511` – Separate mount and the `nodev` option on `/tmp`

Initial finding: `/tmp` was located on the ext4 root filesystem and was not a separate mount point. As available memory and swap space were almost entirely exhausted at the time of diagnosis, `tmpfs` was not considered.

The LVM volume group `ubuntu-vg` had 30.47 GiB free. A dedicated 2 GiB logical volume was therefore created on disk storage.

Key commands:

```bash
sudo lvcreate -L 2G -n tmp-lv ubuntu-vg
sudo mkfs.ext4 -L tmp /dev/ubuntu-vg/tmp-lv
```

Volume UUID:

```text
4f9225d6-6ecc-4af0-af17-9a9bf33e9075
```

Entry added to `/etc/fstab`:

```fstab
UUID=4f9225d6-6ecc-4af0-af17-9a9bf33e9075 /tmp ext4 defaults,nodev,relatime 0 2
```

After rebooting, checks confirmed:

- Source: `/dev/mapper/ubuntu--vg-tmp--lv`;
- Mount point: `/tmp`;
- Type: `ext4`;
- Mount option: `nodev`;
- Permissions: `1777`, owner `root:root`;
- Wazuh agent: `active`.

SCA result:

| Check ID | Check | Result after remediation |
|---|---|---|
| `35510` | Ensure `/tmp` is a separate partition | Passed |
| `35511` | Ensure `nodev` option is set on `/tmp` partition | Passed |

### Check `35509` – Unused file system modules

The diagnostic covered the `afs`, `ceph`, `cifs`, `exfat`, `ext`, `fat`, `fscache`, `fuse`, `gfs2`, `nfs_common`, `nfsd` and `smbfs_common` modules.

Findings:

- None of the modules examined were loaded at the time of the diagnostic.
- `fat` and `fuse` appeared as built-in (`builtin`) modules.
- `ext`, `fscache`, `nfs_common` and `smbfs_common` were not available under these module names in the kernel being used.
- `afs`, `ceph`, `cifs`, `exfat`, `gfs2` and `nfsd` were available for loading via `modprobe`, although they were not loaded.
- No file systems corresponding to the types searched for (`afs`, `ceph`, `cifs`, `exfat`, `gfs2`, `nfs`, `nfs4`) were mounted at the time of the check.

Check `35509` remained **Failed**. No modules were disabled or blacklisted during this scenario: remediation may affect storage or file-sharing usage and requires validation on a module-by-module basis. The fact that a module is not currently loaded does not, in itself, prove that it can be disabled without consequence.

This issue is recorded as a **remaining discrepancy / deferred remediation**, and not as a successful check or a confirmed false positive.

## 6. Summary of remediated checks

| Endpoint | Check ID | Final result |
|---|---|---|
| Windows | `26000` | Passed |
| Windows | `26002` | Passed |
| Windows | `26003` | Passed |
| Windows | `26004` | Passed |
| Windows | `26005` | Passed |
| Windows | `26006` | Passed |
| Ubuntu | `35510` | Passed |
| Ubuntu | `35511` | Passed |
| Ubuntu | `35509` | Failed – remediation deferred |

## 7. Limitations and precautions

- The results describe compliance with selected SCA policies; they do not constitute CIS certification or an absolute measure of risk.
- The Windows Enterprise benchmark is applied to a Windows Pro endpoint; the applicability of certain controls must be assessed on a case-by-case basis.
- Remedial actions for this scenario are limited to the controls identified above; other controls that failed have not been rectified.
- Control `35509` remains open. A decision to blacklist requires an assessment of current and future uses of the modules concerned, followed by retesting.
- The `/tmp` mount now resides on a 2 GiB logical volume. Its capacity must be monitored depending on the applications running on the VM.
- The Windows lockout policy may result in accounts being locked out after five consecutive failed login attempts within the defined time window.

## 8. Conclusion

Scenario 04 – Security Configuration Assessment enabled an initial assessment and targeted remediation on both endpoints.

The final results show eight additional controls in the `Passed` state: six on Windows and two on Ubuntu. The two Ubuntu controls relating to `/tmp` are compliant following the creation of a separate logical volume and the activation of `nodev`.

The Ubuntu control `35509` remains in a ‘Failed’ state and has been left unchanged to avoid the unassessed deactivation of kernel modules.

**Conclusion:** the scenario is complete within the agreed scope of remediation, with one explicitly documented technical exception. The final SCA counters are:

- **Ubuntu:** 110 Passed, 135 Failed, 34 Not applicable.
- **Windows:** 120 Passed, 352 Failed, 10 Not applicable.
