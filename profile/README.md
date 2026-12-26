# Last-Mile Campus Delivery Robot · Purdue University Northwest

A student team building a small delivery cart that carries food, school supplies and parcels between buildings on the PNW Hammond campus. First route: **Student Union and Library → Calumet Hall**.
The cart has two driven wheels, two casters at the back and two small wheels in front that keep it from tipping. The design
is current but not ready to build, and no cart exists yet.
MVP by May 2027: autonomous driving on one route plus adaptive, time-sensitive rerouting.

| Repo | What it is |
| --- | --- |
| [campus-delivery-robot](https://github.com/pnw-delivery-robot/campus-delivery-robot) | the cart: params, build123d CAD, the Unity campus simulator, ROS 2 Jazzy code for the real cart, project log, wiki |
| [rerouting](https://github.com/pnw-delivery-robot/rerouting) | adaptive time-sensitive rerouting (senior design) |
| [perception](https://github.com/pnw-delivery-robot/perception) | detector training and evaluation, LiDAR-camera fusion |
| [firmware](https://github.com/pnw-delivery-robot/firmware) | motor controller settings and bench tests, e-stop, power |
| [modeling-for-drivetrain](https://github.com/pnw-delivery-robot/modeling-for-drivetrain) | what the drive motors must deliver, worked out in MATLAB |

New here? Start with the [wiki](https://github.com/pnw-delivery-robot/campus-delivery-robot/wiki).
Everything is Apache-2.0. Simulation results are labelled "simulation only".
