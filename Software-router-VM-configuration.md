#WIP


The current proof of concept uses a Debian GNU/Linux virtual machine together with the BIRD routing daemon.


IPv4 packet forwarding must be enabled:

`/etc/sysctl.conf:
net.ipv4.ip_forward = 1`

[/etc/network/interfaces configuration](https://github.com/litnet/SORA/blob/master/documentation/routerVM_interfaces)

BIRD Routing daemon:

[/etc/bird/bird.conf](https://github.com/litnet/SORA/blob/master/documentation/routerVM_bird.conf)