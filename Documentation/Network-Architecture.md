ACME Corporation — Network Architecture
1. Purpose and status
This document defines the requirements and proposed logical design for ACME's enterprise network. It is a design starting point, not a final configuration.

The network is not yet finalized. VLAN IDs, IP subnets, routing protocols, device models, firewall rules, and server placement must be selected after the relevant networking lessons and Packet Tracer exercises have been completed.
2. Design objectives
The ACME network should:
- Support 50 simulated employees across six departments.
- Separate user, server, management, and security functions.
- Support internal websites and business applications.
- Provide controlled access to approved public-facing services.
- Centralize network services such as DNS and DHCP.
- Allow monitoring and logging without giving every team unrestricted access.
- Keep intentionally vulnerable research systems isolated.
- Be understandable, documented, and maintainable by a learner building the environment progressively.
3. Proposed logical zones
These are logical zones. They do not define final VLAN numbers or IP ranges.
Zone	Intended systems	Main security purpose
Simulated Internet / external	External test client and simulated internet	Represents untrusted external networks
DMZ	Public corporate website or reverse proxy, if required	Separates public-facing services from internal systems
User networks	Management, IT, HR, Finance, Red Team, and Blue Team workstations	Separates endpoints and applies access policies
Server network	Application servers, file services, and internal services	Hosts shared enterprise services with controlled access
Database network	Database servers and related services	Restricts database connectivity to approved applications and administrators
Management network	Network-device management and privileged administration workstations	Restricts administrative interfaces
Security monitoring network	Log collection, SIEM, and monitoring services	Protects security telemetry and monitoring infrastructure
Red Team research network	Assessment machines and intentionally vulnerable targets	Enables controlled security testing without exposing the normal company network
Blue Team analysis access	Approved analyst workstations and incident-response tools	Supports controlled defensive investigation
Guest wireless network	Guest devices, if Wi-Fi is included	Separates guest access from corporate systems
Do not create a separate VLAN for every application unless there is a documented isolation requirement and the additional complexity can be supported.
4. Initial topology concept
The high-level traffic path is expected to resemble:
                   Simulated Internet
                          |
                  [Firewall / Router]
                          |
           +--------------+----------------+
           |                               |
         [DMZ]                      [Internal Switching]
           |                               |
    Public Website              +----------+-----------+
                                |          |           |
                            User Zones  Server Zone  Management
                                |          |           |
                         Departments   Apps / AD   Admin Access
                                           |
                                     Database Zone
                                           |
                                  Restricted DB Access

                    Security monitoring receives approved logs

                    Red Team research network remains isolated
                    and reaches only explicitly approved lab targets.
This is conceptual. The Packet Tracer design will add devices, links, ports, VLANs, gateways, and routing after the required concepts are understood.
5. Department segmentation
The design should consider separate user VLANs or equivalent network segments for:
- Management.
- IT user workstations.
- HR.
- Finance.
- Red Team workstations.
- Blue Team workstations.
Additional protected segments should be considered for:
- Servers.
- Network and server administration.
- Database services.
- DMZ services.
- Security monitoring.
- Isolated research targets.
- Guest wireless devices, if included.
Department separation does not mean every department can communicate with every other department. Inter-segment communication should be explicitly permitted based on business needs.
6. Network services and design decisions
IP addressing and subnetting
- Create a private IPv4 addressing plan for the lab.
- Allocate address space by network zone and expected device count.
- Reserve addresses for infrastructure and servers.
- Document gateways, DHCP ranges, and reserved addresses.
- Consider IPv6 as a later learning milestone.
Status: Address ranges and subnet sizes are TBD until subnetting study and capacity planning are complete.
DNS
- Provide consistent internal name resolution.
- Use a private lab DNS namespace such as corp.acme.test for the simulated internal domain.
- Define records for internal applications, servers, and network services.
- Keep internal DNS separate from public DNS assumptions.
- Treat application hostnames in Internal-Applications.md as illustrative names for the private lab zone.
DHCP
- Provide address assignment for user networks where appropriate.
- Define scopes per subnet/VLAN.
- Configure appropriate gateway and DNS options.
- Reserve or statically assign infrastructure addresses where required.
Routing
- Define how traffic moves between VLANs and network zones.
- Use routing controls and ACLs to enforce approved communication.
- Document default routes and any static or dynamic routing choices.
Firewall and access control
- Use a firewall or router ACLs to control traffic between zones.
- Deny unnecessary inter-zone traffic by default where practical.
- Permit only required application, identity, DNS, DHCP, monitoring, and administration flows.
- Record the reason and owner for each exception.
NAT and external access
- Use NAT only where required by the lab's external-connectivity design.
- Public access to internal applications is not assumed.
- Any remote-access design must be separately documented and secured.
7. Proposed application placement
Service	Proposed zone	Notes
Corporate Website	DMZ, if public-facing simulation is needed	Must not have unrestricted access to internal systems
Employee Portal	Internal application/server zone	Accessible to employees according to policy
Helpdesk	Internal application/server zone	Employee submission and IT queue access
HR and Finance	Internal application/server zone	Sensitive data; strict application and database authorization
Client & Engagement Management	Internal application/server zone	Confidential client and assessment data
Administrator Portal	Restricted management path	Available only to authorized administrators
Database services	Database zone	Connections only from approved application servers and administrators
Security Operations Portal	Internal/security zone	Blue Team and approved responder access
Database Administration Console	Management zone	DBA and approved IT administration only
Vulnerable research targets	Isolated research network	No route to public internet or normal enterprise segments unless explicitly required for a controlled lab exercise
8. Physical office versus logical network
The office floor plan describes where people and equipment are located. VLANs and security zones describe how devices communicate. A department being in a separate room does not automatically isolate its devices; network segmentation and access policies must enforce that boundary.

The planned physical layout is documented separately in Physical-Office-Layout.md.
9. First Packet Tracer exercises
Build the topology incrementally:
1. Connect a few PCs to one switch and verify same-network connectivity.
2. Configure IPv4 addresses and default gateways.
3. Add a second switch and practice switch-to-switch connectivity.
4. Create separate VLANs for three sample departments.
5. Configure a trunk between switches where required.
6. Configure inter-VLAN routing.
7. Add ACLs to restrict selected department-to-department traffic.
8. Add a simulated server network and test DNS/DHCP concepts where supported by Packet Tracer.
9. Save the .pkt file and document the topology and configuration.
Do not attempt the full 50-person topology in the first exercise. Packet Tracer is for learning network behavior; it does not replace the later deployment of real Windows Server, Active Directory, databases, and monitoring systems in virtual machines.
10. Required diagrams and records
The final network design should include:
- Logical network diagram.
- Physical or virtual topology diagram.
- VLAN and subnet table.
- IP address allocation table.
- Device inventory.
- Routing and gateway table.
- Firewall and ACL policy table.
- DNS and DHCP plan.
- Application-to-network-zone mapping.
- Administrative access path.
- Research-lab isolation diagram.
11. Completion criteria
The architecture is ready for implementation when the topology and addressing plan are documented, device roles are clear, required traffic flows are understood, denied flows are identified, and the Packet Tracer prototype has been tested and saved.