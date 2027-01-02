# ACME Corporation — Development and Learning Roadmap

## 1. Purpose

This roadmap tracks the order in which ACME will be designed, built, secured, and assessed. It connects project milestones to the learning required to complete them.

The project owner is currently in high school and can usually dedicate approximately one hour per day. School responsibilities take priority. This roadmap is milestone-based rather than deadline-based; phases may take longer when needed.

## 2. Current status

- [x] Create the public GitHub repository.
- [x] Establish the initial repository folders.
- [x] Define ACME as a cybersecurity services company.
- [x] Define six departments and a planned 50-person headcount.
- [x] Define the three-floor headquarters allocation: 13 / 25 / 12 employees.
- [x] Draft the company, access-control, and internal-application requirements.
- [x] Complete the introductory Getting Started with Cisco Packet Tracer certificate on 31 December 2026.
- [x] Review the Floor 1 and Floor 2 office plans.
- [ ] Create and review the Floor 3 Red Team office plan.
- [ ] Complete current Cisco Packet Tracer learning and practice.
- [ ] Begin the planned Cisco networking course.
- [ ] Design and validate the ACME network topology.

## 3. Learning and implementation phases

### Phase 1 — Networking foundations (current)

Study:
- OSI and TCP/IP models.
- Ethernet and switching fundamentals.
- IPv4 addressing and subnetting.
- VLANs and trunking.
- Routing and inter-VLAN routing.
- DHCP and DNS.
- ACLs, NAT, firewall concepts, and DMZ design.

Practice:
- Use Cisco Packet Tracer to reproduce each concept.
- Save small, working lab topologies.
- Record commands, test results, and mistakes.
- Use the three-floor office plans as physical references, not as substitutes for logical diagrams.

Exit criteria:
- Explain IP addressing, subnetting, VLANs, trunks, routing, and ACLs.
- Build and troubleshoot a small multi-VLAN network independently.
- Produce a reviewed ACME network topology and address plan.

### Phase 2 — Enterprise network design and virtualization

- Finalize logical network zones and address plan.
- Map the three physical floors to the logical network design without assuming one VLAN per room.
- Select a suitable hypervisor based on available PC resources.
- Build virtual switches and isolated network segments.
- Deploy the firewall/router and initial virtual machines.
- Test connectivity, segmentation, DNS, and DHCP.
- Implement the isolated Red Team research network and restricted evidence path.

Exit criteria: a documented, working virtual network with verified segmentation and a tested isolated research environment.

### Phase 3 — Windows Server and Active Directory

- Learn Windows Server administration and PowerShell.
- Deploy a domain controller in the lab.
- Configure Active Directory Domain Services and DNS.
- Create Organizational Units, users, and security groups.
- Join Windows clients to the domain.
- Apply Group Policy and file permissions.
- Document privileged accounts and administrative paths.

Exit criteria: a working lab domain with documented user, group, and policy design.

### Phase 4 — Web development and databases

- Learn HTML, CSS, and JavaScript fundamentals.
- Learn Python and Django.
- Learn HTTP, routing, requests, and responses.
- Design relational data models and learn SQL.
- Deploy a database for the applications.
- Build the corporate website and first internal applications.

Exit criteria: working applications with documented models, routes, authentication, and basic tests.

### Phase 5 — Enterprise application integration

- Implement application-level roles and permissions.
- Integrate applications with the enterprise identity design when ready.
- Configure internal DNS names and TLS for lab services.
- Restrict application and database network access.
- Add audit logs for important operations.
- Implement restricted evidence metadata and digital evidence storage workflows.

Exit criteria: applications work together with tested authentication and authorization boundaries.

### Phase 6 — Security monitoring and defensive operations

- Enable relevant Windows and application logs.
- Configure Sysmon where appropriate.
- Centralize logs in a suitable analysis platform.
- Create alert and incident workflows.
- Practice investigation and remediation.
- Include approved telemetry from the Red Team lab without giving Blue Team unrestricted evidence access by default.

Exit criteria: demonstrate that selected test activities generate useful telemetry and can be investigated.

### Phase 7 — Secure baseline and research environment

- Back up the normal enterprise environment.
- Document the secure baseline.
- Create isolated copies for security testing.
- Introduce controlled weaknesses into research copies.
- Use synthetic users, clients, and business records.
- Verify that vulnerable systems cannot unintentionally reach normal enterprise or public networks.

Exit criteria: separate secure and intentionally vulnerable environments with documented scope and isolation.

### Phase 8 — Security assessment and remediation

Web and API assessment:
- Authentication and session management.
- Authorization and object-level access control.
- API security.
- Business logic.
- Input validation and common web vulnerability classes.

Infrastructure assessment:
- Windows and Active Directory configuration.
- Network segmentation and access policies.
- Server and service configuration.
- Privilege and permission review.

Red/Blue/Purple exercises:
- Write Rules of Engagement for each exercise.
- Run controlled simulations only against approved lab targets.
- Collect and review telemetry.
- Document findings and detection opportunities.
- Protect and track evidence.
- Remediate and retest.

Exit criteria: reproducible assessment reports, remediation records, and retest evidence.

## 4. Application development order

1. Corporate Website.
2. Employee Portal.
3. IT Helpdesk and Service Requests.
4. Administrator Portal.
5. HR Management.
6. IT Asset Management.
7. Internal Knowledge Base.
8. Finance System.
9. Client & Engagement Management.
10. Security Operations Portal.
11. Database Administration Console.
12. Identity integration and centralized audit logging.

The applications are planned; do not mark them complete until implemented and tested.

## 5. Sustainable study routine

A flexible one-hour session can be divided as follows:
- 35–40 minutes: course lesson or focused theory.
- 15–20 minutes: hands-on Packet Tracer or lab practice.
- 5 minutes: notes and project documentation.

Adjust the schedule during school exams and busy periods. Consistency is more important than rushing.

## 6. Progress tracking rules

- Mark a task complete only after performing and verifying it.
- Keep configuration files, diagrams, and lab files with related documentation.
- Record what did not work and how it was fixed.
- Distinguish planned, in-progress, tested, and completed features.
- Use Git commits that describe the change.
- Review earlier designs when new knowledge changes an assumption.

## 7. Career and portfolio outcomes

The finished project should provide evidence of:
- Enterprise network planning and implementation.
- Windows Server and Active Directory administration.
- Web application and database development.
- Authentication and authorization design.
- Logging and defensive monitoring.
- Authorized security assessment methodology.
- Evidence handling and professional reporting.
- Clear technical documentation and remediation reporting.

ACME is a learning and portfolio project. It does not replace professional experience, formal authorization, or independent validation of claimed skills.
