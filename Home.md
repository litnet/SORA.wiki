
![SORA logo, Copyright Norbertas Kremeris 2017](https://github.com/n-kremeris/SORA/blob/master/documentation/SORA.png?raw=true)



## SORA - SOftware Router Acceleration using OpenFlow capable switching hardware


### Brief overview
This project aims to create a platform for software based internet router acceleration using **OpenFlow** hardware. The platform aims to integrate internet routing services to existing **SDN** networks and to offer great scalability and modularity, all while also possibly creating a cheaper alternative to commercial internet routers.


### Idea
The main idea of this project is to use free and open source routing software, such as **BIRD** or **Quagga** on a whitebox x86 server, paired with **OpenFlow** capable hardware. Using **Sflow-RT** statistics software, it is possible to find the most active routes, and then push flow rules to the switching hardware. This allows to offload a huge part of the 
load on the software router.


### Current status
Currently, the project is at a very early development stage, with only the offloading part tested and proven to work on a very small scale. IPv4 only.

### Software used in the current implementation

#### sFlow-RT
[sFlow-RT](http://www.inmon.com/products/sFlow-RT.php)  
[sFlow-RT real-time BGP route statistics](http://blog.sflow.com/2016/07/real-time-bgp-route-analytics.html)  
Used to get most active routes from BGP (top prefixes).

#### Ryu OpenFlow controller
[Ryu](https://osrg.github.io/ryu/)

#### BIRD routing daemon
[BIRD](http://bird.network.cz/)

<br/>

### Documentation

[How it all works](https://github.com/n-kremeris/SORA/wiki/How-it-all-works)  

#### Proof of concept setup

[Proof of concept demonstration](https://github.com/litnet/SORA/wiki/Proof-of-concept-demonstration) 

Detailed Proof of Concept topology:[PNG](https://github.com/litnet/SORA/blob/master/documentation/full_topo.png)  [SVG](https://github.com/litnet/SORA/blob/master/documentation/full_topo.svg)

[Software Router configuration (BIRD routing daemon vm) ](https://github.com/litnet/SORA/wiki/Software-router-VM-configuration)  

[Host machine configuration (Sflow-RT, interfaces)](https://github.com/litnet/SORA/wiki/Host-machine-configuration)  

[Switch configuration](https://github.com/litnet/SORA/wiki/Switch-configuration) 

[SFlow-RT configuration](https://github.com/litnet/SORA/wiki/SFlow-RT-configuration)

[Ryu](https://github.com/litnet/SORA/wiki/RYU)

[SORA offloading script](https://github.com/litnet/SORA/wiki/SORA-offloading-script)

[BGP route generation for testing](https://github.com/litnet/SORA/wiki/BGP-route-generation-for-testing)

<br/>

### About similar projects

[RouteFlow](http://routeflow.github.io/RouteFlow/)  
Implements legacy IP routing services by running routing software on virtual machines and replicating routing tables on OpenFlow capable switches. Similar to our project, but would most likely not work with internet routing - many lower end switches do not have enough fast memory to replicate and store entire ipv4 and ipv6 BGP tables as OpenFlow flow rules.


[SDN Internet Router by Spotify](https://labs.spotify.com/2016/01/27/sdn-internet-router-part-2/)  
Uses Linux-based switches to create an internet router using the same offloading idea as our project. Supports Linux-based switches only.


[sFlow-RT Active route manager](http://blog.sflow.com/2015/10/active-route-manager.html)  
Same as previous.