1. Select the router you want to configure OSPF on first
2. Create an OSPF instance with the command below: (the example is using '1' but any number will do)
> (config)# router ospf 1
3. Next you will want to advertise Area 0 to the DIRECTLY connected networks. You can do this with the following command:
> network _network address_ _wildcard mask_ area 0