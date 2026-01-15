### Hardware Lab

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

