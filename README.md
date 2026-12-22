# Star College Network Design

**Cisco Packet Tracer | Campus Networking | Network Security | High Availability | Network Management**

## Project overview

This project models a college campus network using Cisco Packet Tracer. I designed departmental local area networks (LANs), a dedicated server zone, an external network, a more resilient campus architecture, and a separate office and network-management network. The designs illustrate how a college can connect users, centralize network services, separate security zones, provide multiple network paths, and connect remote office networks to an upstream network.

The project uses **star topology within departmental LANs** and a **hybrid, hierarchical topology across the campus**. The redundant design introduces multiple Layer 3 switches, firewalls, routers, and cross-connections.

> **Project status:** The topology diagrams and original Packet Tracer simulation are included. This README describes the devices, connections, and address labels visible in the submitted screenshots. Actual running configurations, VLAN IDs, routing protocols, firewall policies, service settings, and successful connectivity are not asserted unless they are verified in the simulation.

## Contents

- [Design objectives](#design-objectives)
- [Topology 1: Segmented campus network](#topology-1-segmented-campus-network)
- [Topology 2: Redundant campus network](#topology-2-redundant-campus-network)
- [Topology 3: Office and network management](#topology-3-office-and-network-management)
- [Network service design](#network-service-design)
- [Security and resilience](#security-and-resilience)
- [Tools, devices and networking concepts](#tools-devices-and-networking-concepts)
- [How to open the project](#how-to-open-the-project)
- [Testing and verification](#testing-and-verification)
- [Repository structure](#repository-structure)

## Design objectives

- Separate Finance, Human Resources (HR), Information Technology (IT), servers, and external users into identifiable network areas.
- Connect endpoint devices to departmental access switches using a star layout.
- Provide central connectivity through multilayer switching.
- Position firewalls between internal, external, and server-side network areas.
- Include a dedicated server zone for essential network and application services.
- Develop a second topology with multiple routers, firewalls, core switches, and redundant links to reduce reliance on individual devices and connections.
- Connect the principal's office and staff office to a network-management/WAN area.
- Include wired desktops, a laptop, a smartphone, a tablet, and a wireless router.
- Document network interface connections and the addressing labels used in the office/WAN diagram.

---

## Topology 1: Segmented campus network

![Segmented Star College campus network](diagrams/segmented-campus-network.webp)

### Architecture

The first design uses a central Cisco 3560-series multilayer switch to interconnect the campus. The Finance, HR, and IT departments each have an access switch connected to the central switch. Two ASA firewalls are placed at the external network boundary and the server-zone boundary.

The major paths shown are:

```text
Cloud / external upstream
          |
     ISR4331 router
          |
      ASA firewall  ------ External access switch ------ External PCs
          |
   Multilayer switch
     |      |      |       |
 Finance    HR     IT   ASA firewall
     |      |      |       |
  4 PCs   3 PCs  4 PCs   Server access switch
                          |
                     DNS / DHCP / WEB / EMAIL
```

### Device inventory

| Device category | Model/type visible in the diagram | Count |
| --- | --- | ---: |
| End-user desktops | PC-PT | 14 |
| Servers | Server-PT | 4 |
| Department/external/server access switches | Cisco 2960-24TT series | 5 |
| Central multilayer switch | Cisco 3560 series | 1 |
| Firewalls | Cisco ASA 5506-X | 2 |
| Edge router | Cisco ISR4331 | 1 |
| Upstream cloud | Cloud-PT | 1 |

Counts are based on the visible icons in this topology only.

### Departmental and network zones

| Zone | Connected devices | Access-layer connectivity |
| --- | --- | --- |
| External Network | PC0, PC1, PC2 | 2960 access switch (Switch4), connected to the edge ASA |
| Finance | PC3, PC4, PC5, PC6 | 2960 access switch (Switch0), uplink to multilayer switch |
| Human Resources (HR) | PC7, PC8, PC9 | 2960 access switch (Switch1), uplink to multilayer switch |
| Information Technology (IT) | PC10, PC11, PC12, PC13 | 2960 access switch (Switch2), uplink to multilayer switch |
| Server Zone | DNS, DHCP, WEB, EMAIL | Dedicated access switch, behind a second ASA firewall |

### Physical interface layout

The following connections are readable in the first diagram. `Fa` denotes FastEthernet, and `Gi` denotes GigabitEthernet.

| From | Interface | To | Interface |
| --- | --- | --- | --- |
| Cloud0 | Eth6 | Router0 | Gi0/0/0 |
| Router0 | Gi0/0/1 | Edge ASA0 | Gi1/1 |
| Edge ASA0 | Gi1/2 | Multilayer switch | Fa0/1 |
| Edge ASA0 | Gi1/3 | External Switch4 | Fa0/5 |
| Multilayer switch | Fa0/5 | Finance Switch0 | Fa0/1 |
| Multilayer switch | Fa0/4 | HR Switch1 | Fa0/1 |
| Multilayer switch | Fa0/6 | IT Switch2 | Fa0/1 |
| Multilayer switch | Fa0/3 | Server-zone ASA | Gi1/1 |
| Server-zone ASA | Gi1/2 | Server access switch | Fa0/1 |

The end-user PCs and servers connect through Ethernet access ports. Endpoint interfaces are labeled `Fa0` in the screenshot. The physical port map describes the drawn connections, not their configured trunk/access mode or link state.

### Network design choices

- **External access:** The external access switch connects to the edge firewall, giving the layout a distinct external segment.
- **Centralized campus connectivity:** The multilayer switch acts as the common interconnection point for the internal departmental access switches.
- **Access-layer design:** Each department uses its own switch and star-shaped endpoint wiring. This makes the design easier to expand and organize.
- **Server isolation:** The server access switch and four server devices are positioned behind a separate firewall.
- **Centralized services:** The server zone contains dedicated DNS, DHCP, web, and email server icons.
- **Single-device dependency:** The first topology has a single central multilayer switch and one upstream router. A failure at a critical device or uplink could disconnect multiple departments; the second topology addresses this as a design objective.

---

## Topology 2: Redundant campus network

![Redundant Star College campus network](diagrams/redundant-campus-network.webp)

### Architecture

The second design expands the original campus into a redundant architecture. Instead of placing a single router and central switch between the campus and the upstream network, the diagram shows three routers, two perimeter ASA firewalls, two multilayer switches, and a dedicated server-zone ASA.

```text
                Cloud
                  |
           Upstream router
             /           \
       Edge router A   Edge router B
              \         /
         Two cross-connected perimeter ASAs
              /         \
         Core switch A   Core switch B
              |\         /|
              | \       / |
         Redundant department switch uplinks
                   |
           Campus LANs / server access area
```

This sketch illustrates the layered structure; the screenshot above is the more detailed physical connection reference.

### Device inventory

| Device category | Count shown |
| --- | ---: |
| Upstream cloud | 1 |
| Routers | 3 |
| ASA firewalls (two perimeter, one server-zone) | 3 |
| Multilayer switches | 2 |
| Access switches | 6 |
| PCs across five user LAN groups | 17 |
| Servers | 4 |

### LAN and server groups

| Group | End devices | Layout |
| --- | ---: | --- |
| Left-side external-side access LAN | 3 PCs | Access switch attached to left perimeter ASA |
| Right-side external-side access LAN | 3 PCs | Access switch attached to right perimeter ASA |
| Yellow four-PC departmental LAN | 4 PCs | Access switch with connections toward both core switches; screenshot label appears to read HM |
| HR | 3 PCs | Access switch with multiple core-side paths |
| IT | 4 PCs | Access switch with multiple core-side paths |
| Server zone | 4 servers | DNS, DHCP, WEB, FTP; access switch and server-zone ASA |

Unlike Topology 1, the server icons in this screenshot include an FTP server instead of the EMAIL server shown in the first design.

### Redundancy implemented in the layout

1. **Router layer:** The upstream router has two serial connections leading toward separate edge routers.
2. **Router-to-firewall layer:** The edge routers have cross-connections toward the perimeter firewalls.
3. **Firewall layer:** Two perimeter ASA devices provide more than one possible physical path through the boundary layer.
4. **Core layer:** Two multilayer switches form the central campus switching layer. Both perimeter firewalls have connections toward the core.
5. **Department access layer:** The HR, IT, and yellow departmental access switches have connections leading toward both multilayer switches, rather than relying on a single physical uplink.
6. **External user access:** Two separate external-side switches connect PC groups to the respective perimeter firewalls.
7. **Server network:** The server access zone includes a firewall-facing connection and a second pictured link toward the other multilayer switch.

### Why this improves the design

The architecture creates multiple physical options for traffic forwarding and reduces some of the single-device and single-link dependencies found in the first topology. A properly configured network could continue using an alternative path when a supported link or device becomes unavailable.

The extra connections alone do not guarantee failover or security:

- Routing or gateway redundancy must be configured appropriately.
- Switching loops must be controlled when redundant Layer 2 paths exist.
- Firewall routing and policies must be consistent with the intended trust boundaries.
- The additional server-side link should be reviewed to ensure that it cannot bypass the intended firewall policy.
- The single upstream cloud and upstream router remain potential single points of failure in the depicted design.

Specific protocols such as STP/RSTP, HSRP, EtherChannel, OSPF, EIGRP, or ASA failover are **not confirmed by the diagram**. They should only be documented as configured after verification in the .pkt file.

---

## Topology 3: Office and network management

![Principal's office, staff office, and network management topology](diagrams/office-and-management-network.webp)

### Architecture

The third design models a principal's office, a staff office, and a network-management segment interconnected using routers and serial WAN links. An ISP-facing cloud and a server are connected to the management-side router.

### Device inventory

| Device category | Count shown |
| --- | ---: |
| Routers | 4 |
| Wireless router | 1 |
| Staff access switch | 1 |
| Staff desktop PCs | 5 |
| Principal's laptop | 1 |
| Smartphone | 1 |
| Tablet | 1 |
| Server | 1 |
| ISP cloud | 1 |

### Principal's office

- A dedicated laptop (Laptop0) represents the principal's endpoint.
- The laptop connects by FastEthernet to an ISR4331 router (Router7).
- The LAN is labeled `20.0.0.0/8`.
- Router7 has a serial WAN connection toward the network-management area.
- The WAN link is labeled `10.10.12.0/24`.

This layout gives the principal's office its own routed segment.

### Staff office

- Five PCs (PC16, PC17, PC18, PC19, and PC20) connect to a central access switch through FastEthernet interfaces.
- An ISR4331 router (Router8) provides a routed connection from the staff LAN toward the management area.
- A WRT300N wireless router connects to the access switch.
- A smartphone and tablet are depicted as wireless clients.
- The office LAN toward Router8 is labeled `30.0.0.0/8`.
- Its serial connection toward the management router is labeled `10.10.13.0/24`.

The staff office combines a wired star LAN with a wireless access network.

### Network-management and ISP area

The management segment contains two interconnected routers. One management router receives the serial connections from the principal's office and staff office. The routers also have labeled loopback addresses. The other router connects toward an ISP cloud and a server.

- Two office-to-management serial WAN links converge at the management router.
- An inter-router serial network connects the two management-side routers.
- Loopback addresses are shown for the two management-side routers.
- A GigabitEthernet connection leads toward the ISP cloud.
- A separate GigabitEthernet connection leads toward Server6.

The labels illustrate a routed WAN and management-oriented design. The screenshot does not identify a particular network monitoring application, ISP routing protocol, or the service enabled on Server6.

### IP addressing plan shown in the diagram

| Network or address | Prefix | Purpose shown |
| --- | --- | --- |
| 20.0.0.0 | /8 | Principal's office LAN |
| 30.0.0.0 | /8 | Staff office LAN |
| 10.10.12.0 | /24 | Principal's office to management router serial link |
| 10.10.13.0 | /24 | Staff office to management router serial link |
| 140.1.1.0 | /24 | Serial link between management routers |
| 192.168.10.0 | /24 | ISP-facing connection |
| 192.168.1.0 | /24 | Management-side server connection |
| 1.1.1.1 | /30 | First labeled router loopback |
| 2.2.2.2 | /30 | Second labeled router loopback |

These are the labels visible in the supplied diagram; the individual host IPs, default gateways, and actual interface assignments require confirmation in the simulation. The public-range addresses in this academic lab should not be reused on a real private campus without an appropriate addressing plan.

---

## Network service design

The campus server zones demonstrate the placement of dedicated infrastructure and application servers.

| Service | Visible in | Intended function |
| --- | --- | --- |
| DNS (Domain Name System) | Topologies 1 and 2 | Resolve host or domain names to IP addresses |
| DHCP (Dynamic Host Configuration Protocol) | Topologies 1 and 2 | Distribute host network configuration, such as IP addresses, subnet masks, gateways, and DNS information |
| WEB | Topologies 1 and 2 | Host a web application or website for authorized users |
| EMAIL | Topology 1 | Represent email communication services |
| FTP | Topology 2 | Represent file transfer services |
| Server6 (service unspecified) | Topology 3 | A server endpoint connected to the management/ISP-side router |

Server icons and labels establish the design intent, not whether services are enabled or functioning. DHCP pools, DNS records, HTTP pages, mail accounts, and FTP accounts should be documented from the server configuration screens when confirmed.

## Security and resilience

### Security architecture

- The first topology separates internal departments, external users, and the server zone using device placement and designated LAN areas.
- ASA 5506-X firewalls are placed at key boundaries to represent controlled communication between network areas.
- The second topology creates additional perimeter and core paths while keeping a server-zone firewall in the design.
- The third topology includes dedicated office networks and a separate management/ISP-facing connection.

The firewall placement represents planned trust boundaries. It does not independently demonstrate ACLs, security levels, NAT, authentication, VLAN isolation, encryption, or an enforced DMZ policy.

### Network availability and scalability

- Departmental access switches can accommodate additional endpoint connections subject to port capacity and configuration.
- The redundant topology expands the router, firewall, and core-switch layers.
- Additional uplinks illustrate alternative paths if redundant forwarding is properly configured.
- Separate network areas simplify documentation, troubleshooting, and management.
- Different endpoint types illustrate a mixture of wired and wireless access.

## Tools, devices and networking concepts

| Technology/device | Role in this project |
| --- | --- |
| Cisco Packet Tracer | Network simulation and topology design |
| Cisco ISR4331 routers | Routing and upstream/WAN connectivity |
| Cisco 2960 access switches | Connect departmental desktops and server devices |
| Cisco 3560 multilayer switches | Central interconnection and potential Layer 3 switching |
| Cisco ASA 5506-X | Firewall placement at network boundaries |
| WRT300N wireless router | Wireless connectivity for staff mobile devices |
| Cloud-PT | Represents an upstream or ISP-facing network |
| FastEthernet / GigabitEthernet | Ethernet connections between endpoints and network devices |
| Serial links | Routed WAN connections in the redundant and office networks |
| Loopback interfaces | Labeled logical addresses in the management-router design |
| Star topology | Endpoint LAN layout centered around a switch |
| Hybrid / hierarchical topology | Combined campus design across LAN, core, edge, and WAN layers |
| Redundant network paths | Multiple physical router/core/access connections |
| Network segmentation | Separation of departmental, external, server, and office areas in the design |

This project demonstrates topology planning, device selection, interface wiring, departmental organization, routing-oriented network design, infrastructure service planning, firewall placement, and network availability considerations.

## How to open the project

1. Install Cisco Packet Tracer on your computer.
2. Download [the original Assignment 3 simulation (.pkt)](simulation/assignment-3.pkt) from the repository.
3. Open the file in Packet Tracer using **File → Open**.
4. Review the logical workspace, device labels, physical connections, and interface configurations.
5. Use the device CLI, Config tabs, and server Services tabs to inspect or test the implementation.
6. Compare what is configured in the simulator against the three included screenshots.

The .pkt is the original submitted file (Assignment-3(2).pkt), with a repository-friendly filename.

## Testing and verification

This checklist records what should be tested in Packet Tracer. It is intentionally not a claim that all tests have already passed.

| Test | Suggested method | Status |
| --- | --- | --- |
| End-device link status | Inspect interface indicators and switch port status | Not verified |
| Same-LAN connectivity | Ping another authorized host inside the same LAN | Not verified |
| Inter-department connectivity | Check intended routing and ping authorized destinations | Not verified |
| External access restrictions | Test traffic according to the intended policy | Not verified |
| Server-zone access | Test approved DNS, DHCP, and application-service communication | Not verified |
| Addressing | Inspect PC IP configuration, subnet masks and default gateways | Not verified |
| DHCP | Request an address and verify address assignment and options | Not verified |
| DNS | Resolve a configured name using a client | Not verified |
| Web service | Open the configured server URL in a simulated PC browser | Not verified |
| Email/FTP | Test the service where configured in the corresponding design | Not verified |
| Office WAN routing | Inspect routing tables and test authorized office-management paths | Not verified |
| Wireless access | Check association and IP settings on smartphone/tablet | Not verified |
| Fault tolerance | In a copy of the lab, disconnect one redundant path and test recovery | Not verified |

### Example inspection commands

The following are examples to use on the relevant Cisco devices. They are **verification commands**, not a record of commands already entered or configurations already applied.

On supported routers and multilayer switches:

```text
show ip interface brief
show ip route
show running-config
```

On supported campus switches:

```text
show interfaces status
show vlan brief
show interfaces trunk
show spanning-tree
```

On supported ASA firewalls:

```text
show interface ip brief
show route
show access-list
show nat
```

On simulated endpoints:

```text
ipconfig
ping <destination-ip>
tracert <destination-ip>
```

Actual command availability depends on the simulated device and Packet Tracer version. Some link indicators in the supplied campus screenshots are red; interface status, routing, and connectivity should be checked rather than inferring that every path was operational at the time of capture.

### Configuration details to add when confirmed

- [ ] Actual VLAN IDs, names, access ports, trunks, and inter-VLAN routing method
- [ ] Complete subnet and host addressing tables for Finance, HR, IT, external, and server networks
- [ ] Routing protocol(s), static routes or default routes, and routing-table outputs
- [ ] ASA interfaces, security levels, access-control rules, NAT, and firewall testing
- [ ] DHCP scope(s), DNS records, and application server settings
- [ ] Wireless SSID and authentication method (never publish the password)
- [ ] Redundancy protocol and failover test results
- [ ] Screenshots of successful tests and final interface status

Do not publish real passwords, secrets, identifying account details, or private configuration information in a public repository.

## Repository structure

```text
star-college-network-design/
├── README.md
├── diagrams/
│   ├── segmented-campus-network.webp
│   ├── redundant-campus-network.webp
│   └── office-and-management-network.webp
└── simulation/
    └── assignment-3.pkt
```

## Conclusion

This Star College project brings together three complementary network design perspectives: a segmented campus LAN, a redundant campus topology, and a routed office/management network with wired and wireless connectivity. It illustrates how departmental access networks, core switching, routers, firewalls, server services, and WAN links can be arranged in a structured college network. The attached Packet Tracer simulation and topology diagrams provide the foundation for examining, validating, and extending the design.
