# Security Incident Report Template

> **Purpose:** Reusable template for documenting a security alert or suspected incident investigated with Wazuh. Complete only fields supported by evidence. Use **Unknown**, **Not observed**, or **Not applicable** where appropriate; do not guess.
>
> **Important:** A Wazuh alert is not, by itself, proof of a security incident. Distinguish confirmed facts, analytical conclusions, and hypotheses. For controlled lab exercises, identify the activity as a **simulation or validation test**, not as a real incident.

---

## 1. Report Information

| Field | Details |
|---|---|
| Report ID | `[Unique identifier]` |
| Incident / Case ID | `[Ticket or case reference]` |
| Report status | `[Draft / In review / Final]` |
| Date opened | `[YYYY-MM-DD HH:MM:SS UTC]` |
| Date closed | `[YYYY-MM-DD HH:MM:SS UTC / Open]` |
| Analyst | `[Name or role]` |
| Reviewer | `[Name or role / Not assigned]` |
| Environment | `[Production / Test / Lab]` |
| Classification | `[Public / Internal / Confidential / Restricted]` |

## 2. Executive Summary

**Summary:**  
`[Briefly describe what was detected, which asset was involved, what was investigated, and the outcome. Keep this factual and concise.]`

**Assessment:** `[Confirmed incident / Suspected incident / Benign activity / Controlled test / Inconclusive]`

**Severity:** `[Critical / High / Medium / Low / Informational]`

**Confidence:** `[High / Medium / Low]`

**Business or operational impact:** `[Confirmed impact, or “No impact identified based on the evidence reviewed.”]`

## 3. Detection Details

| Field | Details |
|---|---|
| Detection source | `[Wazuh / Windows Event Log / Linux journal / Other]` |
| Wazuh manager | `[Manager name]` |
| Wazuh agent name / ID | `[Agent name] / [Agent ID]` |
| Affected host | `[Hostname]` |
| Host IP address | `[IP address]` |
| Detection timestamp | `[Timestamp with time zone]` |
| Wazuh rule ID | `[Rule ID]` |
| Wazuh rule level | `[Level]` |
| Rule description | `[Description]` |
| Event ID | `[Windows Event ID / Linux event reference / N/A]` |
| Data source / channel | `[Security / System / PowerShell Operational / syscheck / journald / etc.]` |
| Initial alert reference | `[Wazuh alert ID or index document ID]` |

**Detection query (DQL or other):**

```text
[Paste the exact query used, if applicable]
```

**Why the alert was reviewed:**  
`[Explain the alert context, detection logic, threshold, or report that triggered the investigation.]`

## 4. Scope and Affected Assets

| Asset | Hostname | IP address | Operating system | Role | Impact / Status |
|---|---|---|---|---|---|
| 1 | `[Hostname]` | `[IP]` | `[OS and version]` | `[Role]` | `[Confirmed impact / Under review / No impact identified]` |
| 2 | `[Hostname]` | `[IP]` | `[OS and version]` | `[Role]` | `[Status]` |

**Scope notes:**  
`[State what was in scope, what was checked, and any systems or data that could not be examined.]`

## 5. Timeline of Events

> Use a consistent time zone, preferably UTC. Preserve original timestamps when they differ and explicitly record their source time zone. Do not infer a sequence from timestamps without accounting for clock differences.

| Timestamp (with time zone) | Source | Event / Action | Analyst notes |
|---|---|---|---|
| `[YYYY-MM-DD HH:MM:SS UTC]` | `[Source]` | `[Observed event]` | `[Fact / interpretation]` |
| `[YYYY-MM-DD HH:MM:SS UTC]` | `[Source]` | `[Observed event]` | `[Fact / interpretation]` |
| `[YYYY-MM-DD HH:MM:SS UTC]` | `[Source]` | `[Response action]` | `[Who performed it and result]` |

## 6. Evidence Collected

Record evidence references rather than embedding secrets or excessive raw log data. Preserve original evidence securely and restrict access as appropriate.

| Evidence ID | Source | Timestamp | Description | Location / Reference | Integrity (hash, if applicable) |
|---|---|---|---|---|---|
| E-01 | `[Wazuh alert / Event Log / file / command output]` | `[Timestamp]` | `[What it demonstrates]` | `[Index, alert ID, file path, ticket, etc.]` | `[SHA-256 or N/A]` |
| E-02 | `[Source]` | `[Timestamp]` | `[Description]` | `[Reference]` | `[Hash or N/A]` |

**Evidence handling notes:**
- Record who collected the evidence, when, and how.
- Preserve original timestamps and relevant time-zone information.
- Do not publish passwords, tokens, private keys, personal data, or other secrets.
- Redact sensitive values in this report and store unredacted evidence only in an approved secure location.

## 7. Technical Analysis

### 7.1 Observed facts

- `[Fact directly supported by evidence]`
- `[Fact directly supported by evidence]`

### 7.2 Analysis and interpretation

`[Explain what the evidence means. Link each conclusion to an evidence ID. Note alternative explanations where relevant.]`

### 7.3 Hypotheses / Unverified points

- `[Hypothesis and how it could be validated]`
- `[Unknown information or evidence not available]`

### 7.4 Wazuh and event details

| Field | Value |
|---|---|
| `agent.name` | `[Value]` |
| `agent.id` | `[Value]` |
| `rule.id` | `[Value]` |
| `rule.level` | `[Value]` |
| `rule.groups` | `[Value]` |
| `data.win.system.eventID` | `[Value / N/A]` |
| `data.srcip` | `[Value / N/A]` |
| `data.dstuser` / `data.srcuser` | `[Value / N/A]` |
| `syscheck.path` | `[Value / N/A]` |
| Other relevant fields | `[Add fields relevant to this case]` |

### 7.5 MITRE ATT&CK mapping (if applicable)

| Technique ID | Technique | Tactic | Evidence / Rationale |
|---|---|---|---|
| `[Txxxx.xxx]` | `[Technique name]` | `[Tactic]` | `[Why the mapping is relevant]` |

> A rule's MITRE ATT&CK mapping is a classification aid, not proof that the technique was used maliciously. Include a mapping only when it is relevant to the observed behavior.

## 8. Indicators of Compromise (IoCs)

| Type | Value | Context | First observed | Confidence |
|---|---|---|---|---|
| `[IP / domain / file hash / path / account / process]` | `[Value]` | `[Context]` | `[Timestamp]` | `[High / Medium / Low]` |

If no indicators were established, write: **No confirmed indicators of compromise were identified.** Do not label ordinary lab addresses, test accounts, or test files as malicious IoCs.

## 9. Impact Assessment

| Area | Assessment | Evidence / Notes |
|---|---|---|
| Confidentiality | `[Impacted / Not impacted / Unknown]` | `[Details]` |
| Integrity | `[Impacted / Not impacted / Unknown]` | `[Details]` |
| Availability | `[Impacted / Not impacted / Unknown]` | `[Details]` |
| Accounts / privileges | `[Impacted / Not impacted / Unknown]` | `[Details]` |
| Systems / services | `[Impacted / Not impacted / Unknown]` | `[Details]` |
| Data exposure or loss | `[Confirmed / Not identified / Unknown]` | `[Details]` |

**Overall impact:** `[Low / Medium / High / Critical / Not determined]`  
**Rationale:** `[Explain the rating and identify what remains unknown.]`

## 10. Response and Remediation

| Action | Owner | Date / time | Status | Result / Evidence |
|---|---|---|---|---|
| `[Containment action, if required]` | `[Role]` | `[Timestamp]` | `[Planned / Completed / Not required]` | `[Result]` |
| `[Eradication action, if required]` | `[Role]` | `[Timestamp]` | `[Status]` | `[Result]` |
| `[Recovery action, if required]` | `[Role]` | `[Timestamp]` | `[Status]` | `[Result]` |
| `[Hardening / preventive action]` | `[Role]` | `[Timestamp]` | `[Status]` | `[Result]` |

**Rollback plan:** `[How changes can be reversed, where relevant.]`

**Validation after remediation:** `[Checks performed and their results. Link to evidence.]`

## 11. Lessons Learned and Follow-up

**What worked well:**
- `[Detection, collection, investigation, or response capability]`

**Gaps or limitations:**
- `[Missing logs, unsupported fields, clock drift, policy mismatch, resource limitation, etc.]`

**Follow-up actions:**

| Action | Priority | Owner | Target date | Status |
|---|---|---|---|---|
| `[Action]` | `[High / Medium / Low]` | `[Role]` | `[Date]` | `[Open / In progress / Closed]` |

## 12. Conclusion

`[State the final assessment, what was confirmed, what was not established, and whether further action is required.]`

**Final disposition:** `[Incident confirmed / Benign / False positive / Controlled test / Inconclusive]`

**Case status:** `[Open / Monitoring / Closed]`

## 13. Review and Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Analyst | `[Name / Role]` | `[Submitted / Completed]` | `[Date]` |
| Reviewer | `[Name / Role]` | `[Approved / Changes requested / Not reviewed]` | `[Date]` |

---

## Appendix A – Useful Wazuh Investigation References

- Wazuh Dashboard: `Security events` / `Explore → Discover` (menu names may vary by version).
- Alerts index pattern: `wazuh-alerts-*`.
- Useful fields include `timestamp`, `agent.name`, `agent.id`, `rule.id`, `rule.level`, `rule.groups`, `data.win.system.eventID`, `data.srcip`, `data.dstuser`, `syscheck.path`, and `syscheck.event`.
- Save the exact DQL query, selected time range, and relevant alert IDs with the case so that another analyst can reproduce the investigation.

## Appendix B – Lab Exercise / Controlled Test Record (use when no real incident occurred)

| Field | Details |
|---|---|
| Exercise name | `[Scenario name]` |
| Objective | `[Detection or monitoring capability being validated]` |
| Test action | `[Controlled action performed]` |
| Expected event / rule | `[Expected Event ID and/or Wazuh rule]` |
| Actual result | `[Observed result, including “no alert” if applicable]` |
| Evidence | `[Alert ID, event record ID, screenshot reference]` |
| Cleanup | `[Test account, file, service, or configuration removed/restored]` |
| Outcome | `[Passed / Failed / Partially passed / Inconclusive]` |

> Use this appendix for portfolio lab scenarios such as controlled authentication failures, FIM file changes, Windows account-management tests, PowerShell logging tests, service-installation tests, and SCA validation. Do not describe these controlled exercises as real security incidents.
