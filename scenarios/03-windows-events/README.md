# Scenario 03 – Windows Events Monitoring

**Implementation period:** 11–19 November 2026
**Status:** Validated
**Wazuh version:** 4.14.9

## 1. Objective

To set up and verify the collection and detection of several categories of Windows events using Wazuh:

- user account management;
- logging of PowerShell script blocks;
- installation of new Windows services.

The events were deliberately generated in the laboratory. They constitute functional tests and are not evidence of malicious activity.

## 2. Environment

| Component | Name | IP address / value |
|---|---|---|
| Wazuh server | `wazuh-server` | `192.168.64.6` |
| Windows endpoint | `windows11-arm64` | `192.168.64.5` |
| Windows Wazuh agent | ID `001` | Wazuh 4.14.9 |
| Operating system | Windows 11 Pro ARM64 | — |

## 3. Configuring data collection

### 3.1 Channels already being collected

An examination of the agent’s `ossec.conf` file showed that the following channels were already configured using the `eventchannel` format:

- `Application`
- `Security`
- `System`

The `Security` collector also contained a list of Event ID exclusions. The events tested in this scenario (4720, 4722, 4738, 4726) were not included in this exclusion list.

### 3.2 Enabling PowerShell Script Block Logging

PowerShell script block logging was enabled via the following registry value:

```text
HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging
EnableScriptBlockLogging = 1 (DWORD)
```

The following collector was added to the file `C:\Program Files (x86)\ossec-agent\ossec.conf`, within the existing Wazuh configuration:

```xml
<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

The `WazuhSvc` service was restarted and its `Running` status was verified.

## 4. Test 1 – User Account Management

The Windows audit sub-category **User Account Management** (*Benutzerkontenverwaltung*) was configured to audit successful operations. A temporary account named `wazuh-lab-user` was used for testing.

### 4.1 Account creation – Event ID 4720

Event 4720 was collected in the `Security` channel.

| Field | Observed value |
|---|---|
| Event ID | `4720` |
| Wazuh Rule ID | `60109` |
| Wazuh Level | `8` |
| Description | `User account enabled or created` |
| Target account | `wazuh-lab-user` |
| Account initiating the operation | `winsoc` |
| Channel | `Security` |

**DQL:**

```text
agent.name: ‘windows11-arm64’
AND data.win.system.eventID: 4720
AND data.win.eventdata.targetUserName: ‘wazuh-lab-user’
```

### 4.2 Account activation – Event ID 4722

Windows also logged the account activation. The event was reported by Wazuh using rule 60109.

| Field | Observed value |
|---|---|
| Event ID | `4722` |
| Wazuh Rule ID | `60109` |
| Wazuh Level | `8` |
| Description | `User account enabled or created` |
| Target account | `wazuh-lab-user` |
| Account initiating the operation | `winsoc` |

**DQL:**

```text
agent.name: ‘windows11-arm64’
AND data.win.system.eventID: 4722
```

### 4.3 Account modification – Event ID 4738

Two Event ID 4738 events were observed for the `wazuh-lab-user` account. One of the events shows the following change in UAC values:

```text
oldUacValue: 0x15
newUacValue: 0x14
```

In particular, the event describes the account being switched to the enabled state.

| Field | Observed value |
|---|---|
| Event ID | `4738` |
| Wazuh Rule ID | `60110` |
| Wazuh Level | `8` |
| Description | `User account changed` |
| Target account | `wazuh-lab-user` |
| Number of events observed | `2` |

**DQL:**

```text
agent.name: ‘windows11-arm64’
AND data.win.system.eventID: 4738
AND data.win.eventdata.targetUserName: ‘wazuh-lab-user’
```

### 4.4 Account deletion – Event ID 4726

The temporary account was subsequently deleted. Wazuh detected this operation.

| Field | Observed value |
|---|---|
| Event ID | `4726` |
| Wazuh Rule ID | `60111` |
| Wazuh Level | `8` |
| Description | `User account disabled or deleted` |
| Deleted account | `wazuh-lab-user` |
| Account initiating the operation | `winsoc` |
| Channel | `Security` |

**DQL:**

```text
agent.name: ‘windows11-arm64’
AND data.win.system.eventID: 4726
AND data.win.eventdata.targetUserName: ‘wazuh-lab-user’
```

### Summary – Account management

| Event ID | Operation | Rule ID | Level |
|---:|---|---:|---:|
| `4720` | Account creation | `60109` | 8 |
| `4722` | Account activation | `60109` | 8 |
| `4738` | Account modification | `60110` | 8 |
| `4726` | Account deletion | `60111` | 8 |

## 5. Test 2 – PowerShell Script Block Logging

### 5.1 Verifying the generation of event 4104

After enabling Script Block Logging, Windows generated two event 4104s whilst testing a PowerShell function. The German text observed in the log (“ScriptBlock-Text wird erstellt”) indicates that the contents of the script block are being logged.

Channel used:

```text
Microsoft-Windows-PowerShell/Operational
```

### 5.2 Registry modification test

A test key was created in the current user’s registry branch, and a value was then added to it:

```powershell
New-Item -Path ‘HKCU:\Software\WazuhLab’ -Force

New-ItemProperty -Path ‘HKCU:\Software\WazuhLab’ `
  -Name ‘Scenario03Test’ `
  -Value ‘WAZUH_SCENARIO_03_4104’ `
  -PropertyType String -Force
```

### 5.3 Wazuh Result

Wazuh collected event 4104 and triggered rule 91843.

| Field | Observed value |
|---|---|
| Event ID | `4104` |
| Wazuh Rule ID | `91843` |
| Wazuh Level | `3` |
| Channel | `Microsoft-Windows-PowerShell/Operational` |
| Agent | `windows11-arm64` |
| Detected command | `New-ItemProperty` |
| MITRE ATT&CK | `T1059.001`, `T1112` |

Observed description:

```text
PowerShell executed ‘New-ItemProperty -Path’. Possible addition of a new item to the registry
```

The `data.win.eventdata.scriptBlockText` field contained the text of the executed command. This confirms that the contents of the script block were available in the collected event.

**DQL – All event ID 4104 events:**

```text
agent.name: ‘windows11-arm64’
AND data.win.system.eventID: 4104
```

**DQL – Alert for rule 91843:**

```text
agent.name: ‘windows11-arm64’
AND rule.id: 91843
```

## 6. Test 3 – Installing a Windows service

### 6.1 Preliminary check

The command `Get-Service -Name ‘WazuhLabTest’ -ErrorAction SilentlyContinue` returned no services, indicating that the test service name was not already in use.

### 6.2 Creating the test service

The service was created using the following command:

```powershell
sc.exe create WazuhLabTest binPath= ‘C:\Windows\System32\cmd.exe /c exit 0’ start= disabled DisplayName= ‘Wazuh Lab Test Service’
```

The service was configured with start set to disabled and was not started.

### 6.3 Event detected

Wazuh detected event 7045 in the `System` channel.

| Field | Observed value |
|---|---|
| Event ID | `7045` |
| Wazuh Rule ID | `61138` |
| Wazuh Level | `5` |
| Description | `New Windows Service Created` |
| Display name | `Wazuh Lab Test Service` |
| Image path | `C:\Windows\System32\cmd.exe /c exit 0` |
| Service account | `LocalSystem` |
| Type | `User-mode service` |
| Startup | `Deactivated` |
| MITRE ATT&CK | `T1543.003` – Windows Service |

**DQL:**

```text
agent.name: ‘windows11-arm64’
AND data.win.system.eventID: 7045
```

The local PowerShell verification command did not display the event during the initial search, as its filter was searching for the internal name `WazuhLabTest`, whilst the event message contained the display name `Wazuh Lab Test Service`. The event was nevertheless present in the Wazuh Dashboard.

### 6.4 Clean-up

The test service was removed:

```powershell
sc.exe delete WazuhLabTest
```

The check returned the following message:

```text
The service specified is not an installed service.
```

This message confirms that the service was no longer installed.

## 7. Summary of observed Wazuh rules

| Event ID | Description | Rule ID | Level |
|---:|---|---:|---:|
| `4720` | User account enabled or created | `60109` | 8 |
| `4722` | User account enabled or created | `60109` | 8 |
| `4738` | User account changed | `60110` | 8 |
| `4726` | User account disabled or deleted | `60111` | 8 |
| `4104` | Detection of the `New-ItemProperty` command | `91843` | 3 |
| `7045` | New Windows Service Created | `61138` | 5 |

## 8. Technical skills utilised

- Inspecting and modifying the `ossec.conf` configuration.
- Collecting Windows logs using `eventchannel`.
- Enabling PowerShell Script Block Logging.
- Analysing Windows Security and System events.
- Analysing PowerShell Operational events.
- Investigating the creation, activation, modification and deletion of accounts.
- Analysing the contents of PowerShell script blocks.
- Detecting the installation of Windows services.
- Using Discover and the DQL language.
- Analysing the `data.win.system.eventID`, `data.win.eventdata.*`, `rule.id` and `rule.level` fields.
- Mapping alerts to MITRE ATT&CK techniques.

## 9. Limitations and precautions

- All events in this scenario were deliberately generated in the lab; they do not indicate an intrusion.
- Several events may be generated during a single account management operation. These must be correlated before counting the independent actions.
- The Wazuh level does not, on its own, constitute a measure of actual severity or proof of malicious intent.
- Script Block Logging can record the contents of PowerShell scripts. You should avoid handling passwords, tokens or other secrets within them.
- Test 7045 confirms the installation of the service, not its execution: the laboratory service was configured with startup disabled and was not started.
- MITRE ATT&CK mappings are technical classifications of observed behaviours, not incident conclusions.

## 10. Conclusion

Scenario 03 – Windows Events Monitoring has been validated.

The tests demonstrated that the Windows agent transmits events from the `Security`, `System` and `Microsoft-Windows-PowerShell/Operational` channels to the Wazuh server. The selected events were viewed in the Wazuh Dashboard and analysed using Discover and DQL.

**Result:** the collection and detection of the tested Windows events are functioning in the SOC laboratory.
