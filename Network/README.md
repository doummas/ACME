# ACME Network Infrastructure

This directory contains the network design work for the ACME Corporation enterprise lab. The network will be designed and tested in Cisco Packet Tracer before the corresponding virtual infrastructure is deployed.

## Directory contents

```text
Network/
├── README.md
├── assets/
│   └── ACME-Packet-Tracer-Background.png
├── packet-tracer/       # Save .pkt project files here
├── diagrams/            # Exported topology diagrams
└── notes/               # Addressing plans, VLANs, routing and lab notes
```

> Create the `packet-tracer/`, `diagrams/`, and `notes/` folders as the project grows. Keep the source `.pkt` files and exported diagrams in version control where practical.

## Cisco Packet Tracer workspace background

The file `backgrounds/ACME-Packet-Tracer-Background.png` is a visual background for the **Logical Workspace** in Cisco Packet Tracer.

![ACME Packet Tracer background](backgrounds/ACME-Packet-Tracer-Background.png)

### How to apply it

1. Save `ACME-Packet-Tracer-Background.png` somewhere accessible on your computer.
2. Open Cisco Packet Tracer and open your ACME `.pkt` project (or create a new project).
3. Select the **Logical** workspace.
4. Open **Set Background Image** or **Set Tiled Background** from the workspace toolbar. The exact label and icon can vary between Packet Tracer versions.
5. Choose **Browse**, select `ACME-Packet-Tracer-Background.png`, and preview it.
6. Choose **Use Original Image** / the non-tiled option. If your version offers **Resize to Fit Current View**, use it only if the original-size image does not fit your workspace as expected.
7. Select **Apply**.
8. Place the actual Packet Tracer routers, switches, servers, PCs and connections over the background, then save the `.pkt` file.

To restore the default background, reopen the background dialog and select **Reset** (or the default background option available in your version).

### Important notes

- This image is decorative and organizational. The illustrated router, links, buildings, locations and labels are **not** configured network devices or live connections.
- Add and configure all real Packet Tracer devices, interfaces, cables, VLANs, IP addresses, routing and ACLs yourself.
- Treat the U.S. offices shown in the artwork as proposed fictional ACME locations. Confirm the actual sites and network requirements in `Documentation/Network-Architecture.md` before implementing them.
- The background is designed for a wide workspace. If labels or departments are obscured by device icons, zoom or reposition the topology, or use a simpler background for detailed labs.
- Keep the image file in this repository so the background can be reused. Packet Tracer project files may store custom background data differently depending on version; retain the PNG alongside the `.pkt` file for portability.

## Network design principles

As the ACME topology is developed, document and justify:

- Sites, buildings and department locations.
- VLAN IDs and subnet allocations.
- Default gateways and routing design.
- Trunk links and switch placement.
- DNS and DHCP services.
- Firewall zones, ACLs and DMZ boundaries.
- Server placement and management access.
- Red Team and Blue Team lab boundaries.
- Redundancy, monitoring and backup links where required.

Do not choose production IP ranges or VLAN assignments solely from the background artwork. Base them on the approved network design and keep the addressing plan in the project documentation.

## Suggested file organization

- `packet-tracer/` — editable Cisco Packet Tracer `.pkt` files.
- `diagrams/` — exported topology diagrams and architecture drawings.
- `notes/` — subnetting calculations, VLAN tables, device inventories and lab notes.
- `backgrounds/` — workspace background images used by Packet Tracer.

## Project status

**Current stage:** Learning networking fundamentals and preparing the ACME network architecture. The Packet Tracer background is a visual aid; the actual topology and configurations are still to be designed and tested.
