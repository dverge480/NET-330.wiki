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

Add the 140 StuLab2 VLAN just to the West-02 Switch VLAN Database

west-esw-02>enable 
west-esw-02#configure terminal 
west-esw-02 (config)# vlan 140 
west-esw-02 (config-vlan)# name StuLab2 


All edge switches assigned VLAN 100 (FacStaff) on ports 4-12
All edge switches assigned VLAN 110 (Student) on ports 13-20
East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24


east-esw-02>enable 
east-ew-01#configure terminal 
east-esw-02 (config)# interface range FastEthernet0/4-12 
east-esw-02 (config-if-range)# switchport access vlan 100 
east-esw-02 (config-if-range)# exit 
east-esw-02 (config)# interface range FastEthernet0/13-20 
east-esw-02 (config-if-range)# switchport access vlan 110 
east-esw-02 (config-if-range)# exit 
east-esw-02 (config)# interface range FastEthernet0/21-24 
east-esw-02 (config-if-range)# switchport access vlan 130 
east-esw-02 (config-if-range)# exit 

