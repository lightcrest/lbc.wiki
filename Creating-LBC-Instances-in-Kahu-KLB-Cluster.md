
## Procedure

0. Ideally you are logged into IPMI just in case you need to roll back. To get the current IPMI address, run the following:

```
ipmitool lan print
```

1. Verify VLAN ID is in tag list in `/etc/network/interfaces` on all KLB hypervisors. If it is not, add and update manually on each hypervisor with the command:

```
/usr/bin/ovs-vsctl set port bond0 \
trunks="38,11,33,45,47,49,55,59,60,67,72,73,76,77,79,80,83,84,86,87,89,90,92,99,110,<NEW_VLAN_IDS>"
```

2. Add new bridge interface on all KLB hypervisors. It should be BOTH on the `ovs_ports` list under the (default) `br110` configuration, and have a configuration similar to the following near the end:

```
allow-br110 br<NEW_VLAN_ID>
iface br<NEW_VLAN_ID> inet manual
    ovs_type OVSBridge
    ovs_options br110 <NEW_VLAN_ID>
    ovs_extra set interface ${IFACE} external-ids:iface-id=<CUSTOMER_ID>
```

Optionally, add a local iface on the hypervisors for the VLAN, and be sure to add it to the ovs_ports for the bridge interface configuration.

3. Bring up the bridge in all the kahu Hypervisors with an `ifup br<NEW_VLAN_ID>` command.

4. Add the new bridge to Kahu (more detailed example in https://github.com/lightcrest/kahu-powertrain/wiki/Configuring-Kahu-Networking)

```
cat > /tmp/empty.json <<EOF
{
    "dhcp-lease-server-url": "https://kvm1/dhcp/br<NEW_VLAN_ID>"
}  

curl -i http://localhost:8500/v1/kv/kahu/v0.1/network/br<NEW_VLAN_ID>/public.json -X PUT -d @empty.json
```

(I don't believe we actually need dhcp configured or installed, just a `public.json` for the `br<NEW_VLAN_ID>` key.