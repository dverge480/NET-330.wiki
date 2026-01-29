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
