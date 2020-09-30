In order to configure a static NAT, you will need to run the following commands:
* (config)#interface ___
* (config-if)#ip nat inside
* (config-if)#exit
* (config)#interface serial 0/0/0
* (config-if)#ip nat outside
* (config-if)#exit
* (config)#ip nat inside source static ____ ____


Example: 
* R1(config)#interface fastEthernet 0/0
* R1(config-if)#ip nat inside
* R1(config-if)#exit
* R1(config)#interface serial 0/0/0
* R1(config-if)#ip nat outside
* R1(config-if)#exit
* R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1