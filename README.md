# Four Servo Motors Using Arduino

## Introduction

In this task, I built a simple Arduino circuit that controls four servo motors at the same time. I used Tinkercad to connect the components, write the code, and test the simulation.

The motors were required to complete a sweep movement for about two seconds, then stop at 90 degrees.

## Task Objective

The goal was to:

1. Connect four servo motors to an Arduino Uno.
2. Make all four motors move together.
3. Complete the sweep in about two seconds.
4. Stop all motors at 90 degrees.

## Components

- Arduino Uno R3
- Four micro servo motors
- Small breadboard
- Jumper wires
- Tinkercad Circuits

## Connections

Each servo signal pin was connected to a different Arduino digital pin.

| Servo Motor | Arduino Pin |
|---|---:|
| Servo 1 | Pin 3 |
| Servo 2 | Pin 5 |
| Servo 3 | Pin 6 |
| Servo 4 | Pin 9 |

The power pins of the motors were connected to the positive breadboard rail.

The ground pins were connected to the negative breadboard rail.

The positive rail was connected to Arduino 5V, and the negative rail was connected to Arduino Ground.


## Circuit

A screenshot that shows the completed circuit:

![Circuit](circuit.png)

## Code

The full Arduino code file:

[`four_servo_motors.ino`](four_servo_motors.ino)


![Code](code.png)

## Simulation Video

This video shows the four servo motors completing the required movement in the task:

[Watch the simulation video](servo_simulation.mp4)

## Result

The simulation worked successfully. All four servo motors moved together, completed the sweep in 2 seconds, and stopped at 90 degrees.
