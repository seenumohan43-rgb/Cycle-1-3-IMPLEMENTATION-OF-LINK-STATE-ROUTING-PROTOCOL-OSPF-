# Cycle-1-3-IMPLEMENTATION-OF-LINK-STATE-ROUTING-PROTOCOL-OSPF-
# 🧪 IMPLEMENTATION OF LINK STATE ROUTING PROTOCOL (OSPF)

## 🎯 AIM
To connect computers in multiple networks using Open Shortest Path First (OSPF) Routing Protocol and to verify the connectivity between computers.

---

## 🛠️ EQUIPMENTS REQUIRED

| S.No | Name                 | Quantity |
|------|----------------------|----------|
| 1    | Desktop Computer     | 4        |
| 2    | Cisco 1800 Router    | 2        |
| 3    | DCE-DTE Cable        | 1        |
| 4    | Cisco 2900 Switch    | 2        |
| 5    | CAT 6 Patch Cable    | 6        |
| 6    | Console Cable        | 2        |

---

## 🌐 IP ASSIGNMENT

| Name                     | IP Address     | Subnet Mask     | Network      | Class | Gateway        |
|--------------------------|----------------|-----------------|--------------|-------|----------------|
| PC0                      | 192.168.0.1    | 255.255.255.0   | 192.168.0.0  | C     | 192.168.0.200  |
| PC1                      | 192.168.0.2    | 255.255.255.0   | 192.168.0.0  | C     | 192.168.0.200  |
| PC2                      | 192.168.2.1    | 255.255.255.0   | 192.168.2.0  | C     | 192.168.1.200  |
| PC3                      | 192.168.2.2    | 255.255.255.0   | 192.168.2.0  | C     | 192.168.1.200  |
| Router0 FastEthernet0/0  | 192.168.0.200  | 255.255.255.0   | 192.168.0.0  | C     | —              |
| Router0 Serial2/0        | 192.168.1.1    | 255.255.255.0   | 192.168.1.0  | C     | —              |
| Router1 FastEthernet0/0  | 192.168.2.200  | 255.255.255.0   | 192.168.2.0  | C     | —              |
| Router1 Serial2/0        | 192.168.1.2    | 255.255.255.0   | 192.168.1.0  | C     | —              |

---

## 🗺️ NETWORK DIAGRAM
*(Insert diagram or screenshot from Packet Tracer)*

---
<img width="955" height="1018" alt="image" src="https://github.com/user-attachments/assets/d2333822-1f27-4be2-98ef-80f037bdce26" />


## 🧭 PROCEDURE

1. Open Cisco Packet Tracer software.  
2. Drag two 2900 switches, two Cisco 1800 routers, and four PC terminals into the workspace.  
3. Connect all devices using CAT 6 patch cables as per the network diagram.  
4. Configure IP addresses and gateways for all PCs.  
5. Configure Delhi router IP address, save configuration, and restart.  
6. Configure Chennai router IP address, save configuration, and restart.  
7. Check connectivity between computers in the same network.  
8. Configure OSPF on Delhi router, save configuration, and restart.  
9. Configure OSPF on Chennai router, save configuration, and restart.  
10. Verify connectivity between PCs in different networks using the `ping` command.  
11. Check routing tables using `show ip route` on both routers.


## 🔧 ROUTER CONFIGURATION

### Router0 (Delhi)

```bash
Router> enable
Router# configure terminal
