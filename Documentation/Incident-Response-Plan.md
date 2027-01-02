ACME Corporation — Incident Response Plan
1. Purpose and status
This plan defines how the simulated ACME Blue Team / SOC should handle security incidents in the lab. It is an educational procedure, not a substitute for a real organization's legal, regulatory, or contractual incident-response obligations.

Use synthetic data and incidents created inside the lab.
2. Incident types in scope
Examples include:
- Suspected account compromise.
- Malware or suspicious execution on a lab endpoint.
- Unexpected privileged account or group change.
- Unauthorized access to an application or file share.
- Suspicious network traffic between lab zones.
- Exposure of synthetic client, HR, or Finance data.
- Misconfiguration of a firewall, server, database, or application.
- Security weakness discovered during an authorized Red Team exercise.
3. Roles
Role	Incident responsibility
Blue Team Lead	Coordinates response, prioritization, escalation, and closure
Blue Team Analyst	Monitors alerts, triages, investigates, and records evidence
IT / Systems Staff	Performs approved endpoint, server, identity, and network containment or recovery actions
Network Administrator	Applies approved network containment and restores network configuration
Database Administrator	Supports database investigation, backup, recovery, and integrity checks
Red Team Lead	Provides authorized exercise context and test details when an incident relates to a simulation
Management	Receives appropriate impact summaries and approves business decisions
4. Response workflow
Step 1 — Prepare
- Maintain asset and contact records.
- Ensure relevant logs are collected.
- Document incident categories and escalation paths.
- Keep backups and recovery procedures available.
Step 2 — Identify and report
- Record the alert or report source.
- Record the affected asset, account, time, and observed behavior.
- Create an incident record with a unique identifier.
- Preserve relevant log references and evidence.
Step 3 — Triage
- Determine whether the event is expected, suspicious, or confirmed within the lab.
- Estimate affected systems and data categories.
- Assign severity based on impact and scope.
- Identify whether the activity is part of an approved Red Team exercise.
Step 4 — Contain
- Use proportionate, approved actions to limit further impact.
- Isolate a lab VM or test endpoint when appropriate.
- Disable or restrict a test account only when justified and authorized.
- Avoid deleting evidence or making uncontrolled changes.
Step 5 — Investigate
- Review relevant identity, endpoint, network, application, and database events.
- Build a timeline.
- Record affected assets and accounts.
- Preserve evidence with timestamps and access controls.
- Document uncertainty and distinguish confirmed facts from hypotheses.
Step 6 — Eradicate and recover
- Remove the cause or correct the configuration.
- Restore systems from known-good backups when needed.
- Reset affected lab credentials where appropriate.
- Validate service functionality and security controls before returning a system to normal lab use.
Step 7 — Lessons learned
- Record root cause, impact, response actions, and gaps.
- Create remediation tasks with owners.
- Update detections, policies, and documentation.
- Retest the original weakness.
5. Evidence handling
- Use synthetic data and lab-owned systems.
- Record who collected evidence, when, and from which asset.
- Store evidence in a restricted project location.
- Do not publish credentials, tokens, private keys, or unnecessary personal information.
- Preserve original logs where practical and document any transformations.
6. Red Team exercise coordination
Before a planned simulation, the Red Team must provide written authorization, scope, exclusions, test window, test accounts, expected activity, emergency contact, and cleanup plan. Blue Team monitoring should know whether the exercise is announced or unannounced according to the lab exercise plan. Stop the activity if it exceeds scope or risks affecting systems outside the isolated lab.
7. Incident record template
Incident ID:
Reported by:
Date and time:
Affected asset(s):
Affected account(s):
Incident category:
Initial severity:
Description:
Evidence references:
Triage result:
Containment actions:
Investigation timeline:
Root cause:
Recovery actions:
Lessons learned:
Remediation owner:
Retest result:
Closure approval:
8. Validation exercise
After the monitoring environment exists, run a harmless, pre-approved simulation in an isolated lab. Confirm that the event is logged, detected, triaged, documented, and closed. Do not use real malware or disruptive actions for the initial exercise.