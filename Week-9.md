Most configurations were completed before the lab was given. I had to complete routing and VLAN setup, including OSPF tables.

BTV Router

enable
configure t
hostname btv-router
interface FastEthernet 0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
interface Serial 0/1/0
ip address 172.16.0.1 255.255.255.252
no shutdown

router ospf 1
default-information originate
network 172.16.10.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
MTL Router:

enable
configure t
hostname mtl-router
interface FastEthernet 0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
interface Serial 0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown

exit
router ospf 1
network 172.16.20.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
BTV Multilayer Switch:

enable
configure t
hostname btv-multilayer-switch
ip routing
interface vlan 1
no shutdown
interface vlan 5
no shutdown
ip address 172.16.5.1 255.255.255.0
interface vlan 6
no shutdown
ip address 172.16.6.1 255.255.255.0
interface vlan 10
no shutdown
ip address 172.16.10.2 255.255.255.0

interface range FastEthernet 0/2
switchport acess vlan 5
interface range FastEthernet 0.6
switchport access vlan 6
interface range FastEthernet 0/1
switchport access vlan 10

router ospf 10
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0
Pages 19
Find a page or section…
[Home](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki)
[Build a Network Challenge](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Build-a-Network-Challenge)
[Lab Introduction](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Build-a-Network-Challenge#lab-introduction)
[Starting File Diagram](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Build-a-Network-Challenge#starting-file-diagram)
[Configurations](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Build-a-Network-Challenge#configurations)
[Build a Network Challenge: Adding BGP](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Build-a-Network-Challenge:-Adding-BGP)
[Cisco Access List Assignment in PT](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Cisco-Access-List-Assignment-in-PT)
[DHCP Server in Packet Tracer](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/DHCP-Server-in-Packet-Tracer)
[HP Load Balancing with VMs](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/HP-Load-Balancing-with-VMs)
[IPSEC in PT](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/IPSEC-in-PT)
[IPv6 Application in PT](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/IPv6-Application-in-PT)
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