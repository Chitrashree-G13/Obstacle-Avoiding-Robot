## Obstacle Avoiding Robot using Arduino Uno

## Overview

This project is an autonomous obstacle-avoiding robot built using an Arduino Uno, an HC-SR04 ultrasonic sensor, a motor driver shield, DC motors, a servo motor, and a battery pack. The robot continuously detects obstacles in front of it and automatically changes its direction to move through the path with the most available space.

## Features

* Autonomous obstacle detection
* Automatic path selection
* Real-time distance measurement using an ultrasonic sensor
* Servo-based scanning of left and right directions
* Battery-powered operation
* Simple and cost-effective robotic navigation

## Components Used

* Arduino Uno
* HC-SR04 Ultrasonic Sensor
* L298N/L293D Motor Driver Shield
* Servo Motor (SG90)
* DC Gear Motors
* Robot Chassis
* Wheels
* Battery Pack
* Connecting Wires

## Working Principle

1. The ultrasonic sensor continuously measures the distance to obstacles.
2. If no obstacle is detected, the robot moves forward.
3. When an obstacle is detected within the threshold distance, the robot stops and moves backward slightly.
4. The servo motor rotates the ultrasonic sensor to scan both the left and right sides.
5. The Arduino compares the available space in both directions.
6. The robot turns toward the side with more free space and continues moving.
7. This process repeats continuously for autonomous navigation.

## Technologies Used

* Arduino IDE
* Embedded C / Arduino Programming
* Ultrasonic Distance Sensing
* Servo Motor Control

## Repository Contents

* `Obstacle_Avoiding_Robot.ino` – Arduino source code
* `Obstacle_Avoiding_Robot_circuit_diagram.png` – Circuit diagram
* `Model_of_OAR.docx` – Robot model image

## Applications

* Autonomous mobile robots
* Educational robotics
* Obstacle avoidance systems
* Beginner Arduino and embedded systems projects

## Future Improvements

* Bluetooth or Wi-Fi control
* GPS-based navigation
* Camera and AI-based object detection
* Line-following and obstacle avoidance combination
* Battery monitoring system

## Author

**Chitrashree G**
