The Proof of Concept is tested by using a mirrored copy of real upstream traffic. The results are promising - with only around 400 OpenFlow flow rules installed (hardware limitation of HP2920 switch used in testing) over 70% of traffic is offloaded to the switch's hardware. 

![software_router_load](https://github.com/litnet/SORA/blob/master/documentation/software_router_load.png?raw=true)
Fig.1 - traffic load on the software router

![switch_load](https://github.com/litnet/SORA/blob/master/documentation/switch_load.png?raw=true)
Fig.2 - traffic load on the hp2920 switch

Fig.1 and fig.2 show that  maršrutizavimo sistemos prototipas patikrintas panaudojant tikro srauto kopiją. Rezultatai geri – duomenų srauto kiekis per komutatoriu siekia 70%, kai visas srautas ~70MBPS (4 pav.), o likęs (maršrutizuojamas virtualios mašinos) – 20MBPS (3 pav.), tai pasiekta panaudojant apie 350 OpenFlow taisyklių (kiekis dinamiškai kinta). Rezultatus riboja maršrutizatoriaus aparatinės įrangos atminties kiekis ir galimybė OpenFlow protokolu panaudoti skirtingas komutatoriaus atminties dalis (lenteles). Rezultatus planuojama pagerinti efektyviau išnaudojant komutatoriaus atminties resursus. 