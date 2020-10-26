1. Start by defining a router instance similar to the ospf configuration (again, any number will work):
> (config)# router bgp 2085
2. Now we have to identify the Neighbors of the network
> (config-router)# neighbor _ip of neighbor_ remote-as _bgp number of neighbor_
3. Advertise the networks that are connected. Repeat the command for all connected networks:
> network _172.168.4.2_ mask _255.255.255.252_
4. Repeat steps 2 and 3 for all the routers using BGP