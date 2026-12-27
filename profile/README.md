# Last-Mile Campus Delivery Robot · Purdue University Northwest

We are a student team building a small cart that carries food, school supplies and parcels between buildings on the PNW Hammond
campus. A person walks beside it. The first route is **the Student Union and Library (SULB) → Calumet Hall**, about 325 m on the map.

We also use the project to try new technology in the open. When someone says "I think this could work", we test it, and we
write down what happened even when it fails.

**Where we are (27 December 2026): no cart is built, and nothing has been bought or tried on real hardware.** There is a full
drawing of the cart, a model of the campus it drives in, and most of the software that makes it stop. The drawing is not ready to build.

![The cart as drawn on 26 December 2026](https://raw.githubusercontent.com/pnw-delivery-robot/campus-delivery-robot/main/cad/renders/cart_iso.png)

## Find what you need

| I want to know | Read |
| --- | --- |
| what we are building, and why this way | [The goal](https://github.com/pnw-delivery-robot/campus-delivery-robot/blob/main/docs/GOAL.md) |
| how one delivery works, and what happens when something fails | [How the robot works](https://github.com/pnw-delivery-robot/campus-delivery-robot/blob/main/docs/how-it-works.md) |
| how the cart is made, why each part was picked, and why it isn't ready to build | [The cart, explained](https://github.com/pnw-delivery-robot/campus-delivery-robot/blob/main/docs/cart-explained.md) |
| what works today, with the evidence | [What works today](https://github.com/pnw-delivery-robot/campus-delivery-robot#what-works-today) |
| what comes next | [Roadmap](https://github.com/pnw-delivery-robot/campus-delivery-robot/blob/main/docs/roadmap.md) |
| how to set up my computer, and who does what | [The wiki](https://github.com/pnw-delivery-robot/campus-delivery-robot/wiki) |

## The cart in short

| | |
| --- | --- |
| Wheels | two driven wheels, two casters at the back, and two small wheels in front that keep it from tipping |
| Size and weight | 760 × 554 × 868 mm, about 22.5 kg empty. Both come from the drawing; nothing has been weighed |
| Carries | up to 5 kg |
| Speed | 0.55 m/s when it drives itself (a slow walk), 0.60 m/s at most |
| Runs for | about 2.4 hours on one charge, worked out on paper |
| Raspberry Pi 5 | routing, the controller, the motors, and stopping for people and curbs |
| Emergency stop button | cuts the motors' power without asking any computer |
| Jetson Orin Nano Super | the AI only: naming what the camera sees. The cart must stop safely with it switched off |

These numbers live in [`params/cart.yaml`](https://github.com/pnw-delivery-robot/campus-delivery-robot/blob/main/params/cart.yaml).
If this page and that file disagree, the file is right.

## The repositories

| Repository | What is in it | How far it is |
| --- | --- | --- |
| [campus-delivery-robot](https://github.com/pnw-delivery-robot/campus-delivery-robot) | the cart itself: numbers, drawing (CAD), the campus in Unity, the robot's own software (ROS 2), the project log and the wiki | the drawing is checked on the computer only; driving works in simulation, with two cart tests still failing |
| [rerouting](https://github.com/pnw-delivery-robot/rerouting) | picking a faster way when a path is slow at that time of day (Andre's senior design). It uses averages of earlier trips, not AI | a plan, with the first code in an open pull request; the cart doesn't change its route yet |
| [perception](https://github.com/pnw-delivery-robot/perception) | teaching the camera to recognise things, and scoring how well the cart sees | a plan and the rules; no trained model yet. The code that stops the cart is in campus-delivery-robot |
| [firmware](https://github.com/pnw-delivery-robot/firmware) | the motor controller's settings, bench tests, emergency stop and power | a plan; it fills up when the first motor is on a bench |
| [modeling-for-drivetrain](https://github.com/pnw-delivery-robot/modeling-for-drivetrain) | how strong the drive motors must be, worked out in MATLAB (Thomas) | a study of its own; the cart's current motor numbers are in `params/cart.yaml` |

## What still has to happen

The first working version is due in May 2027: driving itself on the first route, and picking another path when one is slow.
Before that, someone has to walk the route with a ruler, the open questions on the motor shaft, brakes and front wheels need a bench
test, and Purdue has to allow the cart on its walks. Nobody has asked yet.

A result from a simulator is always marked "simulation only". It helps us find mistakes, and it never proves that the real cart works.

Everything here is under the Apache-2.0 licence. Want to help? Start with the
[contributing guide](https://github.com/pnw-delivery-robot/.github/blob/main/CONTRIBUTING.md).
