# ACME Corporation — Incident Response Plan

## 1. Purpose and status

This plan defines how the simulated ACME Blue Team / SOC should handle security incidents in the lab. It is an educational procedure, not a substitute for real legal, regulatory, contractual, or organizational incident-response obligations. Use synthetic data and incidents created inside the lab.

## 2. Incident types in scope

- Suspected account compromise.
- Malware or suspicious execution on a lab endpoint.
- Unexpected privileged account or group change.
- Unauthorized access to an application or file share.
- Suspicious network traffic between lab zones.
- Exposure of synthetic client, HR, Finance, or engagement data.
- Misconfiguration of a firewall, server, database, or application.
- Security weakness discovered during an authorized Red Team exercise.
- Loss, unauthorized access, or integrity concern involving assessment evidence.

## 3. Roles

| Role | Incident responsibility |
|---|---|
| Blue Team Lead | Coordinates response, prioritization, escalation, and closure |
| Blue Team Analyst | Monitors alerts, triages, investigates, and records evidence |
| IT / Systems Staff | Performs approved endpoint, server, identity, and recovery actions |
| Network Administrator | Applies approved network containment and restores network configuration |
| Database Administrator | Supports database investigation, backup, recovery, and integrity checks |
| Red Team Lead | Provides authorized exercise context and test details when activity relates to a simulation |
| Evidence Custodian | Preserves evidence records, access history, integrity checks, and custody transfers |
| Management | Receives impact summaries and approves business decisions |

## 4. Response workflow

### Step 1 — Prepare
- Maintain asset and contact records.
- Ensure relevant logs are collected.
- Document incident categories and escalation paths.
- Keep backups and recovery procedures available.
- Maintain a known-good lab baseline.

### Step 2 — Identify and report
- Record the alert or report source.
- Record affected asset, account, time, and observed behavior.
- Create an incident record with a unique identifier.
- Preserve relevant log references and evidence.

### Step 3 — Triage
- Determine whether the event is expected, suspicious, or confirmed within the lab.
- Estimate affected systems and data categories.
- Assign severity based on impact and scope.
- Identify whether activity is part of an approved Red Team exercise.
- Determine whether sensitive business data or evidence may be affected.

### Step 4 — Contain
- Use proportionate, approved actions to limit further impact.
- Isolate a lab VM or test endpoint when appropriate.
- Disable or restrict a test account only when justified and authorized.
- Avoid deleting evidence or making uncontrolled changes.
- Record the action, approver, and timestamp.

### Step 5 — Investigate
- Review identity, endpoint, network, application, and database events.
- Build a timeline.
- Record affected assets and accounts.
- Preserve evidence with timestamps and access controls.
- If evidence-store integrity is in question, restrict access and preserve the original item and custody log.

### Step 6 — Eradicate and recover
- Remove the confirmed cause or restore a known-good snapshot.
- Patch or correct the affected configuration.
- Rotate test credentials if required.
- Verify services and access controls before returning a lab segment to use.

### Step 7 — Lessons learned
- Document root cause, impact, detection gaps, response actions, and remediation.
- Update detection logic, policies, or architecture as needed.
- Retest the relevant security control.

### Severity levels (proposed)

| Level | Meaning in the lab | Response |
|---|---|---|
| Critical | Domain or management network compromised, or a research target reaches the corporate network | Contain immediately; Blue Team Lead and Management informed |
| High | Server, privileged account, or restricted data affected | Contain the same session; Blue Team Lead informed |
| Medium | One user account or endpoint affected | Investigate and contain |
| Low | Suspicious event with no confirmed impact | Record and review |

## 5. Evidence and chain of custody

Each evidence item should have:
- A unique evidence identifier.
- A related incident or engagement identifier.
- Collector identity and collection timestamp.
- Source asset and collection method.
- Hash or integrity value where applicable.
- Storage location and classification.
- Every access, transfer, copy, and integrity verification.
- Retention and disposal status.

Keep originals protected where possible and analyze controlled copies. Do not place real client evidence or secrets in the public repository.

## 6. Incident record fields

At minimum, record:
- Incident ID and title.
- Detection/report source.
- Date and time.
- Affected assets, identities, and network zones.
- Incident category and severity.
- Red Team exercise relationship, if any.
- Assigned owner and responders.
- Timeline and key decisions.
- Evidence references.
- Containment, eradication, and recovery actions.
- Root cause and remediation.
- Closure approval and lessons learned.
