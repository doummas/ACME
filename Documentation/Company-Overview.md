<<<<<<< HEAD
# ACME Corporation — Company Overview

## 1. Purpose of this document

This document defines the fictional organization that the ACME lab will simulate. It is the source of truth for the company's business purpose, departments, planned headcount, services, and high-level IT requirements.

## 2. Company profile

ACME Corporation is a fictional **cybersecurity services company**. It provides authorized security services to clients and operates its own internal enterprise IT environment.

The lab will simulate the systems needed to run a 50-person cybersecurity company. It will be built progressively so the project owner can learn networking, systems administration, web development, identity management, security operations, and security assessment through practical implementation.

| Property | Definition |
|---|---|
| Company name | ACME Corporation |
| Industry | Cybersecurity services |
| Planned employees | 50 |
| Departments | Management, IT, HR, Finance, Red Team, Blue Team |
| Services | Penetration testing, vulnerability assessment, red-team engagements, blue-team operations, monitoring, incident response, security consulting |
| Environment | Local virtualized educational enterprise lab |
| Business data | Synthetic data only |

ACME is a simulated company; it does not represent an operating service provider or real client engagements.

## 3. Organizational structure and headcount

| Department | Employees | Core responsibility |
|---|---:|---|
| Management | 4 | Direction, business operations, approvals, and client-engagement oversight |
| IT | 9 | Network, systems, databases, infrastructure, and technical support |
| HR | 5 | Employee records and employee lifecycle administration |
| Finance | 4 | Budgets, invoices, expenses, and accounting |
| Red Team | 12 | Authorized penetration testing, vulnerability research, and adversary simulation |
| Blue Team | 16 | Security monitoring, detection, investigation, incident response, and defensive improvement |
| **Total** | **50** | |

### 3.1 Additional roles included in the 50-person plan

The initial department estimates accounted for 42 employees. These eight roles are included in the final allocations above; they are not additional to the 50-person total.

| Role | Department | Main responsibility |
|---|---|---|
| Director | Management | Leads the company and approves designated business decisions |
| Network Administrator | IT | Manages network infrastructure and network services |
| Database Administrator | IT | Operates database platforms, backups, recovery, and database permissions |
| HR Manager | HR | Oversees HR operations and employee-record workflows |
| Finance Manager | Finance | Oversees financial operations and approvals |
| Red Team Lead | Red Team | Plans and supervises approved security assessments |
| Senior Security Consultant | Red Team | Leads complex assessments and reviews technical findings |
| Blue Team Lead | Blue Team | Oversees monitoring, detection, and incident response |

### 3.2 Department responsibilities

**Management**
- Set company priorities and approve business decisions.
- Review company-level performance and operational reports.
- Oversee client relationships and security engagements.
- Approve engagement authorization, scope, and resource allocation.

**IT**
- Operate networks, servers, endpoints, and internal services.
- Administer DNS, DHCP, routing, switching, and firewall configurations.
- Maintain Windows Server and Active Directory.
- Provide technical support through the helpdesk.
- Maintain database platforms and backup/recovery processes.

**HR**
- Maintain employee records and department information.
- Handle recruitment, onboarding, offboarding, and leave workflows.
- Restrict sensitive personnel information to authorized HR roles.

**Finance**
- Maintain budgets, expense records, invoices, and financial reports.
- Process approved financial workflows.
- Protect financial information from unrelated technical and operational roles.

**Red Team**
- Conduct penetration tests and vulnerability assessments only under written authorization.
- Perform controlled adversary simulations within approved scope and time windows.
- Record evidence, validate impact, and prepare technical findings.
- Keep client data and assessment evidence restricted to assigned engagement personnel.

**Blue Team**
- Monitor endpoint, identity, network, and application security events.
- Triage alerts and investigate suspected incidents.
- Coordinate incident response and remediation.
- Improve logging, detection coverage, and defensive controls.

## 4. Cybersecurity services represented in the simulation

ACME's simulated business activities include:

- Web application and API security assessments.
- Internal network and Active Directory assessments.
- Vulnerability assessment and remediation validation.
- Authorized red-team and adversary-emulation exercises.
- Security monitoring and incident response.
- Detection engineering and security consulting.

A dedicated Sales department is not part of the current organization. Client administration, engagement planning, contract-related records, schedules, and deliverables are handled through Management and the Client & Engagement Management application. Finance handles billing and financial records.

## 5. Required enterprise systems

### Network and infrastructure
- Routers, managed switches, VLANs, routing, ACLs, and firewalling.
- DNS and DHCP services.
- Internal network segments and a DMZ for approved public-facing services.
- Virtualization hosts and virtual machines.

### Windows and identity
- Windows Server.
- Active Directory Domain Services.
- Domain users, security groups, Organizational Units, and Group Policy.
- Employee workstations and file services.
- Separate privileged accounts for administrative work where practical.

### Applications and data
- Corporate website and internal employee applications.
- Application APIs and database services.
- Client and engagement records.
- IT asset inventory and internal knowledge base.
- Helpdesk and service-request workflows.

### Security operations
- Windows event logging and endpoint telemetry.
- Centralized log collection and analysis.
- Security alert and incident tracking.
- Vulnerability and remediation records.

## 6. Design principles

1. **Least privilege:** users receive only the access necessary for their role.
2. **Separation of duties:** approval, administration, security testing, and business-data ownership should not be unnecessarily combined.
3. **Segmentation:** user, server, management, security-monitoring, DMZ, and research environments should have defined boundaries.
4. **Accountability:** privileged and security-sensitive actions should be logged.
5. **Privacy:** use synthetic records and limit access to HR, Finance, client, and security data.
6. **Resilience:** document backup, restoration, and recovery procedures.
7. **Safe research:** intentionally vulnerable copies remain isolated and are assessed only within written scope.

## 7. Project objectives

- Design and build the enterprise network.
- Learn and deploy virtualization, Windows Server, and Active Directory.
- Develop internal business applications and APIs.
- Integrate identity, authentication, and application authorization.
- Implement database operations and data protection.
- Build security monitoring and incident workflows.
- Perform controlled web, infrastructure, and enterprise security assessments.
- Document findings, remediate weaknesses, and retest.

## 8. Assumptions and items to finalize

The following are planning assumptions, not completed implementation decisions:

- The company has one primary office in the simulated environment.
- The initial deployment is local and virtualized.
- Employee and client information is synthetic.
- Network VLAN IDs, subnets, firewall rules, server sizing, and final product choices will be set in the Network Architecture and implementation documents after the relevant learning and lab work.
- The final identity-integration approach will be selected after the Active Directory environment is operational.
=======
# 🏢 ACME Corporation — Enterprise Lab Blueprint

> **Simulated Organization Profile**
> * **Company Name:** ACME Corporation
> * **Industry:** Cybersecurity Services
> * **Total Headcount:** 50 Simulated Employees
> * **Core Departments:** Management, IT, HR, Finance, Sales, Red Team, Blue Team

---

## 🎯 Project Objectives
* **Build from Scratch:** Stand up a realistic, end-to-end enterprise environment.
* **Understand Architecture:** Map how infrastructure, applications, identity, authorization, and networks interact.
* **Validate & Harden:** Implement security controls, run authorized assessments, remediate vulnerabilities, and improve defenses.

---

## 👥 Organizational Structure & Roles

| Department | Headcount | Primary Responsibilities |
| :--- | :---: | :--- |
| **Management** | 3 | Company administration, policy sign-off, risk acceptance, budget & scope approvals |
| **IT** | 7 | Windows Server/AD administration, DNS/DHCP, patching, helpdesk triage, backups |
| **HR** | 4 | Employee lifecycle (onboarding/offboarding), roster changes, HR app administration |
| **Finance** | 3 | Financial operations, accounting/ERP workflows, invoice & payroll approvals |
| **Sales** | 8 | CRM/portal usage, customer quotes, primary targets for phishing & external app testing |
| **Red Team** | 10 | Threat emulation, AD/privilege escalation testing, web app assessments, reporting |
| **Blue Team** | 15 | SIEM/EDR monitoring, alert triage, incident containment, forensics, detection engineering |
| **Total** | **50** | *Full simulated enterprise workforce* |
>>>>>>> 822b8d94ff95be9a26bb70d1d5484e1b72363908
