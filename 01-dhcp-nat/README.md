# Small LAN with DHCP and NAT

## Goal
Give LAN clients automatic addresses and access to an outside network.

## Configured
- DHCP pool for 192.168.1.0/24
- NAT overload (PAT) on FastEthernet0/0
- Static default route to 200.0.0.2

## Testing
Pinged the outside network from a PC and checked the NAT translations.

## Problems I fixed
- NAT overload pointed to the inside interface; moved it to the outside one.
- DHCP clients had no default gateway; added default-router.
