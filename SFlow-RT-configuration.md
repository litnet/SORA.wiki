[Sflow-RT](http://www.sflow-rt.com/) is used to get SFlow statistics from the switch on the ports used for routing. Sflow-RT generates a top prefix list, which in turn is transformed into OpenFlow rules used for offloading.

Sflow-RT is included in the project sources with the correct example configuration.


### BGP

Sflow-RT needs BGP tables to be reflected from the software router. The top prefix list generation is configured in the **bgp.js** file, in the **sflow-rt** directory:

```
var reflectorIP  = '192.168.122.233'; //IP of the software router running BGP
var myAS         = '65001';
var myID         = '3.3.3.3';
var sFlowAgentIP = '192.168.99.2';  //IP of the switch

bgpAddNeighbor(reflectorIP,myAS,myID);

// calculate a 60 second moving average byte rate for each route
bgpAddSource(sFlowAgentIP,reflectorIP,60,'bytes');
```

The bgp.js must be added to the SFlow-RT start up script:
```
#!/bin/sh

HOME=`dirname $0`
cd $HOME

RTMEM="${RTMEM:-1500M}"
JAR="./lib/sflowrt.jar"
JVM_OPTS="-Xms$RTMEM -Xmx$RTMEM -XX:+UseG1GC -XX:MaxGCPauseMillis=100"
RT_OPTS="-Dsflow.port=6343 -Dhttp.port=8008 -Dscript.file=bgp.js -Dbgp.start=yes -Dbgp.port=1179"
exec java ${JVM_OPTS} ${RT_OPTS} ${RTPROP} -jar ${JAR}
```
