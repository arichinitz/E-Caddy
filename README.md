# E-Caddy

**1st place, CIJE Innovation Day 2025 · NFTE World Series of Innovation submission**

A smart golf bag that uses GPS to measure the golfer's distance to the hole, then recommends a club by pushing it up out of the bag with a linear actuator, based on the golfer's own distance for each club.

Built during my sophomore year with Sam Cotliar (bag build), Jack Horowitz (slides and website), and Daniel Lerner (3D printing and laser cutting). I did the wiring and code. Team site: [jhorowitz54.wixsite.com/e-caddy-2](https://jhorowitz54.wixsite.com/e-caddy-2)

## Problem
- Golf bags get disorganized, and golfers can't find the right club quickly.
- Newer golfers don't know which club to use for a given distance.
- Slow club selection adds to congestion on busy courses. We confirmed these pain points in an interview with a college golfer.

## Features
- **GPS distance:** distance from the bag to the current hole's pin, in yards, on an LCD
- **Pop-up club:** a linear actuator raises the recommended club
- **Personalized ranges:** recommendations use the golfer's own distances for each club
- **Hole tracking:** a button advances through all 18 holes

## Hardware
| Part | Role |
|---|---|
| Arduino Mega | Controller |
| GPS module (SoftwareSerial, pins 10/11, 9600 baud) [TODO: model] | Golfer position |
| 16×2 I2C LCD (address 0x27) | Hole number and distance |
| 2× linear actuators | One for the driver, one for the iron |
| H-bridge [TODO: model] | Drives the actuators (pins 29-39) |
| 2× buttons (pins 5, 7) | "Measure" and "next hole" |
| Golf bag, laser-cut and 3D-printed internal structure | LCD insert modeled in Fusion 360 (`LCD_insert.f3d`) |

## Software
- Arduino IDE, C++ (`TinyGPS++`, `LiquidCrystal_I2C`, `SoftwareSerial`, `Wire`)
- Fusion 360 for printed parts
- Code: [`ECaddyCodeOfficial.ino`](ECaddyCodeOfficial.ino)
- Video of the internal structure: [`ECaddyInternalStructure.mp4`](ECaddyInternalStructure.mp4)

## How it works
1. The pin coordinates for all 18 holes of the course are stored in the code.
2. Pressing the measure button reads the current GPS fix and computes the distance to the pin with the haversine formula, converted to yards.
3. Over the driver threshold (250 yd in the example profile), the driver actuator extends and retracts. Between 30 and 249 yd, the iron actuator does.
4. Pressing the next-hole button moves to the next hole. After hole 18 it resets to hole 1.

## How to use
1. Enter your club distances (`minDriverDist`, `minIronDist`, `maxIronDist`) and your course's hole coordinates in the code, then upload.
2. On each shot, press the red button to measure distance and raise the suggested club.
3. When the ball is in the hole, press the black button to advance to the next hole.

## Results
- GPS distance to the hole was accurate to within 5 yards.
- Won 1st place at CIJE Innovation Day 2025.

## Status
Working prototype with two club categories (driver and iron). Next steps:
- Larger bag to hold more clubs
- Logo printed on the bag fabric
