# ACME Corporation — Development and Learning Roadmap

## 1. Purpose

This roadmap tracks the order in which ACME will be designed, built, secured, and assessed. It connects project milestones to the learning required to complete them.

The project owner is in high school and can usually dedicate approximately one hour per day. School responsibilities take priority. The roadmap is milestone-based rather than deadline-based; phases may take longer when needed.

## 2. Current status

- [x] Create the public GitHub repository.
- [x] Establish the initial repository folders.
- [x] Define ACME as a fictional cybersecurity services company.
- [x] Define six departments and the 50-person headcount.
- [x] Define the three-floor allocation: 13 / 25 / 12.
- [x] Draft company, access-control, and internal-application requirements.
- [x] Complete the introductory Getting Started with Cisco Packet Tracer certificate on 31 December 2026.
- [x] Begin studying Cisco Packet Tracer and networking fundamentals.
- [ ] Rebuild the corporate website (the first static prototype was removed on 2027-01-02).
- [ ] Complete the current Packet Tracer learning and practical exercises.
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

Exit criteria:
- Explain IP addressing, subnetting, VLANs, trunks, routing, and ACLs.
- Build and troubleshoot a small multi-VLAN network independently.
- Produce the first reviewed ACME network topology.

### Phase 2 — Enterprise network design and virtualization
- Finalize logical network zones and the address plan.
- Select a suitable hypervisor based on available PC resources.
- Build virtual switches and isolated network segments.
- Deploy the firewall/router and initial virtual machines.
- Test connectivity, segmentation, DNS, and DHCP.

Exit criteria: a documented, working virtual network with verified segmentation.

### Phase 3 — Windows Server and Active Directory
- Learn Windows Server administration and PowerShell.
- Deploy a domain controller in the lab.
- Configure Active Directory Domain Services and DNS.
- Create OUs, users, and security groups.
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

Exit criteria: applications work together with tested authentication and authorization boundaries.

### Phase 6 — Security monitoring and defensive operations
- Enable relevant Windows and application logs.
- Configure Sysmon where appropriate.
- Centralize logs in a suitable analysis platform.
- Create alert and incident workflows.
- Practice investigation and remediation.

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
- Remediate and retest.

Exit criteria: complete reports, verified remediation, and documented lessons learned.

## 4. Weekly study approach

A flexible one-hour session may use:
- 40 minutes for lessons and theory.
- 15 minutes for Packet Tracer practice.
- 5 minutes for notes and project updates.

This is a suggested pattern, not a daily requirement. Reduce or pause project work during exams or when school needs more attention.

## 5. Completion rule

A task is complete only when it has been implemented, tested, and documented. A planned document or diagram is not evidence that the corresponding infrastructure or application exists.
