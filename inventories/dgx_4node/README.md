## DGX 4 Node Topology
### Topology
![topology](topology/topology.svg)

### Cabling Map
#### Compute
![compute cabling map](topology/cabling_compute.png)

#### Storage
![storage cabling map](topology/cabling_storage.png)

<!-- AIR:tour -->
### Configurations
#### gpu-spine01
[/etc/network/interfaces](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-spine01/interfaces)  
[/etc/frr/frr.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-spine01/frr.conf)  
[/etc/frr/daemons](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-spine01/daemons)  
[/etc/cumulus/datapath/traffic.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-spine01/traffic.conf)  
[/usr/lib/python2.7/dist-packages/cumulus/__chip_config/mlx/datapath.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-spine01/datapath.conf)

#### gpu-spine02
[/etc/network/interfaces](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-spine02/interfaces)  
[/etc/frr/frr.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-spine02/frr.conf)  
[/etc/frr/daemons](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-spine02/daemons)  
[/etc/cumulus/datapath/traffic.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-spine02/traffic.conf)  
[/usr/lib/python2.7/dist-packages/cumulus/__chip_config/mlx/datapath.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-spine02/datapath.conf)

#### gpu-leaf01
[/etc/network/interfaces](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-leaf01/interfaces)  
[/etc/frr/frr.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-leaf01/frr.conf)  
[/etc/frr/daemons](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-leaf01/daemons)  
[/etc/cumulus/datapath/traffic.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-leaf01/traffic.conf)  
[/usr/lib/python2.7/dist-packages/cumulus/__chip_config/mlx/datapath.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-leaf01/datapath.conf)

#### gpu-leaf02
[/etc/network/interfaces](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-leaf02/interfaces)  
[/etc/frr/frr.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-leaf02/frr.conf)  
[/etc/frr/daemons](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-leaf02/daemons)  
[/etc/cumulus/datapath/traffic.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-leaf02/traffic.conf)  
[/usr/lib/python2.7/dist-packages/cumulus/__chip_config/mlx/datapath.conf](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/gpu-leaf02/datapath.conf)

#### stg-leaf01
[/etc/network/interfaces](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/stg-leaf01/interfaces)

#### stg-leaf02
[/etc/network/interfaces](https://gitlab.com/cumulus-consulting/goldenturtle/cumulus_dgx_reference/-/raw/master/inventories/dgx_4node/config/stg-leaf02/interfaces)
<!-- AIR:tour -->