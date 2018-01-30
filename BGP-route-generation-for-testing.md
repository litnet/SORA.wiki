Route offloading is tested by mirroring real upstream traffic (from the internal network as shown in the [topology](https://github.com/litnet/SORA/blob/master/documentation/full_topo.png), and forwarding it to the software router.

A transit provider is simulated by generating fake BGP routes using a virtual machine with the **bgpsimple** tool provided [here](http://www.stubarea51.net/2016/01/21/put-500000-bgp-routes-in-your-lab-network-download-this-vm-and-become-your-own-upstream-bgp-isp-for-testing/).

It is recommended to either SSH into the virtual machine, or write the disk image to real hardware and modify the **bgpsimple.pl** script to only print error messages, as verbose printing of all the shared routes to the terminal slows down the process of installing all the BGP routes considerably.

Example starting command:
```
sudo ./bgpsimple.pl -myas 65002 -myip 30.2.0.2 -peerip 30.2.0.1 -peeras 65001 -p ISP1-Europe-Amsterdam-Jan-2016
```


