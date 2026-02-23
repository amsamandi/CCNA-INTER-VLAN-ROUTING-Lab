# Inter-VLAN Routing Lab – CCNA

## Overview

This lab demonstrates Inter-VLAN Routing using Router-on-a-Stick to enable communication between multiple VLANs.

Built using Cisco Packet Tracer.

---

## VLANs and Networks

| VLAN | Name  | Network         |
| ---- | ----- | --------------- |
| 10   | SALES | 192.168.10.0/24 |
| 20   | HR    | 192.168.20.0/24 |
| 30   | IT    | 192.168.30.0/24 |

---

## Key Configurations

Router subinterfaces:

```
interface g0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0

interface g0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0

interface g0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
```

---

## Verification

* show vlan brief
* show interfaces trunk
* show ip route
* ping between VLANs

Successful ping confirms Inter-VLAN Routing.

---

## Skills Demonstrated

* VLAN configuration
* Trunking
* Inter-VLAN Routing
* Network troubleshooting

---

## Author

Amir Samandi
CCNA Certified
