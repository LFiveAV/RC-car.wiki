Listed are the HW components of RC car.

* Jetson TX2
  * number: 1
  * model: Jetson TX2
  * requirements: Preferred to be placed in the center. Needs to be easily connected to other components.

* Arduino Nano
  * number: 4
  * model: Arduino Nano
  * requirements: Three arduino are used to communicate with ultra-sonic sensors and to trasfer data to TX2. Three Arduino boards should be master-slave layout(1 master, 2 slaves). One arduino is used to control H-bridge.

* H-bridge
  * number: 1
  * model: L298 motor driver
  * requirements: Used to control DC motor. Connected to DC motor and one arduino board.
 
* IMU
  * number: 1
  * model: Adafruit 9-DOF Absolute Orientation IMU Fusion Breakout - BNO055
  * requirements: Preferred to be placed in the gravity center. Needs to be mounted tightly.

* USB-hub
  * number: 1
  * model: 
  * requirements: Connected to GPS, camera, lidar, one arduino.

* ZED camera
  * number: 1
  * model: ZED camera, https://www.stereolabs.com/zed/
  * requirements: Connected to USB-hub

* Lidar
  * number: 1
  * model: RPLIDAR A2
  * requirements: Preferably on top the car. Connected to USB-hub.

* GPS
  * number: 1
  * model: Adafruit Ultimate GPS Breakout, https://www.adafruit.com/product/746
  * requirements: Connected to USB-hub.

* Ultra-sonic sensor
  * number: 10
  * model: HC - SR04
  * requirements: Connected to arduino. Mount to the front, side and rear of the car. Preferably to be mounted as low as possible.
