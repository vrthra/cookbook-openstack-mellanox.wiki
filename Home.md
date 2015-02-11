# Overview

Mellanox configuration is given in three phases.

* Phase I : Mellanox over Ethernet
* Phase II : Mellanox over Infiniband without UnifiedFabricManager
* Phase III : Mellanox over Inifiniband with UFM



## Phase I : Mellanox over Ethernet

This is a summary of [mellanox-neutron-icehouse](https://wiki.openstack.org/wiki/Mellanox-Neutron-Icehouse-Redhat-Ethernet) wiki.

## Requirements
* Openstack with ML2 plugin
* Mellanox ConnectX-3 adapter on all nodes
* SR-IOV on all nodes
* Install iproute2 on all nodes
* VLANs configured

## Configurations

### On Neutoron Server Node

* On */etc/neutron/neutron.conf*

```
core_plugin = neutron.plugins.ml2.plugin.Ml2Plugin
```

Relevant files in `cookbook-openstack-network`:
```
cookbook-openstack-network/attributes/default.rb:
  node['openstack']['network']['core_plugin']
cookbook-openstack-network/templates/default/neutron.conf.erb:
  # neutron.conf
```

* Makesure that `/etc/neutron/plugin.ini` links to `/etc/neutron/plugins/ml2/ml2_conf.ini` and contains

```
[ml2]

type_drivers = vlan,flat
tenant_network_types = vlan
mechanism_drivers = openvswitch,mlnx
[ml2_type_vlan]
network_vlan_ranges = default:2:100
[eswitch]
vnic_type = hostdev
apply_profile_patch = True

```
This is also set at `cookbook-openstack-network/recipes/common.rb` and the values are set at `cookbook-openstack-network/attributes/default.rb`

Currently it is set to
```
default['openstack']['network']['ml2']['type_drivers'] = 'local,flat,vlan,gre,vxlan'
# should be vlan,flat -- does extra type_drivers cause problems?

default['openstack']['network']['ml2']['tenant_network_types'] = 'local'
# should be vlan

default['openstack']['network']['ml2']['mechanism_drivers'] = 'openvswitch'
# should be openvswitch,mlnx

default['openstack']['network']['ml2']['network_vlan_ranges'] = ''
# should be default:2:100

# These are not present currently in cookbook-openstack-network/templates/default/plugins/ml2/ml2_conf.ini.erb
# [eswitch]
# vnic_type = hostdev
# apply_profile_patch = True
```
I have a [PR](https://github.com/osuosl-cookbooks/cookbook-openstack-network/pull/2) open on `cookbook-openstack-network` for eswitch section with the given values.

The branch `vrthra/network-mellanox` contains configurations updated with the given values.

* We can start the neutron server with `service neutron-server restart`

### Configure compute node

* Use repo [here]( http://www.mellanox.com/downloads/solutions/openstack/icehouse/repo/mlnx-icehouse/mlnx-icehouse.repo) and download it to /etc/yum.repos.d/mlnx-icehouse.repo

* Need `install eswitchd, mlnxvif,  openstack-neutron-mellanox`

These are done in cookbook-openstack-mellanox/recipes/compute.rb

* On `/etc/eSwitchd/eSwitchd.conf` do
```
 fabrics='<network name as in ml2>:<interface>'
```
Currently, it is only set in `cookbook/openstack-mellanox/templates/default/eswitchd.conf.erb` and is set to
```
fabrics=default:<%= node['openstack-mellanox']['neutron_port']
```
or
```
fabrics=default:<%= node['openstack-mellanox']['neutron_port_ib']
```

* On `/etc/nova/nova.conf` ensure
```
[libvirt]
vif_driver=mlnxvif.vif.MlxEthVIFDriver
```
The `nova.conf` is managed by `cookbook-openstack-compute` and is set at `cookbook-openstack-compute/templates/default/nova.conf.erb` to `node["openstack"]["compute"]["network"]["neutron"]["libvirt_vif_driver"]` and is currently set to `nova.virt.libvirt.vif.LibvirtGenericVIFDriver` in `cookbook-openstack-compute/attributes/default.rb`. This should be changed to `mlnxvif.vif.MlxEthVIFDriver`

This is included in [PR24](https://github.com/osuosl-cookbooks/cookbook-openstack-mellanox/pull/24)

* Modify `/etc/neutron/plugins/mlnx/mlnx_conf.ini` with values from environment
```
[agent]
polling_interval = 2
# Uncomment

rpc_support_old_agents = True
# already set

[eswitch]
physical_interface_mapping = default:<%=node['openstack-mellanox']['neutron_port']%>
#  <fabric name>:< PF name> (Only relevant on Compute node). 
# PF Name can either be the PF (Physical Function) Name 
# or 'autoeth' for automatic Ethernet configuration,'autoib' for  
#   automatic InfiniBand configuration. The default is "default:autoeth".  
# The value of it comes from ohai in (mentioned in `cookbook-openstack-network/attributes/default.rb` ) in our `cookbook-openstack-mellanox/lib/ohai/plugins/mellanox_neutron.rb` to ` netdev[0].split[4].strip` and `netdev.grep(/[Ii][Bb]/)[0].split[4].strip` for `ib`

```

* Restart Nova `service openstack-nova-compute restart`
* Restart eSwitch `service eswitchd start`
* Start Neutron agent `service neutron-mlnx-agent start` (ensure eswitchd is already running before this.)

### Network Node

* Change `/etc/neutron/plugins/openvswitch/ovs_neutron_plugin.ini` (default here is the interface name as set in ml2_conf.ini)
```
bridge_mappings = default:br-eth3,public:br-ex
```

Currently it is set at `cookbook-openstack-network/attributes/default.rb` to `default['openstack']['network']['openvswitch']['bridge_mappings']` and can be found in `cookbook-openstack-network/templates/default/plugins/openvswitch/ovs_neutron_plugin.ini.erb`

_TODO_ : Find what are the other params `br-eth3` and `br-ex`

* Update `/etc/neutron/dhcp_agent.ini` in DHCP Server
```
interface_driver = neutron.agent.linux.interface.BridgeInterfaceDriver
```
Currently `cookbook-openstack-network/attributes/default.rb` sets the `default['openstack']['network']['interface_driver']` to `neutron.agent.linux.interface.OVSInterfaceDriver`
and is set in `cookbook-openstack-mellanox/recipes/network.rb` to `neutron.agent.linux.interface.BridgeInterfaceDriver`

* Start the DHCP Server `service neutron-openswitch-agent start; service neutron-dhcp-agent start`
* Configure L3 agent in `/etc/neutron/l3_agent.ini`
```
gateway_external_network_id = d4fdfebb-e027-4acd-bed4-1d96e896f336
router_id = 41bf1aa0-3daf-4f51-9d23-0a4b15020c36 
interface_driver = neutron.agent.linux.interface.OVSInterfaceDriver
external_network_bridge = br-ex
```
Currently l3_agent.ini is managed by `cookbook-openstack-network/recipes/l3_agent.rb` and `cookbook-openstack-network/templates/default/l3_agent.ini.erb` 
The `gateway_external_network_id` is set to `node["openstack"]["network"]["l3"]["gateway_external_network_id"]` and `router_id` is set to `node["openstack"]["network"]["l3"]["router_id"]` and `interface_driver` to `node["openstack"]["network"]["interface_driver"]` and `external_network_bridge` is set to `node["openstack"]["network"]["l3"]["external_network_bridge"]`

* Start the L3 agent `service neutron-l3-agent restart`

### Mellanox Cinder
Summary of [wiki](https://wiki.openstack.org/wiki/Mellanox-Cinder).

* Enable ISER by editing `/etc/cinder/cinder.conf`
```
iser_ip_address = <ipoib/roce_address>
volume_driver = cinder.volume.drivers.lvm.LVMISERDriver
```
The cinder.conf is managed by `stackforge/cookbook-openstack-block-storage/templates/default/cinder.conf.erb/` and `volume_driver` is set at `stackforge/cookbook-openstack-block-storage/attributes/default.rb` as `default['openstack']['block-storage']['volume']['driver']` as `cinder.volume.drivers.lvm.LVMISCSIDriver`
However, the conf file is missing `iser_ip_address`

* Change in `/etc/nova/nova.conf` 
```
libvirt_volume_drivers = iser=nova.virt.libvirt.volume.LibvirtISERVolumeDriver
```
Currently `cookbook-openstack-compute/templates/default/nova.conf.erb` manages `nova.conf` but the configuration file does not have `libvirt_volume_drivers`. It is set as deprecated

## Questions
* br-eth3 and br-ex for bridge_mappings can they change? 
* Is this correct in neutron?
```
node['openstack']['network']['ml2']['network_vlan_ranges'] = "default:#{mellanox['min_vlan']}:#{mellanox['max_vlan']}"
```
Or should it be `default:2:100` as in wiki?

## For sister projects
### cookbook-openstack-network

cookbook-openstack-network/templates/default/plugins/ml2/ml2_conf.ini.erb should contain
```
[eswitch]
vnic_type = hostdev
apply_profile_patch = True
```

### cookbook-openstack-block-storage

cookbook-openstack-block-storage/templates/default/cinder.conf.erb should contain

```
iser_ip_address = <ipoib/roce_address>
```

##  Phase II : Inifiniband without UFM

### SubnetManager Node (Can use hardware based -- embedded -- or OpenSM based.)

Unlike Ethernet, SM Node is required which splits networks using partition keys (Local Identifiers or LIDs are assigned to each port in the infiniband fabric)

* Update `/etc/opensm/partitions.conf` with
```
management=0x7fff,ipoib, sl=0, defmember=full : ALL, ALL_SWITCHES=full,SELF=full;
vlan1=0x1, ipoib, sl=0, defmember=full: ALL_CAS;
vlan2=0x2, ipoib, sl=0, defmember=full: ALL_CAS;
vlan3=0x3, ipoib, sl=0, defmember=full: ALL_CAS;
vlan4=0x4, ipoib, sl=0, defmember=full: ALL_CAS;
vlan5=0x5, ipoib, sl=0, defmember=full: ALL_CAS;
vlan6=0x6, ipoib, sl=0, defmember=full: ALL_CAS;
vlan7=0x7, ipoib, sl=0, defmember=full: ALL_CAS;
vlan8=0x8, ipoib, sl=0, defmember=full: ALL_CAS;
vlan9=0x9, ipoib, sl=0, defmember=full: ALL_CAS;
vlan10=0xa, ipoib, sl=0, defmember=full: ALL_CAS;
```
Notice that 0x7fff is the subnet definition for `network_vlan_rangs = default:1:10`.
This is set in `/etc/neutron/plugins/mlnx/mlnx_conf.ini`
Notice that opensm is not managed by any cookbooks.

* Update `/etc/opensm/opensm.conf`
```
allow_both_pkeys TRUE
```
* Restart OpenSM

### Neutron server Node
* Ensure core_plugin is set to Ml2Plugin (same as Phase I)
* Update `ml2_conf.ini` with
```
type_drivers = vlan,flat
tenant_network_types = vlan
mechanism_drivers = linuxbridge,mlnx
[ml2_type_vlan]
network_vlan_ranges = <network_name>:2:100
[eswitch]
vnic_type = hostdev
apply_profile_patch = True
```
Notice that there is a difference in drivers. Rely on value of `node['openstack-mellanox']['network_mod'] ~ eth|ib` to set it
```
case node['openstack-mellanox']['network_mod']
when /eth/
 node['openstack']['network']['ml2']['mechanism_drivers'] = 'openvswitch,mlnx'
when /ib/
node['openstack']['network']['ml2']['mechanism_drivers'] = 'linuxbridge,mlnx'
end
```

* Restart `service neutron-server restart`

### Compute Nodes
* Install all packages from Phase I
* Create `/etc/modprobe.d/mlx4_ib.conf` with
```
options mlx4_ib sm_guid_assign=0
```
Note that this is not managed by any other cookbooks

* Restart `service openibd restart`
* Update `mlnx_conf.ini` with "parameters tenant_network_type , vnic_type and network_vlan_ranges should be configured as the controllers" TODO
```
physical_interface_mapping = default:ib<your_interface>
```
This is set by Ohai as `default:<%=node['openstack-mellanox']['neutron_port_ib']%> `

* Modify eswitchd.conf with
```
fabrics = default:ib<your_interface> (for example default:ib0)
```
This is set by Ohai as `default:<%= node['openstack-mellanox']['neutron_port_ib'] %>`

* Modify nova.conf with
```
[libvirt]
vif_driver=mlnxvif.vif.MlxEthVIFDriver
```
This is same as Phase I

* Restart Nova `service openstack-nova-compute restart`
This is same as Phase I
* Start eswitchd `service eswitchd start`
This is same as Phase I
* Start Neutron agent `service neutron-mlnx-agent start`
This is same as Phase I

### Network Node
* On `openib.conf`
```
E_IPOIB_LOAD=yes
```
Notice that openib.conf is not managed by any other cookbooks.

* Restart openibd `service openibd restart`
* Update ` /etc/neutron/plugins/linuxbridge/linuxbridge_conf.ini` as
```
[linux_bridge]
physical_interface_mappings = default:<eIPoIB interface>
```
to find eIPoIB name , use `ethtool` TODO

The linuxbridge is managed by `cookbook-openstack-network` It is set to `node['openstack']['network']['linuxbridge']['physical_interface_mappings']`

* Restart `service neutron-linuxbridge-agent restart`
* Update /etc/neutron/dhcp_agent.ini with
```
dhcp_driver = mlnx_dhcp.MlnxDnsmasq
interface_driver = neutron.agent.linux.interface.BridgeInterfaceDriver
```
The dhcp_agent.ini is managed by `cookbook-openstack-network`. Use `node["openstack"]["network"]["dhcp_driver"]` for driver and `node["openstack"]["network"]["interface_driver"]` for interface_driver

* Start dhcp with `service neutron-dhcp-agent restart`


## Questions 
* Phase II Compute Nodes : "6.In the file /etc/neutron/plugins/mlnx/mlnx_conf.ini, the parameters tenant_network_type , vnic_type and network_vlan_ranges should be configured as the controllers" What does it mean?
* Phase II Network Node: what is the invocation command (what to check for, and what are params) for `ethtool`?

## Phase III With UFM
UFM Impacts only SM Nodes
* Update `/opt/ufm/conf/opensm/opensm.conf` with
```
allow_both_pkeys TRUE
```
(This appears no deferent from No UFM)
* Set sm_assign_guid_func to uniq_count
```
SM assigned Alias GUIDs algorithm sm_assign_guid_func uniq_count
```
* Update /opt/ufm/conf/partitions.conf.user_ext with
```
management=0xffff,ipoib, sl=0, defmember=both : ALL, ALL_SWITCHES=full,SELF=full;
vlan1=0x1, ipoib, sl=0, defmember=full: ALL_CAS;
vlan2=0x2, ipoib, sl=0, defmember=full: ALL_CAS;
vlan3=0x3, ipoib, sl=0, defmember=full: ALL_CAS;
vlan4=0x4, ipoib, sl=0, defmember=full: ALL_CAS;
vlan5=0x5, ipoib, sl=0, defmember=full: ALL_CAS;
vlan6=0x6, ipoib, sl=0, defmember=full: ALL_CAS;
vlan7=0x7, ipoib, sl=0, defmember=full: ALL_CAS;
vlan8=0x8, ipoib, sl=0, defmember=full: ALL_CAS;
vlan9=0x9, ipoib, sl=0, defmember=full: ALL_CAS;
vlan10=0xa, ipoib, sl=0, defmember=full: ALL_CAS;
vlan10=0xb, ipoib, sl=0, defmember=full: ALL_CAS;
vlan10=0xc, ipoib, sl=0, defmember=full: ALL_CAS;
vlan10=0xd, ipoib, sl=0, defmember=full: ALL_CAS;
vlan10=0xe, ipoib, sl=0, defmember=full: ALL_CAS;
vlan10=0xf, ipoib, sl=0, defmember=full: ALL_CAS;
vlan10=0x10, ipoib, sl=0, defmember=full: ALL_CAS;
vlan10=0x11, ipoib, sl=0, defmember=full: ALL_CAS;
vlan10=0x12, ipoib, sl=0, defmember=full: ALL_CAS;
```
TODO: 0xffff should we change the subnet value here?

* Restart UFM `/etc/init.d/ufmd restart`

