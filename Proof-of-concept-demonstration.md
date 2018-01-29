The Proof of Concept is tested by using a mirrored copy of real upstream traffic. The results are promising - with only around 400 OpenFlow flow rules installed (hardware limitation of HP2920 switch used in testing) over 70% of traffic is offloaded to the switch's hardware. Figures 1 and 2 show around 70% of offloaded traffic load. The average traffic load on the software router is 21.25/19.74 mbps, while the total traffic that's passing through the switch is around 75-80mbps.


Fig.1 - traffic load on the software router


![software_router_load](https://github.com/litnet/SORA/blob/master/documentation/software_router_load.png?raw=true)

Fig.2 - traffic load on the hp2920 switch


![switch_load](https://github.com/litnet/SORA/blob/master/documentation/switch_load.png?raw=true)


