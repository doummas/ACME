# ACME Corporation — Network Architecture

## 1. Purpose and status

This document defines the requirements and proposed logical design for ACME's enterprise network. It is a design baseline, not a final configuration. The final topology must be developed and validated through Cisco Packet Tracer exercises before implementation.

Do not assign final VLAN IDs, IP subnets, routing protocols, device models, port mappings, or firewall rules until the relevant networking concepts have been studied and tested.

## 2. Design objectives

The network should:
- Support 50 simulated employees across six departments and three floors.
- Provide reliable wired connectivity and secured wireless connectivity if included.
- Separate user, server, management, guest, DMZ, database, monitoring, research, and evidence functions where justified.
- Support internal business applications and controlled public-facing services.
- Centralize DNS and DHCP services for the lab.
- Permit only required inter-zone traffic.
- Allow security monitoring without granting unrestricted access to every system or record.
- Isolate intentionally vulnerable research targets from normal corporate and public networks by default.
- Be simple enough to build and troubleshoot progressively.

## 3. Physical-to-logical mapping

The three floors are physical locations. They do not determine the network boundaries by themselves.

| Floor | Physical areas | Network considerations |
|---|---|---|
| Floor 1 | Management, HR, Finance, reception, meeting room, common area | Department user segments; visitor/guest connectivity separated from corporate access |
| Floor 2 | IT, Blue Team / SOC, server room, network room | IT and SOC user segments; restricted management, server, monitoring, and infrastructure services |
| Floor 3 | Red Team office, Research Lab, briefing room, Evidence Store | Red Team user segment; isolated research targets; restricted evidence storage; controlled briefing/visitor connectivity |

The Floor 2 network room is the proposed main network distribution point for the initial headquarters design. A final physical design should decide whether each floor needs an access switch or local distribution point, and how inter-floor cabling is represented.

## 4. Proposed logical zones

These are functional zones, not final VLAN assignments.

| Zone | Intended systems | Security purpose |
|---|---|---|
| Simulated Internet / external | External test client and simulated internet | Represents untrusted external networks |
| DMZ | Public corporate website or reverse proxy, if required | Separates approved public-facing services from internal systems |
| Management users | Management workstations | Restricts access to approved business and engagement functions |
| IT users | IT workstations and support tools | Supports infrastructure administration and technical support |
| HR users | HR workstations | Protects personnel records and HR workflows |
| Finance users | Finance workstations | Protects financial records and workflows |
| Red Team users | Red Team office workstations | Supports engagement work without automatically granting access to isolated targets or evidence |
| Blue Team users | SOC analyst workstations | Supports monitoring and incident response |
| Server network | Application, file, identity, and internal service hosts | Hosts services with restricted inbound access |
| Database network | Database services | Limits database connections to approved applications and administrators |
| Network management | Device-management interfaces and privileged admin workstations | Protects routers, switches, firewalls, DNS, and DHCP administration |
| Security monitoring | SIEM/log collection and monitoring services | Protects telemetry and monitoring infrastructure |
| Research lab management | Red Team lab administration and hypervisor management | Controls authorized operation of lab infrastructure |
| Research targets | Intentionally vulnerable systems and test targets | Keeps vulnerable targets isolated from normal enterprise services |
| Evidence storage | Digital evidence repository and related services | Restricts evidence access and preserves integrity |
| Guest wireless | Guest devices, if Wi-Fi is included | Separates visitor access from corporate resources |

Do not create a separate network for every application unless there is a documented security or operational reason. Consolidate carefully while preserving meaningful boundaries.

## 5. High-level topology concept

```text
        Simulated Internet
                |
          [Edge Router]
                |
         [Edge Firewall] -------- DMZ (Corporate Website)
                |
     [Core Switching / Routing]
                |
    +-----------+-----------+------------------+
    |           |           |                  |
 User       Server      Management        Security
 Networks   Network     Network           Monitoring
    |           |
 Six Depts   Apps / AD / Files ---- Database Network (restricted)

 Research Lab ---- [Controlled Lab Gateway] ---- Research Targets
                   (approved access only)

 Evidence Store ---- restricted storage path
```

The DMZ has its own firewall interface, so internet traffic to the website does not cross the internal core.

This is a conceptual diagram. Packet Tracer files must contain the actual devices, links, interfaces, VLANs, gateways, routes, ACLs, and verified traffic tests.

### First build

Start with the department user segments, servers, management, and guest (if Wi-Fi is used). Add database, monitoring, research, and evidence segments one at a time, testing each.

## 6. Department segmentation

The network design should consider separate user segments for:
- Management.
- IT & Infrastructure.
- HR.
- Finance.
- Red Team office workstations.
- Blue Team / SOC workstations.

Additional segments should be considered for:
- Servers and internal applications.
- Active Directory and infrastructure services.
- Network management.
- Database services.
- DMZ services.
- Security monitoring.
- Research Lab management.
- Isolated research targets.
- Evidence storage.
- Guest wireless, if used.

Inter-segment communication must be explicitly permitted according to business need. A department should not be able to reach every other department or server by default.

## 7. Floor-by-floor network considerations

### Floor 1 — Administration
- Provide access switching for Management, HR, and Finance workstations.
- Keep reception/guest connectivity separate from corporate employee access.
- Restrict HR and Finance application access using both network controls and application authorization.
- Connect approved shared devices such as printers only to the segments and services that need them.

### Floor 2 — IT and Blue Team
- Provide access switching for IT and Blue Team/SOC workstations.
- Treat the server room and network room as physically restricted spaces.
- Keep device management interfaces on the management network.
- Keep SIEM/log collection protected; Blue Team analyst access should use approved roles and interfaces.
- The server room may physically contain services belonging to different logical zones, including DMZ, application, identity, file, database, and backup functions.

### Floor 3 — Red Team
- Red Team office endpoints belong to the normal Red Team user segment.
- Research Lab management and research targets must be separate logical zones.
- Default to no route from intentionally vulnerable targets to corporate user networks or public internet.
- Use a controlled gateway or jump path for any explicitly approved test access.
- Evidence storage must have a restricted path and must not be a general share for all Red Team users.
- The briefing room's guest connectivity, if needed, must not provide access to the lab or evidence store.

## 8. Network services

### IP addressing and subnetting
Create an address plan after subnetting practice. Document network ID, prefix/mask, default gateway, DHCP scope, reserved addresses, DNS servers, and purpose for every segment.

### DNS
- Use the lab's internal DNS for internal hostnames.
- The proposed Active Directory namespace is `corp.acme.test`.
- Use illustrative internal application hostnames only within the private lab DNS zone.
- Do not treat `.test` hostnames as public internet domains.

### DHCP
- Use documented scopes for employee networks where appropriate.
- Reserve static addresses for infrastructure devices and servers when justified.
- Ensure guest or research DHCP services cannot leak into corporate segments.

### Routing and access control
- Define gateways and inter-VLAN routing after the VLAN plan is understood.
- Apply ACLs/firewall rules based on required flows, not broad convenience rules.
- Document each exception with source, destination, service, business reason, owner, and review date.

### Wireless
- Separate corporate and guest wireless access if both are implemented.
- Apply authentication appropriate for the chosen lab setup.
- Do not bridge guest Wi-Fi into internal servers or management interfaces.

## 9. Core traffic requirements

Document and later validate flows such as:
- Employee workstations to approved internal applications.
- Domain-joined clients to required AD/DNS services.
- Application servers to only their required database services.
- IT administrative workstations to approved management interfaces.
- Blue Team tools to approved log sources and telemetry endpoints.
- Corporate Website in the DMZ to explicitly required backend services only.
- Research Lab management to designated research targets.
- Evidence services to assigned Red Team users and designated custodians only.

Do not permit broad any-to-any access as a shortcut.

### Starter traffic matrix

Ports are filled in as each service is chosen. Anything not listed is denied.

| Source | Destination | Purpose | Ports | Action |
|---|---|---|---|---|
| Employee workstations | Approved internal applications | Daily work | TBD | Allow |
| Domain-joined clients | AD / DNS services | Sign-in and name resolution | TBD | Allow |
| Application servers | Their own database services | Application data | TBD | Allow |
| IT admin workstations | Management interfaces | Administration | TBD | Allow |
| Approved log sources | Log collection / SIEM | Telemetry | TBD | Allow |
| DMZ website | Explicitly required backend only | None required for a static site | TBD | Deny until needed |
| Research Lab management | Research targets | Controlled testing | TBD | Allow when approved |
| Assigned Red Team users and custodians | Evidence services | Evidence handling | TBD | Allow |
| Research targets | Corporate networks and internet | Isolation | Any | Deny |

## 10. Safety and isolation

- Use synthetic devices, accounts, and traffic.
- Keep vulnerable research targets isolated by default.
- Do not expose internal applications, database ports, administrative interfaces, or lab targets to the public internet.
- Use snapshots and backups before controlled test exercises.
- Stop a test if it begins affecting systems outside the approved lab scope.

## 11. Decisions intentionally left open

- Final VLAN IDs and names.
- IPv4/IPv6 plan and subnet sizes.
- Number and model of routers, switches, firewalls, and access points.
- Whether routing is performed by a router, Layer 3 switch, or firewall.
- Floor access-switch placement and inter-floor uplinks.
- Firewall/ACL rules and approved traffic matrix.
- DHCP scope and DNS server placement.
- DMZ implementation details.
- Lab gateway design and evidence-store network path.

These decisions must be recorded after study and validated in Packet Tracer. Do not invent them in the floor-plan image.
