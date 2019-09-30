# Lab 2-1 Subnet Design
This lab served as both a basic introduction/refresher to subnet design concepts as well as an introduction to basic commands for Cisco networking devices.

## Commands used to navigate Cisco IOS
en - brings you into enabled privledge mode, denoted by a \# next to your input cursor.

config t - Brings you into the global configuration terminal, denoted by the addition of (config) next to the device hostname on the prompt line

interface *interface name* - Brings you into the configuration terminal for a specific interface from global configuration mode. Denoted by the addition of (config-if) next to the hostname on the prompt line.

## Commands used to create VLANs on a Cisco Switch
1. `en`
2. `vlan database`
3. `vlan _vlan number_ name _desired name_` 
4. `exit` 

## Commands used to set access and trunk ports on a Cisco Switch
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