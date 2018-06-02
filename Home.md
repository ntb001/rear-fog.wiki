# Accord Rear Fog Light

The goal is to add a [Euro-spec rear fog light](https://en.wikipedia.org/wiki/Automotive_lighting#Rear_fog_lamps) to my Accord. This involves replacing the lighting/turn-signal stalk, adding the rear fog indicator to the instrument panel, adding a light to the rear reflector, and connecting the switch to the light and indicator.

## Hardware
* 2013 Honda Accord Coupe EX-L V6 AT w/o Nav
* Switch Assy., Lighting & Turn Signal (P/N 35255T2AH41)
* [Arduino UNO](https://store.arduino.cc/usa/arduino-uno-rev3)
* [Seeed CAN BUS Shield](https://www.seeedstudio.com/CAN-BUS-Shield-V2-p-2921.html)
* [exLED LED Reflector](http://www.exledusa.com/exledusa-pre-made-custom-led-reflector-for-honda-accord-coupe-9th-generation.html) or [make your own](http://www.youtube.com/watch?v=aDvkd2vtgwA)

## Software
* [Arduino IDE](https://www.arduino.cc/en/Main/Software) or [compile from source](https://github.com/arduino/Arduino/wiki/Building-Arduino)
* [CAN BUS Shield Library](https://github.com/Seeed-Studio/CAN_BUS_Shield)
* [Debouncing Library](https://github.com/thomasfredericks/Bounce2)
* [Fritzing](http://fritzing.org/home/) schematic drawing tool (optional)

## Sub-projects
1. [Replacing the stalk](Stalk)
2. [Learning the CAN codes](Can-bus)
3. [Installing the instrument panel indicator](Instrument-panel)
4. [Installing the light/reflector](Reflector)
5. [Final controller](Controller)
