# Cycle-1-3-IMPLEMENTATION-OF-LINK-STATE-ROUTING-PROTOCOL-OSPF-
## 🔧 ROUTER CONFIGURATION

### Router0 (Delhi)

```bash
Router> enable
Router# configure terminal
Router(config)# interface FastEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface Serial2/0
Router(config-if)# ip address 192.168.2.1 255.255.255.0
Router(config-if)# clock rate 64000
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# router ospf 1
Router(config-router)# router-id 1.1.1.1
Router(config-router)# network 192.168.1.0 0.0.0.255 area 0
Router(config-router)# network 192.168.2.0 0.0.0.255 area 0
Router(config-router)# exit
Router# write memory
```
### Router1 (Chennai)
```bash
Router> enable
Router# configure terminal
Router(config)# interface FastEthernet0/0
Router(config-if)# ip address 192.168.3.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface Serial2/0
Router(config-if)# ip address 192.168.2.2 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# router ospf 1
Router(config-router)# router-id 2.2.2.2
Router(config-router)# network 192.168.3.0 0.0.0.255 area 0
Router(config-router)# network 192.168.2.0 0.0.0.255 area 0
Router(config-router)# exit
Router# write memory
```
## 🔍 VERIFICATION
Check OSPF Neighbors
```bash
Router0# show ip ospf neighbor
```
Check Routing Table
```bash
Router0# show ip route
Router1# show ip route
```
## 📤 OUTPUT
---
<img width="952" height="1012" alt="image" src="https://github.com/user-attachments/assets/30d5babc-9966-4141-a313-d7d80577976a" />
<img width="950" height="1013" alt="image" src="https://github.com/user-attachments/assets/e467bb5a-9015-4c4e-b222-d88504e93a28" />




## 📝 RESULT
Thus, the computers in multiple networks using Open Shortest Path First (OSPF) Routing Protocol are successfully connected and the connectivity between them is verified.
