[RYU](https://osrg.github.io/ryu/) is the OpenFlow controller used for controlling the OpenFlow capable switch. 
Default configuration is used. Ryu is included in the project sources. Needs ofctl and ofctl-rest plugins for rest-api support (used in the offloading script). 

```
$ ryu-manager ofctl,ofctl_rest
```

Ryu runs on the host machine, port 8080