In order to set NAT interfaces you will need to run the following commands: 
>enable
#configure terminal
* (config)#hostname ___
* (config)#interface ___
* (config-if)#ip address ___ ____
* (config-if)#no shutdown
* (config-if)#exit
* (config)#interface serial 0/0/0
* (config-if)#ip address ___ ___
* (config-if)#no shutdown
* (config-if)#exit
* (config)#ip route ___ ___ ___


Example: 
* Router>enable
* Router#configure terminal
* Router(config)#hostname R1
* R1(config)#interface fastethernet 0/0
* R1(config-if)#ip address 10.0.0.1 255.0.0.0
* R1(config-if)#no shutdown
* R1(config-if)#exit
* R1(config)#interface serial 0/0/0
* R1(config-if)#ip address 20.0.0.2 255.0.0.0
* R1(config-if)#no shutdown
* R1(config-if)#exit
* R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1