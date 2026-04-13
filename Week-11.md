Goal: Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL

Rr is a typo - should be R2
PC3 (192.168.11.10) should not be able to ping PC5 (192.168.30.10
PC1 should be able to ping PC5
Standard ACL Commands
On Router 3:

enable
configure t

ip access-list standard STND-1
deny 192.168.11.0 0.0.0.255
permit any
exit
interface serial 0/0/0
ip access-group STND-1 in

exit
exit
copy run start
Important

Remember that access-control lists use the [wildcard mask](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab#determining-the-wildcard-mask)

Successful Ping Test
image

Router 3 is now blocking traffic inbound from 192.168.11.0/24
Configuring an Extended ACL
image

Goal: Block network 192.168.10.0/24 from reaching the Internet.

On Router 2 serial 0/0/0, use an Extended ACL to prevent outbound packets from 192.168.10.0/24 from reaching the ISP address 200.200.200.1
PC1 should not be able to ping 200.200.200.1
PC1 should be able to ping everything else
Extended ACL Commands
On Router 2:

enable
configure t

ip access-list extended EXTEND-1
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
exit
interface serial 0/0/0
ip access-group EXTEND-1 out

exit
exit
copy run start
Successful Ping Test
image

Bonus Activities: Extended Access Lists
Configure the network to deny all access from the ISP to the File Server (192.168.20.210). Allow access from any other device.
Router 1:

enable
configure t

ip access-list extended FILE-1
deny ip 200.200.200.0 0.0.0.3 host 192.168.20.210
permit ip any any
exit
interface serial 0/2/0
ip access-group FILE-1 in

exit
exit
copy run start
Configure only Web access to the Web Server (192.168.20.201)
Router 1:

enable
configure t

ip access-list extended Web-1
permit tcp any host 192.168.20.201 eq www
exit
interface FastEthernet 0/0
ip access-group Web-1 out

exit
exit
copy run start