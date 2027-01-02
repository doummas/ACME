# ACME Corporation — Security Policies

## 1. Purpose and status

This document defines the initial security baseline for the simulated ACME enterprise. It is a policy starting point and must be translated into technical configurations and tested controls as the lab is built.

## 2. Identity and access management

- Give each simulated employee a unique account.
- Apply least privilege and role-based access.
- Use separate privileged accounts for administrative work.
- Require approval for access to sensitive HR, Finance, client, engagement, incident, and evidence records.
- Review access after role changes and disable accounts during offboarding.
- Use MFA where the selected lab systems support it.
- Do not share passwords or administrative credentials.
- Log privilege changes, account lifecycle events, and sensitive record access.

## 3. Physical security

- Use reception as the normal visitor entry point.
- Escort visitors beyond public and meeting areas.
- Restrict access to HR and Finance records areas.
- Restrict server and network rooms to authorized technical personnel.
- Protect SOC screens from visitor view.
- Restrict Floor 3 Research Lab access to assigned personnel and approved support.
- Restrict the Evidence Store separately from the general Red Team office.
- Maintain physical equipment and evidence inventories.

## 4. Network security

- Separate user, server, management, DMZ, database, monitoring, guest, research, and evidence networks as justified by the design.
- Deny unnecessary inter-zone traffic by default where practical.
- Restrict device-management access to authorized administrators.
- Document firewall and ACL exceptions with an owner, reason, and review date.
- Keep guest connectivity separate from corporate resources if guest Wi-Fi is implemented.
- Keep intentionally vulnerable research systems isolated from the normal enterprise network and public internet unless a specific controlled exercise has an approved path.
- Keep Floor 3's office, research targets, and evidence storage logically distinct where required.

## 5. Endpoint and server security

- Maintain supported and updated operating systems.
- Apply documented baseline configurations.
- Restrict local administrator rights.
- Enable host firewalls where appropriate.
- Use endpoint protection and monitoring where available.
- Record server owners, purposes, patch status, and backup status.
- Remove or disable unused services and accounts after confirming they are not required.

## 6. Application security

- Enforce authorization on the server side for every sensitive operation.
- Validate input and handle errors safely.
- Use secure session handling and TLS for deployed lab services.
- Use distinct least-privileged database service accounts.
- Protect administrative functions with strong authentication and authorization.
- Log important security and administrative actions without recording secrets.
- Test access control with accounts from different departments.

## 7. Data protection and evidence handling

- Use synthetic employee, client, financial, and security data.
- Classify HR, Finance, client engagement, incident, and assessment evidence as restricted.
- Grant access only to authorized roles and assigned work.
- Protect backups and test restoration.
- Do not commit passwords, tokens, private keys, or real personal information to Git.
- Keep evidence in a restricted repository; do not use general employee file shares for raw assessment evidence.
- Record evidence identifiers, hashes, collectors, timestamps, access, transfers, retention, and disposal.
- Remove test data and temporary artifacts when no longer needed.

Open decision: set the retention period for each class of evidence, logs, and backups.

## 8. Logging and monitoring

Collect appropriate events for:
- Authentication and account lifecycle changes.
- Privileged operations and group membership changes.
- Network device configuration changes.
- Application authorization failures and sensitive actions.
- Database administration and backup operations.
- Security alerts, investigations, and remediation.
- Evidence-store access and transfers.

Logs should identify actor, action, target, time, result, and correlation reference where available. Avoid logging credentials or unnecessary sensitive record contents.

## 9. Vulnerability management and security testing

- Define and preserve a secure baseline before introducing test weaknesses.
- Use isolated copies for intentionally vulnerable systems.
- Define written scope and Rules of Engagement for each simulation.
- Do not conduct destructive tests or access unrelated systems/data.
- Record findings, evidence, impact, remediation, and retest results.
- Restore lab snapshots or rebuild systems after exercises.

## 10. Backup, recovery, and change management

- Document backup scope, frequency, location, and owner.
- Restrict backup access and encrypt backups where supported.
- Test restoration periodically.
- Record infrastructure changes, approver, reason, implementation, and rollback plan.
- Keep configuration exports and version history for network devices and important systems.
