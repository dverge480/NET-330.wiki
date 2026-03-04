image
Configuring Static NAT
I have a web server connected to Router 1 in the starting packet tracer file. The web server is using the Private IP address of 10.0.0.2.

The goal is to "masquerade" the source IP. I want to use a static "mapping" of 50.0.0.1 as this server's public IP address.
The Task is to configure NAT on Router 1 to translate to the web server's local IP of 10.0.0.2 to a public address of 50.0.0.1.
Configure interfaces on Router 1 (R1)
```text
enable
configure terminal
hostname R1
interface fastethernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
exit
```


Configure Interfaces on Router 0 (R0)

```text
enable
configure terminal
hostname R0
interface fastethernet 0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
clock rate 64000
bandwidth 64
no shutdown
exit
```


Configure Routing on both routers

```text
Router 1:

ip route 30.0.0.0 255.0.0.0 20.0.0.1
Router 0:

ip route 50.0.0.0 255.0.0.0 20.0.0.2

```
From the PC's, test connectivity by pinging the router address of 20.0.0.1 and 30.0.0.1

There is no direct route to 10.0.0.2 from the 30.0.0.0/8 network. So the PCs cannot reach it - test with ping and it should fail.

Configure Static NAT on Router 1
Define "Inside" and "Outside" on your NAT interfaces:

interface fastEthernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit
Create the Static Rule:

ip nat inside source static 10.0.0.2 50.0.0.1
Should now be able to ping the web server using it's NAT address of 50.0.0.1 and open up the web page of 50.0.0.1 on the PC's.