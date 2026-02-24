# 📂 CCNA VLAN, Router-on-a-Stick, DHCP & ACL Lab

## 📝 Description
Projet CCNA avancé : configuration VLANs, Inter-VLAN Routing (Router-on-a-Stick), DHCP et ACL.
Ce lab simule un environnement d’entreprise avec segmentation réseau, routage inter-VLAN, distribution automatique d’IP et contrôle d’accès.

### Objectifs :
- Créer plusieurs VLANs (Admin, Sales, IT)
- Assigner correctement les ports
- Configurer Router-on-a-Stick pour Inter-VLAN Routing
- Distribuer automatiquement les IP via DHCP
- Restreindre le trafic entre VLANs avec ACL extended
- ---

## 🏢 Topologie
- VLAN 10 → Admin
- VLAN 20 → Sales
- VLAN 30 → IT

---

## 🔹 VLAN Configuration

```bash
vlan 10
name ADMIN
vlan 20
name SALES
vlan 30
name IT
```

## 🔹 Router-on-a-Stick

```bash
interface g0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
no shutdown

interface g0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
no shutdown

interface g0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
no shutdown
```

## 🔹 DHCP Configuration

```bash
ip dhcp excluded-address 192.168.10.1
ip dhcp pool VLAN10
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1

ip dhcp excluded-address 192.168.20.1
ip dhcp pool VLAN20
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1

ip dhcp excluded-address 192.168.30.1
ip dhcp pool VLAN30
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
```

## 🔹 ACL Configuration

```bash
access-list 120 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
access-list 120 permit ip any any
interface g0/0.20
ip access-group 120 in
```

## 📸 Captures d’écran
### 1️⃣ Topologie réseau
![Topologie réseau](topologie.png)

### 2️⃣ Configuration switch
![VLAN Switch](vlan_topology.png)
![TRUNK Switch](trunk_interfaces.png)

### 3️⃣ Configuration Routeur
![Router Config](router_interfaces.png)
![Router ARP](router_arp.png)
![DHCP Config](dhcp_config.png)
![ACL Config](acl_config.png)


## 💾 Fichiers inclus
- `VLAN, Router-on-a-Stick, DHCP & ACL Lab.pkt` (Packet Tracer)

