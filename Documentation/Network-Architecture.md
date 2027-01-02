# ACME Corporation — Network Architecture

## 1. Purpose and status

This document defines the logical network requirements for ACME's three-floor headquarters. It is a learning and design baseline, not a final configuration. VLAN IDs, IP ranges, device models, routing choices, port assignments, and firewall rules must be selected after the relevant networking topics have been studied and validated in Cisco Packet Tracer.

## 2. Design objectives

The network should:
- Support 50 simulated employees across six departments.
- Reflect the three-floor physical office without confusing physical placement with logical segmentation.
- Separate user, server, database, management, DMZ, security-monitoring, and research functions.
- Support internal applications and controlled public-facing access to the corporate website if required.
- Provide centralized DNS and DHCP where appropriate.
- Allow required monitoring while limiting who can access security telemetry and evidence.
- Keep the Red Team research lab isolated from normal corporate systems.
- Remain small enough for a learner to build, test, document, and troubleshoot progressively.

## 3. Physical floor allocation

| Floor | Physical areas | Employees |
|---|---|---:|
| Floor 1 — Administration | Management, HR, Finance, reception, meeting room, employee common area | 13 |
| Floor 2 — IT and Blue Team | IT & Infrastructure, Blue Team / SOC, server room, network room | 25 |
| Floor 3 — Red Team | Red Team office, isolated research lab, briefing room, evidence store | 12 |
| **Total** | **Three floors** | **50** |

The physical floor placement is documented in `Physical-Office-Layout.md`.

## 4. Proposed logical network zones

These are logical zones. They do not yet define final VLAN numbers or IP ranges.

| Zone | Intended systems | Main purpose |
|---|---|---|
| Simulated Internet / external | External test client and simulated internet | Represents untrusted external networks |
| DMZ | Corporate website or reverse proxy, if public-facing simulation is required | Separates public-facing services from internal systems |
| Management user zone | Management workstations on Floor 1 | Restricts access to approved management services |
| HR user zone | HR workstations on Floor 1 | Protects personnel workflows and records |
| Finance user zone | Finance workstations on Floor 1 | Protects financial workflows and records |
| IT user zone | IT workstations on Floor 2 | Supports infrastructure administration and helpdesk work |
| Blue Team / SOC zone | SOC workstations on Floor 2 | Supports monitoring and incident response |
| Red Team office zone | Red Team office workstations on Floor 3 | Supports approved assessment work |
| Red Team research zone | Test systems, isolated virtual targets, research lab devices on Floor 3 | Isolates intentionally vulnerable and assessment targets |
| Evidence zone | Restricted digital evidence repository and approved evidence-handling systems | Protects engagement evidence and chain-of-custody records |
| Server zone | Application, file, identity, and internal infrastructure services in the Floor 2 server room | Hosts shared enterprise services |
| Database zone | Database servers | Restricts database connections to approved applications and administrators |
| Network management zone | Firewall, router, switch management interfaces and admin workstation access | Protects infrastructure management interfaces |
| Security monitoring zone | SIEM/log collection and monitoring services | Protects security telemetry and log access |
| Guest/visitor zone | Guest devices or meeting-room access, if implemented | Prevents visitor access to corporate systems |

Do not create one VLAN per room or application automatically. Use a separate segment when it has a clear security or operational reason and can be maintained.

## 5. Initial topology concept

```text
                         Simulated Internet
                                |
                         [Edge Firewall]
                                |
                    +-----------+-----------+
                    |                       |
                  [DMZ]              [Core Switching]
                    |                       |
             Corporate Website       +-----+-------------------------+
                                     |     |       |       |          |
                                  Floor 1 Floor 2 Floor 2 Floor 3   Shared
                                  Admin   IT      SOC     Red Team  Services
                                     |     |       |       |          |
                                     +-----+-------+-------+----------+
                                                   |
                         +-------------------------+-------------------+
                         |             |             |          |       |
                      Server        Database      Security   Evidence  Research
                       Zone          Zone         Monitoring   Zone     Lab Zone

        Red Team Research Zone: isolated by default; access only to approved lab targets.
        Evidence Zone: restricted to assigned engagement personnel and evidence custodians.
        Blue Team: receives approved telemetry; no automatic unrestricted evidence access.
```

This is conceptual only. The Packet Tracer topology will add actual devices, links, ports, VLANs, gateways, and routing after the required concepts are understood.

## 6. Department segmentation

The design should consider separate user segments for:
- Management.
- IT & Infrastructure.
- HR.
- Finance.
- Red Team office workstations.
- Blue Team / SOC workstations.

Additional protected segments should be considered for:
- Servers.
- Network and server management.
- Database services.
- DMZ services.
- Security monitoring.
- Red Team research targets.
- Evidence repository.
- Guest wireless devices, if included.

Department membership does not imply unrestricted communication. Inter-zone traffic must be explicitly permitted based on business needs.

## 7. Red Team research and evidence boundaries

The Red Team office, research lab, and evidence store are separate physical and logical functions.

- Red Team office workstations should access normal corporate services only as approved for their role.
- Research systems should be isolated from normal corporate networks by default. Do not bridge vulnerable lab targets directly to the production-style enterprise network.
- Any temporary path between research and other zones must be explicitly authorized, narrowly filtered, time-limited, logged, and removed after the exercise.
- Evidence systems should be in a restricted evidence zone with least-privilege access, encryption where supported, audit logging, and documented chain of custody.
- Blue Team monitoring may receive approved security telemetry from the research environment, but this does not grant automatic access to evidence contents.

## 8. Network services and design decisions

### IP addressing and subnetting
- Create a private IPv4 addressing plan for the lab.
- Allocate address space by logical zone and expected device count.
- Reserve addresses for network infrastructure and servers.
- Document gateways, DHCP scopes, reservations, and static addresses.
- Consider IPv6 after the initial IPv4 design is understood.
- **Status:** Address ranges and subnet sizes remain TBD until subnetting study and capacity planning are complete.

### DNS
- Provide consistent internal name resolution.
- Use a private lab namespace such as `corp.acme.test` for the simulated domain.
- Define records for internal applications, servers, and network services.
- Keep internal DNS separate from public DNS assumptions.

### DHCP
- Provide address assignment for user networks where appropriate.
- Define scopes per subnet/VLAN.
- Configure the correct gateway and DNS options.
- Reserve or statically assign infrastructure addresses where required.

### Routing
- Define how traffic moves between VLANs and network zones.
- Use routing controls and ACLs to enforce approved communication.
- Document default routes and any static or dynamic routing decisions.

### Firewall and access control
- Control traffic between zones with a firewall or router ACLs.
- Deny unnecessary inter-zone traffic by default where practical.
- Permit only required application, identity, DNS, DHCP, monitoring, backup, and administrative flows.
- Restrict the research zone and evidence zone separately.
- Document the owner and reason for each exception.

### NAT and external access
- Use NAT only where required by the external-connectivity design.
- Do not assume internal applications need public access.
- Document and secure any remote-access design separately.

## 9. Proposed application placement

| Service | Proposed zone | Notes |
|---|---|---|
| Corporate Website | DMZ, if public-facing simulation is required | Must not have unrestricted access to internal systems |
| Employee Portal | Internal application/server zone | Employee access according to policy |
| Helpdesk | Internal application/server zone | Employee submission and IT queue access |
| HR and Finance | Internal application/server zone | Sensitive data; strict application and database authorization |
| Client & Engagement Management | Internal application/server zone | Confidential scope, authorization, and engagement records |
| Administrator Portal | Restricted management path | Authorized administrators only |
| Database services | Database zone | Only approved application servers and administrators |
| Security Operations Portal | Internal/security zone | Blue Team and approved responders |
| Database Administration Console | Management zone | DBA and approved IT administration only |
| Evidence repository | Evidence zone | Assigned engagement access and audit logging |
| Vulnerable research targets | Isolated research zone | No route to normal enterprise segments by default |

## 10. Physical office versus logical network

The floor plan describes where people and equipment are located. VLANs and network zones describe how devices communicate. A department in a separate room is not automatically isolated. A server rack in the same physical room may host services belonging to separate logical zones.

The Floor 2 server room may physically contain different rack groups for applications/AD, files/DNS, database, DMZ web, SIEM/logging, and backups. Their logical boundaries must still be enforced by network and host controls.

The Floor 2 network room is a physical equipment area. The management network is a logical zone and should be documented separately from physical devices such as the firewall, edge router, core switches, and management switch/console.

## 11. First Packet Tracer exercises

Build incrementally:
1. Connect a few PCs to one switch and verify same-network connectivity.
2. Configure IPv4 addresses and default gateways.
3. Add a second switch and test switch-to-switch connectivity.
4. Create separate VLANs for three sample departments.
5. Configure a trunk where required.
6. Configure inter-VLAN routing.
7. Apply ACLs to restrict selected department-to-department traffic.
8. Add a simulated server network and practice DNS/DHCP concepts where Packet Tracer supports them.
9. Save the `.pkt` file and document the topology and configuration.
10. Expand toward the ACME floor plan only after the smaller topology works.

Do not attempt all 50 employees in the first exercise. Packet Tracer is for learning network behavior; it does not replace later deployment of Windows Server, Active Directory, databases, and monitoring in virtual machines.

## 12. Required diagrams and records

The completed network design should include:
- Three-floor physical office plan.
- Logical network diagram.
- Physical or virtual topology diagram.
- VLAN and subnet table.
- IP allocation table.
- Device inventory.
- Routing and gateway table.
- Firewall and ACL policy table.
- DNS and DHCP plan.
- Application-to-network-zone mapping.
- Administrative access path.
- Red Team research isolation diagram.
- Evidence-zone access path.

## 13. Completion criteria

The architecture is ready for implementation when the topology and addressing plan are documented, device roles are clear, required traffic flows are understood, denied flows are identified, the research and evidence zones are separately controlled, and the Packet Tracer prototype has been tested and saved.
