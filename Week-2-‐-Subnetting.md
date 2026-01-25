### Lab


Add the 100 FacStaff and 110 Student VLANs to all Edge Switch's VLAN Database



east-ew-01>enable
east-ew-01#configure terminal
east-ew-01 (config) #vlan 100
east-ew-01 (config-vlan)# name FacStaff
east-ew-01 (config-vlan)# vlan 110
east-ew-01 (config-vlan)# name Student


Add the 130 StuLab1 VLAN just to the East-02 Switch VLAN Database



east-esw-02>enable
east-ew-01#configure terminal
east-esw-02 (config)# vlan 130
east-esw-02 (config-vlan)# name StuLab1