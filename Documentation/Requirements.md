# ACME Corporation — Business and Technical Requirements

## 1. Purpose and status

This document describes what the simulated company needs from its people, business processes, applications, facilities, and IT environment. It is a requirements baseline, not proof that a feature has been implemented. All identities, client records, financial records, and test evidence must be synthetic.

## 2. Organizational baseline

ACME has 50 planned employees across six departments.

| Department | Planned headcount | Primary requirement |
|---|---:|---|
| Management | 4 | Governance, client relationships, engagement authorization, approvals, and reporting |
| IT & Infrastructure | 9 | Secure and reliable operation of networks, servers, endpoints, identity services, databases, and support |
| HR | 5 | Confidential employee records and employee lifecycle workflows |
| Finance | 4 | Controlled financial records, budgets, invoices, expenses, and approvals |
| Red Team | 12 | Authorized assessment planning, research, execution records, evidence handling, and reporting |
| Blue Team / SOC | 16 | Monitoring, alert triage, incident investigation, response, and defensive improvement |
| **Total** | **50** | |

## 3. Department requirements

### Management
- Maintain synthetic client organization and contact records.
- Coordinate proposals, engagements, schedules, and deliverables.
- Approve written authorization, Rules of Engagement, target scope, dates, test windows, and resource allocation.
- Review business reports and approved engagement summaries.
- Do not receive unrestricted technical evidence or infrastructure administrator rights by default.

### IT & Infrastructure
- Operate network devices, VLANs or equivalent segments, routing, firewalling, DNS, and DHCP.
- Administer Windows Server, Active Directory, endpoints, file services, and infrastructure accounts.
- Provide helpdesk and endpoint support.
- Operate database services, backup, and recovery.
- Maintain asset inventory, configuration records, and change history.
- Separate technical service administration from access to business-record contents where practical.

### HR
- Maintain employee records and department assignments.
- Manage recruitment, onboarding, offboarding, and leave requests.
- Restrict confidential personnel records to authorized HR roles.
- Coordinate account lifecycle requests with IT; HR approval does not itself create or change technical accounts.

### Finance
- Maintain budgets, invoices, expenses, and accounting records.
- Submit and approve financial workflows according to assigned responsibility.
- Produce approved financial reports.
- Restrict financial information to Finance and explicitly approved Management roles.

### Red Team
- Require written authorization and approved scope before any assessment.
- Record targets, exclusions, test accounts, permitted methods, dates, emergency contacts, and Rules of Engagement.
- Conduct web, API, network, and Active Directory assessments only within approved scope.
- Use the isolated Floor 3 Research Lab for lab targets and controlled simulations.
- Store evidence securely and limit access to assigned engagement personnel.
- Produce reproducible findings and remediation guidance.
- Avoid destructive testing and unnecessary access to real or unrelated data.

### Blue Team / SOC
- Collect and review approved endpoint, identity, network, and application telemetry.
- Triage and investigate security alerts.
- Coordinate containment and recovery with IT.
- Maintain incident records, timelines, evidence references, and remediation tracking.
- Improve detection coverage and document lessons learned.
- Access confidential business data only when required for an approved incident investigation.

## 4. Physical office requirements

The headquarters is planned as a three-floor building.

| Floor | Required areas | Employees |
|---|---|---:|
| Floor 1 — Administration | Management offices, HR office, Finance office, reception, meeting room, common area | 13 |
| Floor 2 — IT & Blue Team | IT office, Blue Team / SOC, restricted server room, restricted network room | 25 |
| Floor 3 — Red Team | Red Team office, isolated Research Lab, briefing room, restricted Evidence Store | 12 |

Physical access requirements:
- Reception is the normal visitor entry point.
- Visitors must be escorted beyond public and meeting areas.
- HR and Finance records areas require restricted access.
- Server and network rooms require authorized IT access.
- The SOC must be protected from unauthorized viewing.
- Research Lab and Evidence Store access must be separately controlled.
- Physical room allocation must not be treated as a substitute for network segmentation.

## 5. Network and infrastructure requirements

- Support all six departments and three floors.
- Provide a documented IP addressing and subnetting plan after study and validation.
- Use managed switching and VLANs or equivalent logical segmentation where justified.
- Provide routing between approved segments only.
- Apply default-deny or restrictive inter-zone policies where practical.
- Provide DNS and DHCP for the lab.
- Provide a firewall/gateway and a DMZ only for services that require simulated public access.
- Separate user, server, management, database, monitoring, guest, research, and evidence functions as justified by the final design.
- Provide wired connectivity to employee workstations and appropriately secured wireless access if included.
- Document the physical network room, any floor distribution points, cabling routes, port assignments, and device ownership.

## 6. Application requirements

The planned applications are:

1. Corporate Website.
2. Employee Portal.
3. IT Helpdesk and Service Requests.
4. Administrator Portal.
5. HR Management.
6. Finance System.
7. Client & Engagement Management.
8. IT Asset Management.
9. Internal Knowledge Base.
10. Security Operations Portal.
11. Database Administration Console.

The Corporate Website is the only application planned for public-facing access. Internal applications must remain private or use a separately designed secure remote-access path. Each application must enforce server-side authorization, protect sensitive records, and log important actions.

## 7. Identity and access requirements

- Use a unique synthetic account for each simulated employee.
- Define department and job-function groups.
- Keep standard user accounts separate from privileged administrative accounts.
- Grant application permissions based on role, record ownership, assignment, approval, and operational need.
- Review access after department or role changes and disable accounts during offboarding.
- Use MFA where supported by the selected lab services.
- Log privileged operations, permission changes, approvals, and access to restricted records.

## 8. Data and evidence requirements

- Use synthetic employee, client, financial, and security data.
- Classify HR, Finance, client, engagement, incident, and assessment evidence as restricted.
- Store evidence bytes in a restricted repository or storage location; store only necessary metadata and references in application databases.
- Record evidence identifier, engagement, collector, timestamp, source, hash, storage location, access history, and retention status.
- Protect backups and test restoration.
- Do not commit secrets or real personal/confidential information to Git.

## 9. Security monitoring requirements

- Collect relevant Windows, identity, network, application, and database events.
- Use Sysmon where appropriate for endpoint telemetry.
- Centralize selected logs for analysis.
- Record alert ownership, severity, investigation status, and remediation.
- Ensure monitoring access does not automatically grant unrestricted access to underlying business records or evidence contents.

## 10. Non-functional requirements

- Security: least privilege, segmentation, secure defaults, and server-side authorization.
- Privacy: synthetic data and data minimization.
- Auditability: traceable access and administrative activity.
- Reliability: documented backups and tested restoration.
- Maintainability: versioned configuration and architecture documentation.
- Testability: repeatable lab exercises and validation steps.
- Isolation: vulnerable targets must not unintentionally reach normal enterprise or public networks.
- Evidence integrity: access control, hashing, retention, and chain-of-custody records.

## 11. Out of scope for the initial build

- A real production company network or real client environment.
- Real employee or customer information.
- Public exposure of internal applications.
- Uncontrolled testing outside approved scope.
- Final VLAN IDs, IP ranges, device models, and firewall rules before the networking study and Packet Tracer validation are complete.
