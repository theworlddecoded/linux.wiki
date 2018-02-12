>nano /etc/network/interfaces
```less
auto lo
iface lo inet loopback

# local network board
auto eth0
iface eth0 inet static
        address 192.168.0.48
        netmask 255.255.255.0

# network board for ISP IP configuration 
auto eth1
iface eth1 inet static
        address IP_FROM_ISP
        netmask NETMASK_FROM_ISP
        gateway GATEWAY_FROM_ISP
```