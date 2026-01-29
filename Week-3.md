### Lab

We will be adding a server directly to the East-Core-Switch on the Mgmt VLAN (vlan 1). Using the "End Devices" objects, drag a Generic Server (3rd from left) to the left of the East Core Switch

Server an IP address from your Mgmt VLAN: 10.9.10.2/24
Gateway 10.9.10.1/24


### Assign VLAN Ports

east-csw-01>enable
east-csw-01#configure terminal
east-csw-01 (config)#interface FastEthernet0/3
east-csw-01 (config-if)#switchport access vlan 1

### Assign IP Addresses to VLANs

east-csw-01>enable
east-csw-01#configure terminal
east-csw-01 (config)#ip routing
east-csw-01 (config)#interface vlan 1 
east-csw-01 (config-if)#ip address 10.9.10.1 255.255.255.0 
east-csw-01 (config-if)#no shutdown
east-csw-01 (config-if)#exit


### Results
Connect your server (F0) to East Core on F0/3. You should be able to ping from your server to the router and other IP's on the network.

<img width="584" height="172" alt="{40384D6D-A4AF-473A-BED0-F0463D468793}" src="https://github.com/user-attachments/assets/19c0ff8e-f2fd-4cc1-a58f-b80fa12cdb24" />



### Configure the DHCP Server & ServerPool

<img width="538" height="571" alt="{13DD0E45-91C7-4E40-BAD7-C0952BEA3072}" src="https://github.com/user-attachments/assets/243e2b3f-456a-470f-8d16-a339bd4499da" />


East-Core-Switch is the router for the VLANs. DHCP requests are broadcasts and cannot cross a router without help. To get DHCP broadcasts from the user VLANs (100, 110, 130, 140), the router needs to be told to forward them to the DHCP server. This is done with the "ip helper-address" vlan interface configuration.

On East-Core-Switch:

configure terminal
interface vlan 100
ip helper-address 10.9.10.2 
IP address of DHCP server
Repeat for all USER VLANs


