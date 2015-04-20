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
| | LuSTScenario.net.xml |
| --- | --- |
| Area | 155.95 km2 |
| Total nodes | 2,376 |
| Total edges | 5,969 |
| Total length edges | 931.11 km |
| Total length lanes | 1,571.4 km |
| Edges with 1 lane | 3,944 |
| Edges with 2 lanes | 1,188 |
| Edges with 3 lanes | 764 |
| Edges with 4 lanes | 78 |

## Polygons
![LuST Polygons](https://dl.dropboxusercontent.com/u/6655851/LuST_Polygons.png)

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
![Traffic demand over a day](https://dl.dropboxusercontent.com/u/6655851/Traffic_Demand.png)

## Bus Routes
The edges in red represent the area covered by the bus routes.
![Coverage of the bus routes](https://dl.dropboxusercontent.com/u/6655851/bus_coverage.png)

| | LuSTScenario.busStops.xml and LuSTScenario.duarouter.busLines.rou.xml |
| --- | --- |
| Number of lines | 38 |
| Bus stops | 563 |
| Buses per day | 2,336 |

## Distribution of the trip duration 
![Distribution of the trip duration](https://dl.dropboxusercontent.com/u/6655851/distr_trip_duration.png)

## Distribution of the average speed of the trips 
![Distribution of the average speed of the trips](https://dl.dropboxusercontent.com/u/6655851/distr_avg_speed_trips.png)

