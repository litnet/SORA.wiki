wip





Note: when trying to configure a new switch, mind the vlan config - OpenFlow VLAN tagging and untagging flow rules may not install if appropriate VLANs are not configured on the port (security feature?)


## HP2920
[HP2920 24g example OpenFlow configuration](https://github.com/litnet/SORA/blob/master/documentation/SWITCH_CONFIG-hp2920.txt)

## Dell s3048-on
Switch firmware: Version 9.11(0.0P8)

CAM memory allocation reconfiguration necessary before using OpenFlow:

`cam-acl l2acl 2 ipv4acl 2 ipv6acl 0 ipv4qos 0 l2qos 1 l2pt 0 ipmacacl 0 vman-qos 0 ecfmacl 0 openflow 8`

[dell s3048-on example OpenFlow configuration](https://github.com/litnet/SORA/blob/master/documentation/SWITCH_CONFIG-dell-s3048-on.txt)