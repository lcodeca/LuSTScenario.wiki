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
![LuST Topology](https://github.com/lcodeca/LuSTScenario/wiki/Changelog/img/LuST_Topology.png)

# LuST Scenario in numbers
## Topology
| | LuSTScenario.net.xml |
| --- | --- |
| Area | 155.95 km2 |
| Total nodes | 2,372 |
| Total edges | 5,969 |
| Total length edges | 931.12 km |
| Total length lanes | 1,571.4 km |
| Edges with 1 lane | 3,944 |
| Edges with 2 lanes | 1,188 |
| Edges with 3 lanes | 764 |
| Edges with 4 lanes | 78 |

## Polygons
![LuST Polygons](https://github.com/lcodeca/LuSTScenario/wiki/Changelog/img/LuST_Polygons.png)

| | LuSTScenario.poly.xml |
| --- | --- |
| Total | 14,171 |
| Buildings | 13,553 |
| Parking lots | 618 |

## Intersections
| | LuSTScenario.net.xml |
| --- | --- |
| Roundabouts | 39 |
| Total junctions | 4,341 |
| Traffic lights | 203 |
| Unregulated | 16 |
| Priority | 1,914 |
| Internal | 1,969 |
| Dead end | 239 |

## Inductive Loops
| | LuSTScenario.indLoops.xml |
| --- | --- |
| Total number | 3,161 |
| Highways | 94 |
| Highway ramps | 225 |
| Intersections | 2,842 |

## Traffic Demand over a day
![Traffic demand over a day](https://github.com/lcodeca/LuSTScenario/wiki/Changelog/img/TrafficDemand24h.png)

## Bus Routes
The edges in red represent the area covered by the bus routes.
![Coverage of the bus routes](https://github.com/lcodeca/LuSTScenario/wiki/Changelog/img/LuST_busCoverage.png)

| | LuSTScenario.busStops.xml and LuSTScenario.duarouter.busLines.rou.xml |
| --- | --- |
| Number of lines | 38 |
| Bus stops | 563 |
| Buses per day | 2,336 |

## Distribution of the trip duration 
![Distribution of the trip duration](https://github.com/lcodeca/LuSTScenario/wiki/Changelog/img/DistrTripDuration.png)

## Distribution of the average speed of the trips 
![Distribution of the average speed of the trips](https://github.com/lcodeca/LuSTScenario/wiki/Changelog/img/DistrAvgSpeed.png)

## Summary REPORT from the SUMO 0.23.0 simulations 
###[LuSTScenario.complete.mobility.sumo.cfg](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.complete.mobility.sumo.cfg)
```
Performance:  
    Duration: 7103273ms  
    Real time factor: 14.078  
    UPS: 24237.560066  
Vehicles:  
    Inserted: 221274  
    Running: 106  
    Waiting: 0  
    Teleports: 245 (Collisions: 6, Jam: 114, Yield: 49, Wrong Lane: 76)  
  Emergency Stops: 20  
```

###[LuSTScenario.internal.mobility.sumo.cfg](https://github.com/lcodeca/LuSTScenario/blob/master/scenario/LuSTScenario.internal.mobility.sumo.cfg)
```
Performance:
    Duration: 10543146ms
    Real time factor: 9.48483
    UPS: 20527.818642
Vehicles:
    Inserted: 295979
    Running: 375
    Waiting: 0
    Teleports: 795 (Collisions: 8, Jam: 229, Yield: 132, Wrong Lane: 426)
  Emergency Stops: 19
```
