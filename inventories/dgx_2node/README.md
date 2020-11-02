## DGX 2 Node Topology
![topology](topology.svg)

## Configurations
### leaf01
#### /etc/network/interfaces
```
auto lo
iface lo inet loopback

auto swp1
iface swp1
    bridge-access 11

auto swp2
iface swp2
    bridge-access 11

auto swp3
iface swp3
    bridge-access 11

auto swp4
iface swp4
    bridge-access 11

auto swp5
iface swp5
    bridge-access 11

auto swp6
iface swp6
    bridge-access 11

auto swp7
iface swp7
    bridge-access 11

auto swp8
iface swp8
    bridge-access 11

auto swp11
iface swp11

auto swp12
iface swp12

auto swp13
iface swp13

auto swp14
iface swp14

auto swp15
iface swp15

auto swp16
iface swp16

auto swp19
iface swp19

auto swp20
iface swp20

auto swp21
iface swp21

auto swp22
iface swp22

auto swp25
iface swp25

auto swp26
iface swp26

auto swp27
iface swp27

auto swp28
iface swp28

auto swp29
iface swp29

auto swp30
iface swp30

auto swp31
iface swp31

auto swp32
iface swp32

auto bridge
iface bridge
    bridge-ports swp1 swp2 swp3 swp4 swp5 swp6 swp7 swp8 compute-isl peerlink compute01-1 compute02-1 compute01-2 compute02-2 storage01 storage02
    bridge-vids 11 21-22
    bridge-vlan-aware yes

auto compute01-1
iface compute01-1
    bond-slaves swp11
    bridge-access 21
    clag-id 11

auto compute01-2
iface compute01-2
    bond-slaves swp13
    bridge-access 22
    clag-id 13

auto compute02-1
iface compute02-1
    bond-slaves swp12
    bridge-access 21
    clag-id 12

auto compute02-2
iface compute02-2
    bond-slaves swp14
    bridge-access 22
    clag-id 14

auto compute-isl
iface compute-isl
    bond-slaves swp25 swp26 swp27 swp28 swp29 swp30 swp31 swp32
    bridge-access 11

auto mgmt
iface mgmt
    vrf-table auto
    address 127.0.0.1/8

auto eth0
iface eth0 inet dhcp
    vrf mgmt
    post-up sysctl -w net.ipv6.conf.eth0.accept_ra=2

source /etc/network/interfaces.d/*.cfg

auto peerlink
iface peerlink
    bond-slaves swp19 swp20 swp21 swp22

auto peerlink.4094
iface peerlink.4094
    clagd-backup-ip 192.168.200.22 vrf mgmt
    clagd-peer-ip linklocal
    clagd-priority 1000
    clagd-sys-mac 44:38:39:ff:00:00

auto storage01
iface storage01
    bond-slaves swp15
    bridge-access 21
    clag-id 15

auto storage02
iface storage02
    bond-slaves swp16
    bridge-access 22
    clag-id 16
```

### leaf02
#### /etc/network/interfaces
```
auto lo
iface lo inet loopback

auto swp1
iface swp1
    bridge-access 11

auto swp2
iface swp2
    bridge-access 11

auto swp3
iface swp3
    bridge-access 11

auto swp4
iface swp4
    bridge-access 11

auto swp5
iface swp5
    bridge-access 11

auto swp6
iface swp6
    bridge-access 11

auto swp7
iface swp7
    bridge-access 11

auto swp8
iface swp8
    bridge-access 11

auto swp11
iface swp11

auto swp12
iface swp12

auto swp13
iface swp13

auto swp14
iface swp14

auto swp15
iface swp15

auto swp16
iface swp16

auto swp19
iface swp19

auto swp20
iface swp20

auto swp21
iface swp21

auto swp22
iface swp22

auto swp25
iface swp25

auto swp26
iface swp26

auto swp27
iface swp27

auto swp28
iface swp28

auto swp29
iface swp29

auto swp30
iface swp30

auto swp31
iface swp31

auto swp32
iface swp32

auto bridge
iface bridge
    bridge-ports swp1 swp2 swp3 swp4 swp5 swp6 swp7 swp8 compute-isl peerlink compute01-1 compute02-1 compute01-2 compute02-2 storage01 storage02
    bridge-vids 11 21-22
    bridge-vlan-aware yes

auto compute01-1
iface compute01-1
    bond-slaves swp11
    bridge-access 21
    clag-id 11

auto compute01-2
iface compute01-2
    bond-slaves swp13
    bridge-access 22
    clag-id 13

auto compute02-1
iface compute02-1
    bond-slaves swp12
    bridge-access 21
    clag-id 12

auto compute02-2
iface compute02-2
    bond-slaves swp14
    bridge-access 22
    clag-id 14

auto compute-isl
iface compute-isl
    bond-slaves swp25 swp26 swp27 swp28 swp29 swp30 swp31 swp32
    bridge-access 11

auto mgmt
iface mgmt
    vrf-table auto
    address 127.0.0.1/8

auto eth0
iface eth0 inet dhcp
    vrf mgmt
    post-up sysctl -w net.ipv6.conf.eth0.accept_ra=2

source /etc/network/interfaces.d/*.cfg

auto peerlink
iface peerlink
    bond-slaves swp19 swp20 swp21 swp22

auto peerlink.4094
iface peerlink.4094
    clagd-backup-ip 192.168.200.21 vrf mgmt
    clagd-peer-ip linklocal
    clagd-priority 2000
    clagd-sys-mac 44:38:39:ff:00:00

auto storage01
iface storage01
    bond-slaves swp15
    bridge-access 21
    clag-id 15

auto storage02
iface storage02
    bond-slaves swp16
    bridge-access 22
    clag-id 16
```