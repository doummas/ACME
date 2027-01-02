# ACME Corporation — Enterprise Infrastructure & Cybersecurity Lab

![Project Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Project Type](https://img.shields.io/badge/Type-Enterprise%20Simulation-blue)
![Focus](https://img.shields.io/badge/Focus-Infrastructure%20%7C%20Cybersecurity-red)

## 1. Project Overview

ACME Corporation is a fictional cybersecurity company whose complete IT infrastructure will be designed, developed, deployed, and secured from scratch.

This project aims to simulate a real-world enterprise environment, including corporate networks, Windows infrastructure, Active Directory, internal applications, databases, and security monitoring systems.

The environment will serve as a practical learning and research platform for enterprise infrastructure engineering, web development, system administration, penetration testing, vulnerability research, and red team operations.

The objective is not simply to deploy services, but to understand how every component works, communicates, and interacts with the rest of the enterprise.

## 2. Company Profile

| Property | Description |
|---|---|
| Company name | ACME Corporation |
| Industry | Cybersecurity Services |
| Planned employees | 50 |
| Departments | Management, IT, HR, Finance, Sales, Red Team, Blue Team |
| Environment | Simulated enterprise infrastructure |
| Deployment | Virtualized environment |
| Main objective | Enterprise engineering and cybersecurity research |

## 3. Organizational Structure

The company is divided into seven departments.

| Department | Employees | Responsibilities |
|---|---:|---|
| Management | 3 | Company administration and strategic decisions |
| IT | 7 | Infrastructure administration and technical support |
| HR | 4 | Employee records and human resources management |
| Finance | 3 | Financial operations and company finances |
| Sales | 8 | Customer relations, quotes and CRM use |
| Red Team | 10 | Authorized security assessments and attack simulation |
| Blue Team | 15 | Security monitoring, defense and incident response |
| **Total** | **50** | |

### Department Responsibilities

**Management**
- Manage company operations.
- Make organizational decisions.
- Access company-level reports.

**IT Department**
- Manage enterprise infrastructure.
- Administer servers and services.
- Provide employee technical support.
- Maintain network and system availability.

**HR Department**
- Manage employee records.
- Handle recruitment and employee information.
- Maintain HR-related applications.

**Finance Department**
- Manage financial operations.
- Maintain financial records.
- Use financial management applications.

**Sales**
- Manage customer relationships and quotes.
- Use the customer system.

**Red Team**
- Conduct authorized penetration tests.
- Assess enterprise infrastructure security.
- Investigate vulnerabilities.
- Simulate controlled attack scenarios.

**Blue Team**
- Monitor enterprise infrastructure.
- Investigate security alerts.
- Analyze system and network activity.
- Respond to security incidents.
- Improve security monitoring and defenses.

## 4. Required Enterprise Systems

The planned environment will contain the following components.

### Windows Infrastructure
- Windows Server.
- Active Directory Domain Services.
- Domain users and security groups.
- Organizational Units.
- Group Policy.
- Windows employee workstations.
- File servers.

### Network Infrastructure
- Enterprise network.
- DNS.
- DHCP.
- Firewall and network gateway.
- Network segmentation.
- Internal and external network boundaries.

### Web Applications
- Corporate website.
- Employee portal.
- HR management application.
- Finance application.
- IT helpdesk application.
- Internal APIs.

### Database Infrastructure
- Database server.
- Application databases.
- Database access management.
- Backup and recovery.

### Security Infrastructure
- Security monitoring system.
- Windows event logging.
- Sysmon.
- Centralized log collection.
- Security alert monitoring.
- Vulnerability assessment capabilities.

## 5. Access Control Model

The following table defines the initial planned access permissions for each department.

| Resource | Management | HR | Finance | IT | Sales | Red Team | Blue Team |
|---|---|---|---|---|---|---|---|
| Employee records | Limited | Full | None | Limited | None | Request | Necessary |
| Financial system | Read | None | Full | Technical | None | None | None |
| Helpdesk | Submit | Submit | Submit | Full | Submit | Submit | Necessary |
| Customer system | Read | None | Limited | Technical | Limited | None | Necessary |

### Access Control Principles

The enterprise will follow the principle of least privilege.

Each department should receive only the permissions necessary to perform its responsibilities.

Access permissions will be implemented and enforced through appropriate application-level authorization, Active Directory groups, and infrastructure access controls.

The access levels are defined in [Access-Control.md](Documentation/Access-Control.md).

## 6. Project Objectives

The main objectives of this project are:

1. Build a complete enterprise environment from scratch.
2. Design and configure an enterprise network.
3. Understand Windows Server and Active Directory.
4. Develop corporate web applications and internal services.
5. Understand how databases and applications communicate.
6. Implement enterprise authentication and authorization.
7. Configure access controls and network security.
8. Implement security monitoring and logging.
9. Conduct authorized infrastructure and application security assessments.
10. Identify, document, and remediate vulnerabilities.
11. Understand red team and blue team operations.
12. Develop practical enterprise cybersecurity skills.

## 7. Development Roadmap

The project will be developed through progressive phases.

- [x] Create the project repository.
- [x] Establish initial repository structure.
- [x] Define company overview.
- [x] Finalize organizational structure.
- [ ] Define detailed access-control policies.
- [ ] Design enterprise network architecture.
- [ ] Set up virtualization environment.
- [ ] Deploy Windows Server.
- [ ] Configure Active Directory.
- [ ] Develop corporate web applications.
- [ ] Implement database infrastructure.
- [ ] Integrate enterprise authentication.
- [ ] Configure network segmentation and firewalls.
- [ ] Implement security monitoring.
- [ ] Conduct web application security assessments.
- [ ] Conduct internal infrastructure assessments.
- [ ] Perform controlled red team exercises.
- [ ] Perform blue team detection exercises.
- [ ] Remediate vulnerabilities.
- [ ] Complete final documentation.

## 8. Security Assessment Strategy

Once the enterprise environment is functional, it will be used for controlled security assessments.

### Web Application Security
- Authentication and session management.
- Authorization and access control.
- API security.
- Business logic vulnerabilities.
- Input validation.
- Data exposure.

### Infrastructure Security
- Active Directory security.
- Windows server configuration.
- User and group permissions.
- Network segmentation.
- Service configuration.
- Infrastructure access controls.

### Red Team Exercises
- Authorized attack simulation.
- Attack-surface assessment.
- Security weakness identification.
- Attack-path documentation.
- Technical reporting.

### Blue Team Exercises
- Security event monitoring.
- Log analysis.
- Threat detection.
- Incident investigation.
- Detection improvement.
- Security remediation.

All security assessments will be restricted to infrastructure owned by the project or explicitly authorized for testing.

## 9. Documentation

The project will maintain technical documentation covering:

- Company requirements.
- Organizational structure.
- Network architecture.
- Active Directory design.
- Infrastructure configuration.
- Application architecture.
- Database design.
- Access-control policies.
- Security assessments.
- Vulnerability findings.
- Remediation procedures.

## 10. Repository Structure

```text
ACME/
│
├── README.md
│
├── Documentation/
│   ├── Company-Overview.md
│   ├── Requirements.md
│   ├── Access-Control.md
│   ├── Roadmap.md
│   └── Network-Architecture.md (planned)
│
├── Network/
│
├── Windows-Server/
│
├── Active-Directory/
│
├── Web-Applications/
│
├── Database/
│
├── Security/
│
├── Monitoring/
│
└── Reports/
```

## 11. Project Status

**Current phase: Company planning and documentation.**

The organizational structure is defined. Detailed access-control policies are next.

The next development milestone is designing the network architecture before deploying the virtualized infrastructure.

## 12. Authors

- **Doummas**: documentation and access-control design
- **Yahya Sammoud**: website and initial documentation

Areas of interest:
- Cybersecurity
- Enterprise Infrastructure
- Red Teaming
- Blue Teaming
- Vulnerability Research
- Web Application Security

---

*ACME Corporation is an educational enterprise engineering and cybersecurity project designed to develop practical knowledge through building, understanding, securing, and assessing a complete simulated corporate environment.*
