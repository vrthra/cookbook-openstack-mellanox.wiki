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

(`neutron.conf` is modified in `mellanox_openstack::controller::neutron_server` in Puppet Module)
This is set in `cookbook-openstack-network/attributes/default.rb` and the `neutron.conf` is modified in `cookbook-openstack-network/templates/default/neutron.conf.erb`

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

* We can start the neutron server with `service neutoron-server restart`

### Configure compute node

* Use repo [here]( http://www.mellanox.com/downloads/solutions/openstack/icehouse/repo/mlnx-icehouse/mlnx-icehouse.repo) and download it to /etc/yum.repos.d/mlnx-icehouse.repo

* Need `install eswitchd, mlnxvif,  openstack-neutron-mellanox`

* On `/etc/eSwitchd/eSwitchd.conf` do
```
 fabrics='<network name as in ml2>:<interface>'
```
Currently, it is only set in `cookbook/openstack-mellanox/templates/default/eswitchd.conf.erb` and is set to `default:<%= node['openstack-mellanox']['neutron_port']` or `..neutron_port_lb`. In puppet module it was set at `cookbook-openstack-mellanox/mellanox_openstack_puppet/templates/mlnx_eswitchd_template.erb`

* On `/etc/nova/nova.conf` ensure
```
[libvirt]
vif_driver=mlnxvif.vif.MlxEthVIFDriver
```
The `nova.conf` is managed by `cookbook-openstack-compute` and is set at `cookbook-openstack-compute/templates/default/nova.conf.erb` to `node["openstack"]["compute"]["network"]["neutron"]["libvirt_vif_driver"]` and is currently set to `nova.virt.libvirt.vif.LibvirtGenericVIFDriver` in `cookbook-openstack-compute/attributes/default.rb`. This should be changed to `mlnxvif.vif.MlxEthVIFDriver`

* Modify `/etc/neutron/plugins/mlnx/mlnx_conf.ini` with values from environment
```
[AGENT]
polling_interval = 2
# Uncomment

rpc_support_old_agents = True
# already set

[ESWITCH]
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

# Mellanox Cinder
Summary of [wiki](https://wiki.openstack.org/wiki/Mellanox-Cinder).

* Enable iSER by editing `/etc/cinder/cinder.conf`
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