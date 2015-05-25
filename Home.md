# How to use LuST Scenario
LuST Scenario can be used as any other standard SUMO scenario and it can be launched with `sumo -c LuSTScenario.internal.mobility.sumo.cfg`.

## Concerning the files:
Configuration files:
* [LuSTScenario.complete.mobility.sumo.cfg](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.complete.mobility.sumo.cfg): SUMO configuration file that uses all the mobility traces and all the additional files.
* [LuSTScenario.complete.wThreads.sumo.cfg](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.complete.wThreads.sumo.cfg): SUMO configuration file that uses all the mobility traces and all the additional files, using threads for the device rerouting. 
* [LuSTScenario.internal.mobility.sumo.cfg](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.internal.mobility.sumo.cfg): SUMO configuration file that uses only buses and internal mobility traces and all the additional files.

Network file:
* [LuSTScenario.net.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.net.xml) is the SUMO net file.

Mobility files:
* [LuSTScenario.internal.mobility.rou.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.internal.mobility.rou.xml) contains the routes for the vehicles (no buses) with soruce, destination, or both of them, internal to the city.
* [LuSTScenario.external.mobility.rou.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.external.mobility.rou.xml) contains the routes for the vehicles (no buses) with source and destination external to the city.
* [LuSTScenario.busLines.rou.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.busLines.rou.xml) contains the routes for the buses.

Additional files:
* [LuSTScenario.vtypes.add.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.vtypes.add.xml) contains the vehicles definition.
* [LuSTScenario.busStops.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.busStops.xml) contains the bus stops definition.
* [LuSTScenario.indLoops.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.indLoops.xml) contains the inductive loops definition.
* [LuSTScenario.poly.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.poly.xml) contains the polygons definition (buildings and parking lots).

Miscellanea:
* [LuSTScenario.osm](https://github.com/lcodeca/LuSTScenario/blob/master/misc/LuSTScenario.osm) contains the OpenStreetMap definition of the network.
* [LuST.polygons.osm](https://github.com/lcodeca/LuSTScenario/blob/master/misc/LuST.polygons.osm) contains the OpenStreetMap definition of the polygons.

## 24h of Snapshots for the LuST Scenario v1.1 
[![24h of Snapshots of the LuST Scenario](http://img.youtube.com/vi/JzHCuXCRVcw/0.jpg)](http://www.youtube.com/watch?v=JzHCuXCRVcw)

##Detailed info: 
* [Changelog](https://github.com/lcodeca/LuSTScenario/wiki/Changelog)
* [LuST Scenario in Numbers](https://github.com/lcodeca/LuSTScenario/wiki/Luxembourg-SUMO-Traffic-(LuST)-Scenario)
