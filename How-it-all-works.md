*Figure 1: simplified topology*  
![topo_simple](https://github.com/n-kremeris/SORA/blob/master/documentation/dia_topology.png?raw=true)

*Figure 2: detailed topology diagram*  
![topo_detailed](https://github.com/n-kremeris/SORA/blob/master/documentation/dia_topology_detailed.png?raw=true)


## Working principle
#### Time 0

This is right after the entire system (our SDN router) has finished booting. At this time, the switch does not participate in the routing process and only forwards traffic in between the neighboring routers and the virtual router.

Firstly, the virtual router-on-a-stick starts forming neighbor adjacencies with the neighboring routers, and then begins to populate its routing table. All incoming traffic is being passed from the OpenFlow switch, is routed by the software router and then is passed back to the switch. 

*For example, Host 1 has an active connection to Host 2. Traffic passes through Router 1,  reaches the OpenFlow switch, is tagged with vlan_id 10 and sent to the virtual router. The virtual router routes and forwards the traffic to vlan 20 and sends it back to the OpenFlow switch, which then untags the traffic and forwards it to the peer router. 
The flow of packets starts generating Sflow statistics (src port, dst port, src ip, dst ip and bps) on the OpenFlow switch.*

Secondly, after a select sample time, Sflow statistics are processed, and corresponding OpenFlow rules are created to offload the most popular routes/flows to the OpenFlow switch. This is illustrated in figure 3.

*Figure 3: route offloading diagram*  
![image](https://github.com/n-kremeris/SORA/blob/master/documentation/dia_topology_detailed.png?raw=true)


#### Time 1..N
Sflow statistics are continuously processed. As time passes, old OpenFlow flows timeout and are removed from the table by the switch automatically, while at the same time new flow rules are added. If the same flow is loaded to the switch while the old one has not timed out, the timeout counter is simply reset.
