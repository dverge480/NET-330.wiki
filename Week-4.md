# Tech Journal  
## West Network VLAN & Inter-VLAN Routing Configuration

---

### Objective
The objective of this lab was to configure the **West network only**, consisting of **North-West and South-West access switches** connected to a **multilayer switch (MLS)**. The goal was to implement VLAN segmentation for **West Clinic** and **West Admin**, enable **inter-VLAN routing**, and verify end-to-end connectivity between hosts.

---

### Network Design (West Only)

| VLAN Name | VLAN ID | Network | Default Gateway |
|----------|--------|---------|----------------|
| West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 |
| West Admin | 110 | 192.168.11.0/24 | 192.168.11.1 |

- **West-MLS** acts as the Layer 3 device  
- **North-West-Wing-SW** and **South-West-Wing-SW** act as Layer 2 access switches  
- Trunk links connect the MLS to each edge switch  
- End devices connect only to access ports  

---

### Multilayer Switch Configuration (West-MLS)

#### Enable Routing and Set Hostname

enable
configure terminal
hostname West-MLS
ip routing


#### Configure VLAN Interfaces (SVIs)

interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface vlan 110
 ip address 192.168.11.1 255.255.255.0
 no shutdown
exit





