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

# Purpose
The community needs a scenario with the following requirements:
* It has to be able to support different kinds of traffic demand such as congested or free-flow patterns. 
* It should support different scenario dimensions. 
* It has to include different road categories (e.g. residential, arterial and highway). 
* It should allow multi-modal evaluations. 
* Is should describe a realistic traffic scenario over one day (i.e. avoid gridlocks and teleportations). 

# Use Cases
## ..everything that you can relate with vehicular mobility.
* Evaluation of different multi-modal strategies for commuters
* Testing protocols and applications on different scales
* On-board routing system to provide scenarios with different levels of congestion to test different re-routing algorithms. 
* Test optimisation algorithms for 
  * main arterial road (e.g. green waves) 
  * emergency protocols (e.g. allow emergency vehicles to be prioritised)

# Topology
![LuST Topology](https://dl.dropboxusercontent.com/u/6655851/LuST_Topology.png)

# LuST Scenario in numbers
## Topology
![Topology](https://dl.dropboxusercontent.com/u/6655851/Topology.png)
## Intersections
![Intersections](https://dl.dropboxusercontent.com/u/6655851/Intersections.png)
## Inductive Loops
![Inductive Loops](https://dl.dropboxusercontent.com/u/6655851/IndLoops.png)
## Traffic Demand over a day
![Traffic demand over a day](https://dl.dropboxusercontent.com/u/6655851/Traffic_Demand.png)
## Bus Routes
![Bus Routes](https://dl.dropboxusercontent.com/u/6655851/Buses.png)
## Distribution of the trip duration 
![Distribution of the trip duration](https://dl.dropboxusercontent.com/u/6655851/distr_trip_duration.png)
## Distribution of the average speed of the trips 
![Distribution of the average speed of the trips](https://dl.dropboxusercontent.com/u/6655851/distr_avg_speed_trips.png)

