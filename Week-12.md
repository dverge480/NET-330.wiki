Some requirements for the lab:

2620:E4:C000::/64 assigned prefix to Champlain College
2001:1890:139D::/64 assigned prefix to Middlebury College
1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.
Configurations
Champlain College Router:

enable
config t
ipv6 general-prefix champ-pre 2620:E4:C000::/64
interface FastEthernet 0/1
no shutdown
ipv6 address 2620:E4:C000::1/64
ipv6 unicast-routing
interface FastEthernet 0/1
ipv6 rip process1 enable
interface FastEthernet 0/0
ipv6 address autoconfig
no shutdown
ipv6 rip process1 enable
Middlebury Router:

enable
config t
ipv6 general-prefix mid-pre 2001:1890:139D::/64
interface FastEthernet 0/1
no shutdown
ipv6 address 2001:1890:139D::1/64
ipv6 unicast-routing
interface FastEthernet 0/1
ipv6 rip process1 enable
interface FastEthernet 0/0
ipv6 address autoconfig
no shutdown
ipv6 rip process1 enable
VTEL ISP Router:

enable
config t
ipv6 general-prefix vtel-pre 1800:2200:185::/64
interface FastEthernet 0/0
no shutdown
ipv6 address 1800:2200:185::/64 eui-64
ipv6 unicast-routing
interface FastEthernet 0/0
ipv6 rip process1 enable
# Exit config mode and run show ipv6 interface brief
Finally, make sure to go to Desktop-IP configuration and click Auto-Config under IPv6 for both the Champlain & Middlebury Hosts.

IPv6 Route
Output from "show ipv6 route" command on all 3 routers

image

image

image

Successful ping on IPv6 Addresses

image

Pages 19
Find a page or section…
[Home](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki)
[Build a Network Challenge](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Build-a-Network-Challenge)
[Build a Network Challenge: Adding BGP](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Build-a-Network-Challenge:-Adding-BGP)
[Cisco Access List Assignment in PT](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Cisco-Access-List-Assignment-in-PT)
[DHCP Server in Packet Tracer](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/DHCP-Server-in-Packet-Tracer)
[HP Load Balancing with VMs](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/HP-Load-Balancing-with-VMs)
[IPSEC in PT](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/IPSEC-in-PT)
[IPv6 Application in PT](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/IPv6-Application-in-PT)
[Lab Goal](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/IPv6-Application-in-PT#lab-goal)
[Lab Diagram](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/IPv6-Application-in-PT#lab-diagram)
[Configurations](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/IPv6-Application-in-PT#configurations)
[IPv6 Route](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/IPv6-Application-in-PT#ipv6-route)
[NAT Champlain Example Lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/NAT-Champlain-Example-Lab)
[NAT Configuration PAT](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/NAT-Configuration---PAT)
[NAT Configuration Static NAT](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/NAT-Configuration---Static-NAT)
[OSPF Authentication PT Lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-Authentication-PT-Lab)
[OSPF Notes](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-Notes)
[OSPF PT Lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab)
[Packet Tracer Review Lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Packet-Tracer-Review-Lab)
Clone this wiki locally
https://github.com/savannahc502/SavC-TechJournal-NET330.wiki.git
Footer