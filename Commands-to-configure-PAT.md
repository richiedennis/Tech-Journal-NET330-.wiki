1. First you will have to define the inside, outside interfaces. The commands for this can be found in the previous Lab journal under 'commands for static NAT.'
2. Create an address pool named whatever you please. This is for the IPs that the internal network clients can use:
Ex. R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
3. Create an access-list to determine which internal ips can use the new IP pool:
Ex. R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
4. Assign pool and access rule to the nat statement:
Ex. R1(config)#ip nat inside source list 1 pool test overload