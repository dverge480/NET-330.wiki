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
