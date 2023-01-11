# Traffic Simulation 
## [ D R A F T ] &nbsp; [ U N D E R &nbsp; P R O G R E S S ]

## Goal
Simulate a traffic-system with diverse traffictypes like 
* trackbounded traffic, 
* street traffic or 
* air traffic 

under the restriction to use only features of O3DE without using, if possible, direct scripting in C++ or Python or Lua.
The moving objects should run under control of an automatically intelligence. The speeds are given by signs at the track or by user input.

## Annotation
This all isn't perfect. The reaseon to write this, is to document for me a way to reach the goal. 
Because I'm new to O3DE (January 2023) there where any questions that seems to be trivial to experts, but they where basically for me as a O3DE newbe. 

My knowleges about english language aren't as deep as they should, so please, you are welcome to bring the things I wrote to a good verbalism, if necessary, so all english speaking folkes may read and understand it well. A cupple of words is translated with the Leo-Dictionary from german to english.

## Basic approaches
### Vehicle
A vehicle is a inseparable group of vehicle parts. 

### Vehicle part
A vehicle part may be a coupler, a storage area, a chassis, a vehicle body, a traction unit, a steering unit, ...

### Vehicle compounding
A vehicle compounding is a chain of vehicles. The links of the chain where compounded by specially vehicle parts, here called coupling.

`_**ToDo:**_`

`By thinking a while there will be the question about which vehicle part appoints the location of the vehicle (position, direction, ...) in the world?`

### Traction unit
From the sight at motion is the traction unit a system of vehicle parts that brings the summarized directed power to moving region in the designated direction.

For instance consists street vehicles of driving axle with engine and gear unit. The engine gives the power and the gear unit transmits it to the driving axle, which brings it to the street. The driving axle knows only two direction of moving: forward and backward. The change of driving direction will be realised by a steering mechanism.

Rail vehicles don't have a steering mechanism. The change of driving direction is narrated by the track over the bogies. One (may be more or all?) of the bogies are driven by the traction unit.
 
Air vehicles are similary to street vehicles, but they have the third moving direction up and down. Of course they have the capabillity of horizontal or vertical gradients, but this will lead to flying left and right or up and down. While starting or landing the first respectively last time the air vehicle behaves like a street vehicle or rail vehicle.

### Steering unit
Mit Hilfe einer Lenkung wird eine Richtungsänderung bewirkt.

### Storage area
The storage area defines the kind of freight and how much of it may be loaded. Basically there are three kinds of freight: unit load, bulk load and fluid load. A specially unit load is a container, which is it self a storage area.

## Free moving space
The free moving space of vehicles may be restricted to lanes, which are the traces followed by the vehicles and vehicle groups.