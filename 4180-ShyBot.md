# Welcome to our class project for ECE 4180 - Embedded System Design!
Class taught by Professor James Hamblen at Georgia Institute of Technology. 

## Background: 
Working on the project are Angad (Angi) Chahal with Wenzheng (Shawn) Sun. We had a few classes together in the past and started working in the same group in the Fall of 2018 for ECE 3882 - Junior Design. Both graduating team members were fond of using the Pi in previous labs and wanted to incorporate a moving aspect to the project. 

## Project Info:
Our proposal was the following. We wanted to create a moving robot with facial detection. If a face was detected, the robot will move AWAY from the face. The micro-controller used was a Pi 3 along side with the Pi Cam for the facial detection. The Pi Cam was mounted on 2 servos in order to give it a wide range of motion. The Pi cam can look up, down, left, right, and anywhere in-between due to the 2 servos. Once the robot detects a face, it will spin 180°, and move away from the incident area at an increased rate of speed. Once the robot moves an appropriate distance from the face it will stop, and using the servos it will turn around and see if the face is still in frame. If it is, it will continue to move away from the incident area. If it does not detect the face, the body will spin 180° (now facing frontwards) and continue on its original path. Power was sourced through the Raspberry PI 3.3v and a 5V 2A barrel jack to power the motors. 

All parts used are included below. 

### Hardware:
Raspberry Pi 3 - $35
https://www.adafruit.com/product/3775?src=raspberrypi

Raspberry Pi Cam - $30
https://www.adafruit.com/product/3099?src=raspberrypi

A Pair of DC Motors - $5
https://www.sparkfun.com/products/13302

5V 2A Barrel Jack - $6
https://www.sparkfun.com/products/12889

2 Servos - $19 each
https://www.sparkfun.com/products/11884

Dual H-Bridge - $5.50
https://www.sparkfun.com/products/14450

A pair of wheels - $3
https://www.sparkfun.com/products/13259

Shadow Bot - $13
https://www.sparkfun.com/products/13301

1 Bread Board - Not priced

4 AA Batteries - Not priced 

**Total Hardware Price:**

Approximately $135.5

### Software
We used python with the pi. RPi.GPIO was used over the newer  Pigpio as we found more libraries to aid us. 
Python Image Library (PIL) was used in order to detect color properly. The code can be easily manipulated to detect other colors.  

Pins were regular GPIO pins, but we used software to convert them to PWM pins. We had to control 2 dc motors and 2 servos. 