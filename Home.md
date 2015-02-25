# How to use LuST Scenario
LuST Scenario can be used as any other standard SUMO scenario.
The [conf_complete_LuSTScenario.sumo.cfg](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/conf_complete_LuSTScenario.sumo.cfg) file contains all the configuration information and can be used with `sumo -c conf_complete_LuSTScenario.sumo.cfg`.

Concerning the files:
* [LuSTScenario.net.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.net.xml) is the SUMO net file.
* [LuSTScenario.vehOnly.rou.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.vehOnly.rou.xml) contains the routes for the vehicles (no buses).
* [LuSTScenario.duarouter.busLines.rou.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.duarouter.busLines.rou.xml) contains the routes for the buses.
* [vtypes.add.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/vtypes.add.xml) contains the vehicles definition.
* [LuSTScenario.busStops.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.busStops.xml) contains the bus stops definition.
* [LuSTScenario.indLoops.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.indLoops.xml) contains the inductive loops definition.
* [LuSTScenario.poly.xml](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.poly.xml) contains the polygons definition (buildings and parking lots).


Detailed info: [LuST Scenario in Numbers](https://github.com/lcodeca/LuSTScenario/wiki/Luxembourg-SUMO-Traffic-(LuST)-Scenario)