# ACME Packet Tracer Floor-Plan Backgrounds

This directory stores the visual floor-plan backgrounds used in the Cisco Packet Tracer Logical Workspace.

## Expected files

| Filename | Floor | Departments / areas |
|---|---|---|
| `Floor-1-Administration.png` | 1 | Management, HR, Finance, reception, meeting room, employee common area |
| `Floor-2-IT-Blue-Team.png` | 2 | IT & Infrastructure, Blue Team / SOC, server room, network room |
| `Floor-3-Red-Team.png` | 3 | Red Team office, isolated research lab, briefing room, evidence store |

## Use in Packet Tracer

1. Open the relevant Packet Tracer project.
2. Select the Logical Workspace.
3. Use the workspace background-image option available in your Packet Tracer version.
4. Select the matching floor image.
5. Place actual Packet Tracer devices over the relevant rooms.
6. Connect devices and configure interfaces, VLANs, gateways, routing, and security controls.
7. Save the `.pkt` file in `Network/Packet-Tracer/`.

The background is only a visual floor plan. It does not create routers, switches, PCs, servers, cables, links, VLANs, or network connectivity.

## Image guidance

- Use a top-down architectural floor plan, not a promotional illustration or a screenshot of the Packet Tracer interface.
- Keep room labels and employee counts readable.
- Leave enough open space in equipment and desk areas to overlay Packet Tracer device icons.
- Use consistent orientation and visual style across all three floors.
- Use the same department names and employee counts as `Documentation/Physical-Office-Layout.md`.
- Do not put IP addresses or VLAN IDs in the background until those values are finalized in the network design.
