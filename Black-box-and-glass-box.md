Definition ( version 1.3) : Design a tank that is gesture controlled, electrically well insulated, is safe with enough space to store missiles and easy to use, with specific number of gestures, limited range of wireless transmission, limited size of the tank and limited line of sight with features auto location of target, sense of temperature and humidity (detection), image modulation, the body must be fire resistant and has to be build in an affordable range of price.

## black box

![](![screenshot 12](https://user-images.githubusercontent.com/46953458/52635029-c55fe100-2eee-11e9-96bb-ccfb95d7c564.png))

## Function structure:
functions|uses 
-|-
sensors|collection of data, data transmission, data reception & data processing
sensors in locomotion|sensor IR, transmission of signals & proper locomotion
coding of programs|insertion of codes, auto-location of targets, codes for fixing the targets & code for launching missiles
movement of missile launching unit|vertical movement(upward and downward), horizontal movement(left and right) & free angle movement 

## Functions and user interaction:
Function|user interaction
data collection:
user actions|system behavior
-|-
data input|data collection(humidity,imaging etc)
sensors in locomotion|
coding of programs|
movement of the missile launching unit|

## Glass box:

![screenshot 14](https://user-images.githubusercontent.com/46953458/52637306-e4617180-2ef4-11e9-81e8-6bd6fbbb154b.png)

## Morphological chart:
Functions|means 1| means 2|means 3
-|-|-|-
sensors|sensors|on-line nitrogen analyzers| triggering configured scenes
locomotion|chain drives|normal wheels|
coding|raspberry pi|aurdino|Onion Omega2Plus
movement of missile launching unit|Ring laser gyroscope|Flux switching alternator|Electronic counter-countermeasure
          
