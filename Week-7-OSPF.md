Configuring OSPF in Packet Tracer
Configure OSPF on all the routers

Create OSPF instance:

router ospf [instance_number]  # I will use 1
Tell it to advertise on Area 0 all its (the router you are on) directly connected networks -- this means that each port with a network needs to be advertised.

network [network_address] [wildcard_mask] area 0
Determining the wildcard mask
{487D5172-E742-47FD-AF5A-A2D50100FEB6}

A wildcard mask is a mask of bits that indicates which parts of an IP address are available for examination. Wildcard masks are the inverse of subnet masks. While a subnet mask has contiguous 1s followed by 0s, a wildcard mask has contiguous 0s followed by 1s.

Commands on Each Router for OSPF
# Border Router
router ospf 1
network 10.9.1.0 0.0.0.7 area 0
# Data Center Router
router ospf 1
network 10.9.1.0 0.0.0.7 area 0
network 10.9.1.32 0.0.0.3 area 0
network 10.9.1.20 0.0.0.3 area 0
# West Router
router ospf 1
network 10.9.1.32 0.0.0.3 area 0
network 10.9.40.0 0.0.0.255 area 0
# East Router
router ospf 1
network 10.9.1.20 0.0.0.3 area 0
network 10.9.20.0 0.0.0.255 area 0
Deliverable Screenshots
Successful ping of East and West PC:
{DC63C0CD-A90A-4823-B796-83DDBD609F16}

Output of "sh ip route" on Data Center Router:
{26557113-AB63-466B-B5C1-88DBC6C30495}

Output of "sh ip route" on East Router:
{1008A7C8-6A8B-411B-B6D8-6300785165F5}

Output of "sh ip route" on West Router:
{ECDDEF2F-9B70-47A3-8E93-B8338BD04C37}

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
[NAT Champlain Example Lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/NAT-Champlain-Example-Lab)
[NAT Configuration PAT](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/NAT-Configuration---PAT)
[NAT Configuration Static NAT](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/NAT-Configuration---Static-NAT)
[OSPF Authentication PT Lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-Authentication-PT-Lab)
[OSPF Notes](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-Notes)
[OSPF PT Lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab)
[Lab Introduction](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab#lab-introduction)
[IP Address Table](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab#ip-address-table)
[Configuring OSPF in Packet Tracer](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab#configuring-ospf-in-packet-tracer)
[Determining the wildcard mask](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab#determining-the-wildcard-mask)
[Commands on Each Router for OSPF](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab#commands-on-each-router-for-ospf)
[Deliverable Screenshots](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab#deliverable-screenshots)
[Packet Tracer Review Lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Packet-Tracer-Review-Lab)
Clone this wiki locally
https://github.com/savannahc502/SavC-TechJournal-NET330.wiki.git
Footer
© 2026 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Community](https://github.community/)
[Docs](https://docs.github.com/)
[Contact](https://support.github.com/?tags=dotcom-footer)
Manage cookies
Do not share my personal information