# Traffic Simulation [ D R A F T ]

## Goal
Simulate a traffic-system with diverse traffictypes like 
* trackbounded traffic, 
* street traffic or 
* air traffic 

under the restriction to use only features of O3DE without using, if possible, direct scripting in C++ or Python or Lua.
The moving objects should run either under control of an automatically intelligence. 
The speeds are given by signs at the track or by user input.

## Annotation
This all isn't perfect. The reaseon to write this, is to document a way to reach the goal. Becaus I'm new to O3DE there where any questions that seems to be trivial to experts, but they where basically for me. 
My knowleges about english language are not as deep as they should, so please, you are welcome to bring the things I wrote to a good verbalism, if necessary, so all english speakong folkes may read it well.

## Basic approaches
### Vehicle
A vehicle is a inseparable group of vehicle parts. 

### Vehicle part
A vehicle part may be a coupler, a storage area, a chassis, a vehicle body, a traction unit, a ateering unit, ...

### Vehicle compounding
A vehicle compounding is a chain of vehicles. The links of the chain where compounded by specially vehicle parts, here called coupling.

ToDo: By thinking a while there will be the question about which vehicle part appoints the location of the vehicle (position, direction, ...) in the world?

### Traction unit
From the sight at motion is the traction unit a system of vehicle parts that brings the summarized directed power to moving region in the designated direction.

For instance consists street vehicles of driving axle with engine and gear unit. The engine gives the power and the gear unit transmits it to the driving axle, which brings it to the street. The driving axle knows only two direction of moving: forward and backward.

Bei Schienenfahrzeugen gibt es keine eigene Lenkung. Diese wird mit Hilfe von Drehgestellen und einer Schienenführung umgesetzt. Die Antriebsachse ist hier das so genannte Drehgestell.

Bei Luftfahrzeugen wird die Analyse etwas komplexer. Denn bis zum möglichen Abheben bewegt sich das „Fahrzeug“ als Fahrzeug auf Rädern, vielleicht sogar entlang einer Schiene.

### Lenkung
Mit Hilfe einer Lenkung wird eine Richtungsänderung bewirkt.

### Laderaum
Der Laderaum legt nur fest, welche Ladegutart und wieviel davon geladen werden kann. Man unterscheidet grundsätzlich in Stückgut, Schüttgut und Flüssigkeiten. Ein spezielles Stückgut ist dabei ein Container, der selbst wieder ein Laderaum sein kann.

## Bewegungsraum
Die Bewegungsfreiheit von Fahrzeugen kann durch Fahrwege eingeschränkt werden. Dann
Fahrwege sind die „Spuren“, denen Fahrzeuge bzw. Fahrzeugverbände folgen.

