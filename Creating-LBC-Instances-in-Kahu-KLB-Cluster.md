
## Procedure

1. Verify VLAN ID is in tag list in `/etc/network/interfaces` on all KLB hypervisors. If it is not, add and update manually on each hypervisor with the command:
   ```
/usr/bin/ovs-vsctl set port bond0 \ trunks="38,11,33,45,47,49,55,59,60,67,72,73,76,77,79,80,83,84,86,87,89,90,92,99,110,<NEW_VLAN_IDS>"
   ```
2. 