How to create and configure pools

1. Go to the services tab in the server and enable DHCP
2 .Change the Start Address of the server pool to whatever you need it to (last octet)
3. Create a pool for each of the VLANs you've created so far
4. The default gateway is the router address for the VLAN you are configuring
5. Leave the DNS at 0.0.0.0
6. Start IP address is the first one you want to assign (start at 20, 50, or 100)
7. Make sure the subnet mask is correct
8. Maximum Users - set this close to what the number of hosts would be in the table
9. Leave the TFTP at 0.0.0.0