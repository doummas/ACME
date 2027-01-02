# ACME Corporation — Network Architecture

## 1. Purpose and status

This document defines the requirements and proposed logical design for ACME's enterprise network. It is a design starting point, not a final configuration.

The network is not yet finalized. VLAN IDs, IP subnets, routing protocols, device models, firewall rules, and server placement must be selected after the relevant networking lessons and Packet Tracer exercises have been completed.

## 2. Design objectives

The ACME network should:

- Support 50 simulated employees across six departments.
- Separate user, server, management, and security functions.
- Support internal websites and business applications.
- Provide controlled access to approved public-facing services.
- Centralize network services such as DNS and DHCP.
- Allow monitoring and logging without giving every team unrestricted access.
- Keep intentionally vulnerable research systems isolated.
- Be understandable, documented, and maintainable by a learner building the environment progressively.

## 3. Proposed logical zones

The initial design should consider the following zones. These are logical zones; they do not yet define final VLAN numbers or IP ranges.

| Zone | Intended systems | Main security purpose |
|---|---|---|
| Internet / simulated external network | External test client and simulated internet | Represents untrusted external networks |
| DMZ | Public corporate website or reverse proxy, if required | Separates public-facing services from internal systems |
| User networks | Management, IT users, HR, Finance, Red Team, Blue Team workstations | Separates departmental endpoints and applies access policy |
| Server network | Application servers, file services, internal DNS/DHCP as designed | Hosts shared enterprise services with controlled access |
| Database network | Database servers and database-related services | Restricts direct database connectivity to approved applications and administrators |
| Management network | Network-device management and privileged administration workstations | Restricts administrative interfaces |
| Security monitoring network | Log collection, SIEM, monitoring services | Protects security telemetry and monitoring infrastructure |
| Red Team research network | Isolated assessment machines and intentionally vulnerable targets | Enables controlled security testing without exposing the normal company network |
| Blue Team analysis access | Approved analyst workstations and incident-response tools | Allows controlled defensive investigation |

The exact number of VLANs may change. Do not create a VLAN for every application unless there is a documented isolation requirement and the extra complexity can be supported.

## 4. Initial topology concept

The high-level traffic path is expected to resemble:

```text
                  Simulated Internet
                         |
                  [Firewall / Router]
                         |
          +--------------+---------------+
          |                              |
        [DMZ]                     [Internal Switching]
          |                              |
   Public website              +---------+-----------+
                               |         |           |
                           User VLANs  Server Zone  Management Zone
                               |         |           |
                         Departments  Apps / AD   Admin access
                                         |
                                   Database Zone
                                         |
                                  Restricted DB access

              Security monitoring receives approved logs

              Red Team research network is isolated and
              reaches only explicitly approved lab targets.
```

This is a conceptual diagram. The Packet Tracer design will add device-level detail, links, ports, VLANs, gateways, and routing after the required concepts are understood.

## 5. Department segmentation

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

Department separation does not mean every department must be able to communicate with every other department. Inter-segment communication should be explicitly permitted based on business needs.

## 6. Network services

### IP addressing and subnetting

- Create a private IPv4 addressing plan for the lab.
- Allocate address space by network zone and expected device count.
- Reserve addresses for infrastructure and servers.
- Document default gateways, DHCP ranges, and reserved addresses.
- Consider IPv6 as a later learning milestone.

**Status:** Address ranges and subnet sizes are TBD until subnetting study and capacity planning are complete.

### DNS

- Provide consistent internal name resolution.
- Use a private lab DNS namespace such as `corp.acme.test` for the simulated internal domain.
- Define records for internal applications, servers, and network services.
- Keep internal DNS separate from public DNS assumptions.

The application hostnames listed in `Internal-Applications.md` are illustrative names for the private lab zone.

### DHCP

- Provide address assignment for user networks where appropriate.
- Define scopes per subnet/VLAN.
- Configure appropriate gateway and DNS options.
- Reserve or statically assign infrastructure addresses where required.

### Routing

- Define how traffic moves between VLANs and network zones.
- Use routing controls and ACLs to enforce approved communication.
- Document default routes and any static or dynamic routing choices.

### Firewall and access control

- Use a firewall or router ACLs to control traffic between zones.
- Deny unnecessary inter-zone traffic by default where practical.
- Permit only required application, identity, DNS, DHCP, monitoring, and administration flows.
- Record the reason and owner for each exception.

### NAT and external access

- Use NAT only where required by the lab's external-connectivity design.
- Public access to internal applications is not assumed.
- Any remote-access design must be separately documented and secured.

## 7. Proposed application placement

| Service | Proposed zone | Notes |
|---|---|---|
| Corporate website | DMZ, if public-facing simulation is needed | Must not have direct unrestricted access to internal systems |
| Employee Portal | Internal application/server zone | Accessible to employees according to policy |
| Helpdesk | Internal application/server zone | Employee submission and IT queue access |
| HR and Finance | Internal application/server zone | Sensitive data; strict application and database authorization |
| Client & Engagement Management | Internal application/server zone | Confidential client and assessment data |
| Administrator Portal | Restricted management path | Available only to authorized administrators |
| Database services | Database zone | Connections only from approved application servers and administrators |
| Security Operations Portal | Internal/security zone | Blue Team and approved responder access |
| Database administration console | Management zone | DBA and approved IT administration only |
| Vulnerable research targets | Isolated research network | No route to public internet or normal enterprise segments unless explicitly required for a controlled lab exercise |

## 8. First Packet Tracer exercise

The first ACME network prototype should remain small. Build it incrementally:

1. Connect a few PCs to one switch and verify same-network connectivity.
2. Configure IPv4 addresses and default gateways.
3. Add a second switch and practice switch-to-switch connectivity.
4. Create separate VLANs for three sample departments.
5. Configure a trunk between switches where required.
6. Configure inter-VLAN routing.
7. Add ACLs to restrict selected department-to-department traffic.
8. Add a simulated server network and test DNS/DHCP concepts where supported by Packet Tracer.
9. Save the `.pkt` file and document the topology and configuration.

Do not attempt the full 50-person topology in the first exercise.

## 9. Required diagrams and records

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

## 10. Security requirements

- Management interfaces must not be reachable from ordinary employee VLANs.
- Databases must not be directly reachable from user networks.
- Public-facing services must be isolated from internal services.
- Department access must follow the Access Control Model.
- Monitoring systems must receive required logs through documented paths.
- Red Team research machines must be isolated from real or sensitive business systems.
- Vulnerable targets must not be exposed to the public internet.
- Firewall rules and ACLs must be documented, reviewed, and tested.

## 11. Decisions still to be made

- Final hypervisor and virtual-switch design.
- Router and switch models or Packet Tracer equivalents.
- VLAN IDs and subnet ranges.
- Firewall platform and rule structure.
- Internal DNS and DHCP placement.
- Server counts and resource allocations.
- Whether the DMZ is physically or virtually separated.
- How the SIEM/log collector is placed and accessed.
- The method for remote access, if needed.

These decisions will be made after the relevant Cisco networking topics are studied and the first Packet Tracer prototype is reviewed.
