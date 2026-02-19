Design the Network
Create Border/Distribution, Core, and Edge boundaries:

Use the line feature in Packet Tracer
Note: we will be using 1 Distribution area in this lab for simplicity, and the single Distribution Switch/Router is also the Border Router
Edge:

North Wing switch, South Wing switch, and Counseling Center switch (South Wing)
Use 2960's switches
Core:

North-Core, South-Core, and Data-Center-Core switches
Use 2960's switches
Add 2 servers to the core - one will be for DNS and one for DHCP
Border/Distribution:

Hospital Router (Use 3560 Multilayer Switch)
image

Configure the Network
Configure Hospital Router
Add VLANs to router:

enable
configure terminal
vlan 100
name Clinic

vlan 200
name Visitor

vlan 300
name Office

vlan 400
name Counseling
Enable Routing:

enable
configure terminal
ip routing
interface vlan 100
ip address 10.14.0.1 255.255.254.0
exit

ip routing
interface vlan 200
ip address 10.14.2.1 255.255.254.0
exit

ip routing
interface vlan 300
ip address 10.14.4.1 255.255.254.0
exit

ip routing
interface vlan 1
ip address 10.14.6.1 255.255.255.0
no shutdown
exit

ip routing
interface vlan 400
ip address 10.14.7.1 255.255.255.0
exit

Configure trunk ports to connect to core switches

interface range FastEthernet 0/1-3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 400
Save configuration to startup

exit
copy running-config startup-config
Configure North-Core Switch (can copy to South Later)
Add VLANS

enable
configure terminal
vlan 100
name Clinic

vlan 200
name Visitor

vlan 300
name Office

vlan 400
name Counseling
Configure trunk ports to connect router and edge switch

enable
configure terminal
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 400
Configure North Wing Edge Switch (can copy to South and Counseling later)
Add VLANS

enable
configure terminal
vlan 100
name Clinic

vlan 200
name Visitor

vlan 300
name Office

vlan 400
name Counseling
Steps:

Assign 6 ports to Clinic
Assign 4 ports to Visitor
Assign 6 ports to Office
No specification for Counseling and Default
enable
configure terminal
interface range FastEthernet0/2-7
switchport access vlan 100
exit

interface range FastEthernet0/8-11
switchport access vlan 200
exit

FastEthernet0/12-17
switchport access vlan 300
exit

FastEthernet0/18-20
switchport access vlan 400
exit

FastEthernet0/21-23
switchport access vlan 1
exit
Configure trunk port to connect core switch

enable
configure terminal
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 400
Configure Data-Center-Core switch
Only uses VLAN 1 (so minimal config required) Connect Data-Center-Core to Router (Trunk not required on either side)

Add VLANS

enable
configure terminal
vlan 100
name Clinic

vlan 200
name Visitor

vlan 300
name Office

vlan 400
name Counseling
Configure DHCP Server
[Previous Documentation](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/DHCP-Server-in-Packet-Tracer)

Steps:

Assign DHCP server proper address
Create DHCP pools for the client VLANs
Remember to turn DHCP Service "On" in the PT services window
Connect server to Data Center Core switch
To get DHCP working - don't forget "Helper"
On Data Center Core Switch:

interface range FastEthernet0/2-4
switchport access vlan 100
Rename the server to DHCP-01

Go to the Services tab and enable DHCP
Services > DHCP > Service > "On"
Change the Start Address of serverPool to 100 in the last octet
serverPool is the Default Pool and cannot be removed.
I will use this pool for VLAN 1 Default/Admin.
Warning

Since the DHCP server is attached to a switch, it needs a default gateway and server IP address assigned to it.

Note

Server IP address from your default VLAN: 10.14.6.2/24 | Gateway 10.14.6.1/24

Warning

Make sure that the connection between the Data-Center-Core and the DHCP server is a trunk connection

DHCP VLAN Pools VLAN pools allow the DHCP to automatically assign IPs to machines according to their VLAN.

Create a Pool for each of the VLANS (besides VLAN 1)

Default gateway is the router address for that VLAN
Leave DNS at 0.0.0.0
Start IP address -the first IP that you want to assign
Subnet Mask for that VLAN- get this correct!
Maximum Users - set this close to the requirements in your Subnet Table
TFTP leave at 0.0.0.0


