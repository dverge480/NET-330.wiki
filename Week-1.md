### Hardware Lab

**Make sure to test the functionality of equipment

Cisco 1841 Router

2960 Switches (may be substituted with small Netgear switches)

Laptop and Server (Foster Workstations)

Kali Linux Bootable USB Thumbdrives

Ethernet Cables

USB Console Cable (light blue)

PuTTY (terminal emulator)


### Guide

Foster | 192.168.3.0 /24

Skiff | 192.168.1.0 /24


#### Step 1: Connect Console Cable

Plug the USB end of the console cable into the workstation.

Plug the light blue console connector into the Console port on the router.

Power on the router.

#### Step 2: Identify COM Port

Open Device Manager on the workstation.

Expand Ports (COM & LPT).

Note the assigned COM port number.

#### Step 3: Configure PuTTY

Open PuTTY.

Under Connection → Serial, enter:

Serial Line: COM port from Device Manager

Speed (Bits per second): 9600

Data bits: 8

Parity: None

Stop bits: 1

Flow control: None

Under Session:

Select Serial

Verify the correct COM port

Click Open.

Press Enter to access the router CLI.


#### Step 4: Assign IP Addresses to Router Interfaces

From the router CLI:

enable
configure terminal


Assign IP addresses to FastEthernet interfaces:

interface FastEthernet0/0
ip address 192.168.3.1 255.255.255.0
no shutdown
exit

interface FastEthernet0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

Booting Kali Linux on Workstations
####Step 5: Boot to Kali Linux

Insert the Kali Linux USB thumbdrive into a powered-off workstation.

Power on the workstation and press F10 during the splash screen.

From the Boot Menu, select UEFI Vendor Product Code 2.

Choose Live System (amd64).

Log in if prompted:

Username: kali

Password: kali

End Device Configuration
#### Step 6: Configure Laptop IP (Foster Network)

Example:

IP Address: 192.168.3.10

Subnet Mask: 255.255.255.0

Default Gateway: 192.168.3.1

#### Step 7: Configure Server IP (Skiff Network)

Example:

IP Address: 192.168.1.10

Subnet Mask: 255.255.255.0

Default Gateway: 192.168.1.1

Connectivity Testing
#### Step 8: Ping Test

From the Laptop, open a terminal and ping the server:

ping 192.168.1.10


Verify successful replies.

Take a screenshot showing successful ping results.

Saving Router Configuration
#### Step 9: Save Configuration to NVRAM

Return to Real-Time mode.

From the router Config Tab, select Save NVRAM
(or from CLI:)

copy running-config startup-config

#### Step 10: Power Cycle Router

Power off the router using the power button.

Power the router back on.

Verify interface IP addresses are still configured:

show ip interface brief
