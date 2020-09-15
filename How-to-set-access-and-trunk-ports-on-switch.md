1. Enter the terminal in the switch you want to configure ports for
2. For access ports: 
* config
* interface _______ (typically something along the lines of: interface fastethernet 1/0)
* switchport mode access
* switchport access _____ (something like: switchport access vlan 100)

3. For trunk ports:
* config
* interface ____ (something like: interface fastethernet 1/0)
* switchport mode trunk

NOTE: If Error: "Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode" pops up, first enter:
* switchport trunk encapsulation dot1q

