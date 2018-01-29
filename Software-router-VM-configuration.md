The current proof of concept uses a Debian GNU/Linux virtual machine together with the BIRD routing daemon.
Please refer to the [topology diagram](https://github.com/litnet/SORA/blob/master/documentation/full_topo.png) when configuring networking.

Passwordless SSH from the [host machine](https://github.com/litnet/SORA/wiki/Host-machine-configuration) to the [software router VM](https://github.com/litnet/SORA/wiki/Software-router-VM-configuration) must be configured. Please use `ssh-keygen` to generate an RSA key and then `ssh-copy-id` to copy credentials over to the virtual machine. Port 22 must be open on the virtual machine to allow SSH.


IPv4 packet forwarding must be enabled:

`/etc/sysctl.conf:
net.ipv4.ip_forward = 1`

[/etc/network/interfaces configuration](https://github.com/litnet/SORA/blob/master/documentation/routerVM_interfaces)

#### BIRD Routing daemon:

full configuration example:
[/etc/bird/bird.conf](https://github.com/litnet/SORA/blob/master/documentation/routerVM_bird.conf)


The following part of the configuration is used for peering with the virtual upstream provider ([bgpsimple](https://github.com/litnet/SORA/wiki/BGP-route-generation-for-testing) script) that generates BGP routes (simulates a gateway to the internet). Note that when running the bgpsimple script, the settings **must match!**

```
protocol bgp Peer_UPSTREAM {
	hold time 7200;
	keepalive time 5;
	description "Peer_UPSTREAM";
	import all;
	local as 65001; 
	neighbor 30.2.0.2 as 65002;
	export where proto = "export_to_upstream";
}
```


The next section defined the route reflection to the SFlow-RT client. This is used to generate BGP statistics (the top prefix list used in offloading). SFlow-RT is run on the host machine, and so the IP 192.168.122.1 is of the host machine as visible from the VM (the Router VM sees the host as the default gateway when using a NAT network connection in KVM).

```
protocol bgp reflect_to_router_vm {
	hold time 60;
	igp table master;
	local as 65001;
	rr client;
	neighbor 192.168.122.1 port 1179 as 65001;
	import none;
	export all;
}
```




