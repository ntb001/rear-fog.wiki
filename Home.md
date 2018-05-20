# Accord Rear Fog Light

The goal is to add a [Euro-spec rear fog light](https://en.wikipedia.org/wiki/Automotive_lighting#Rear_fog_lamps) to my Accord. This involves replacing the lighting and turn signal stalk, adding the rear fog indicator to the instrument panel, replacing the rear reflector with a light, and connecting switch to the light and indicator.

## Hardware
* 2013 Honda Accord Coupe EX-L V6 AT w/o Nav
* Switch Assy., Lighting & Turn Signal (P/N 35255T2AH41)
* [Arduino UNO](https://store.arduino.cc/usa/arduino-uno-rev3)
* [Seeed CAN BUS Shield](https://www.seeedstudio.com/CAN-BUS-Shield-V2-p-2921.html)
* [exLED LED Reflector](http://www.exledusa.com/exledusa-pre-made-custom-led-reflector-for-honda-accord-coupe-9th-generation.html)

## Software
* [Arduino IDE](https://www.arduino.cc/en/Main/Software) ([GitHub](https://github.com/arduino/Arduino/wiki/Building-Arduino))
* [CAN BUS Shield Library](https://github.com/Seeed-Studio/CAN_BUS_Shield) ([Documentation](http://wiki.seeedstudio.com/CAN-BUS_Shield_V2.0/))
* [Debouncing Library](https://github.com/thomasfredericks/Bounce2)

## Sub-projects
1. [Replacing the stalk](Stalk)
2. Learning the CAN codes
3. Installing the instrument panel indicator
4. Installing the light/reflector
5. Final controller
