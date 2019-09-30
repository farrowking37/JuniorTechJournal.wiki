# Lab 2-1 Subnet Design
This lab served as both a basic introduction/refresher to subnet design concepts as well as an introduction to basic commands for Cisco networking devices.

### Commands used to navigate Cisco IOS
en - brings you into enabled privledge mode, denoted by a \# next to your input cursor.

config t - Brings you into the global configuration terminal, denoted by the addition of (config) next to the device hostname on the prompt line

interface *interface name* - Brings you into the configuration terminal for a specific interface from global configuration mode. Denoted by the addition of (config-if) next to the hostname on the prompt line.

### Commands used to create VLANs on a Cisco Switch
1. `en`
2. `vlan database`
3. `vlan _vlan number_ name _desired name_` 
4. `exit` 

### Commands used to set access and trunk ports on a Cisco Switch
1. `en`
2. `config t`
3. `interface _desired port_`
4. `switchport access vlan _vlan number_` 

_**or**_
 
4. `switchport mode trunk`
5. `switchport trunk allowed vlan _desired vlan range_`

## Command used to interface a range of interfaces simultaneously. 
**From Global Configuration Mode**
`interface range FastEthernet 0/x-y` where X-Y is the desired port ranges.

***

# LAB 3-3 DHCP Server
This lab served as an introduction to DHCP pool creation and DHCP management.

### Setting Up DHCP Pools for DHCP in Packet Tracer
**Server must be properly IP addressed and connected to the network***
1. Double click on the server
2. Go to the Config tab in the server's window.
Under services, select DHCP
3. Click the radio button for On
4. Name the server pool
5. Enter in the default gateway and DNS server for the pool
6. Enter in the first and last IP addresses to be used in the pool
7. Enter in the subnet mask for the pool


### Enabling IP Helper to forward DHCP requests from VLANs
1. View above steps to enter global configuration mode.
2. Enter vlan interface configuration with `interface vlan _vlan number_`
3. `ip helper-address _DHPC Server address`
4. Repeat steps 2 and 3 for each VLAN that requires DHCP.

***

# Lab 5-1 Static NAT
This lab revolved around setting up static NAT translation on Cisco hardware.

### Configuring NAT on a Cisco Router
**From global configuration menu**
1. `interface _interface connected to internal network_`
2. `ip nat inside`
3. `exit`
4. `interface _interface connected to external network_`
5. `ip nat outside`
6. `exit`
7. `ip nat inside source static _IP Address of internal network device_ _IP address to translate to on external network_`

***

# Lab 5-2 PAT Configuration
This lab went over the basics of setting up PAT on Cisco routers.

### Configuring PAT on a Cisco router
1. View steps above to define the inside and outside interfaces. (Steps 1-5)
2. Create an Address Pool `ip nat pool PATPool _first ip address in pool_ _last ip address in pool_ netmask _netmask for pool_
3. Create an access list to define which internal networks are allowed to use PATPool `access-list 1 permit _Internal Network ID Address_ 0.0.0.255`

**_Note: Step 3 needs to be repeated for each internal network that will be using the address pool_**

4. Enable PAT with command `ip nat inside source list 1 pool PATPool overload`

