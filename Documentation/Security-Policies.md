ACME Corporation — Security Policies
1. Purpose and status
This document defines the initial security baseline for the simulated ACME enterprise. It is a policy starting point and must be translated into technical configurations and tested controls as the lab is built.
2. Identity and access management
- Give each employee a unique account.
- Apply least privilege and role-based access.
- Use separate privileged accounts for administrative work.
- Require approval for access to sensitive HR, Finance, client, engagement, and security records.
- Review access after role changes and disable accounts during offboarding.
- Use multi-factor authentication where the selected lab systems support it.
- Do not share passwords or administrative credentials.
3. Network security
- Separate user, server, management, DMZ, database, monitoring, and research networks as justified by the design.
- Deny unnecessary inter-zone traffic by default where practical.
- Restrict device-management access to authorized administrators.
- Document firewall and ACL exceptions with an owner and reason.
- Keep guest connectivity separate from corporate resources if guest Wi-Fi is implemented.
- Keep intentionally vulnerable research systems isolated from the normal enterprise network and public internet unless a specific controlled test requires otherwise.
4. Endpoint and server security
- Maintain supported and updated operating systems.
- Apply documented baseline configurations.
- Restrict local administrator rights.
- Enable host firewalls where appropriate.
- Use endpoint protection and monitoring where available.
- Record server owners, purposes, patch status, and backup status.
- Remove or disable unused services and accounts after confirming they are not required.
5. Application security
- Enforce authorization on the server side for every sensitive operation.
- Validate input and handle errors safely.
- Use secure session handling and TLS for deployed lab services.
- Use distinct least-privileged database service accounts.
- Protect administrative functions with strong authentication and authorization.
- Log important security and administrative actions without recording secrets.
- Test access control with accounts from different departments.
6. Data protection
- Use synthetic employee, client, financial, and security data.
- Classify HR, Finance, client engagement, and incident information as restricted.
- Grant access only to authorized roles and assigned work.
- Protect backups and test restoration.
- Do not commit passwords, tokens, private keys, or real personal information to Git.
- Remove test data and temporary artifacts when no longer needed.
7. Logging and monitoring
Collect appropriate events for:
- Authentication and account lifecycle changes.
- Privileged operations and group membership changes.
- Network device configuration changes.
- Application authorization failures and sensitive actions.
- Database administration and backup operations.
- Security alerts, investigations, and remediation.
Logs should identify the actor, action, target, time, result, and correlation reference where available. Avoid logging credentials or unnecessary sensitive record contents.
8. Vulnerability management and security testing
- Define a secure baseline before introducing test weaknesses.
- Conduct testing only on owned or explicitly authorized systems.
- Write rules of engagement and scope for each simulation.
- Use isolated research copies and synthetic data.
- Avoid destructive tests, unnecessary data extraction, or disruption.
- Record findings with reproduction evidence, impact, remediation, and retest results.
- Prioritize fixes based on risk and exposure.
9. Change management
Changes to network devices, servers, identity policies, databases, and applications should have:
- A documented reason.
- An owner and approval where appropriate.
- A planned implementation and rollback approach.
- A validation test.
- A record of the resulting configuration.
10. Backup and recovery
- Identify important systems and data.
- Define backup frequency and retention for the lab.
- Protect backup credentials and storage.
- Test restoration periodically.
- Document recovery steps and dependencies.
11. Policy review
Review this document as the lab evolves. A policy is not considered implemented until its technical controls have been configured and tested.