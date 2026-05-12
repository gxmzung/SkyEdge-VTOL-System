# SkyEdge VTOL System

KRAC 2026 VTOL Rescue Mission Platform

## Overview

SkyEdge is a Lift+Cruise VTOL rescue platform developed for the Korea Robot Aircraft Competition (KRAC).

The system consists of:

- PX4-based VTOL flight controller
- ROS2 companion computer system
- Vision-based rescue mission device
- LTE-based GCS monitoring system
- Winch and balancing rescue mechanism

## Key Features

- VTOL transition flight
- ROS2 + PX4 Offboard control
- YOLO/OpenCV-based target detection
- ArUco precision landing
- ESP32-based mission device control
- Active gyro balancing system
- LTE telemetry & monitoring

## System Architecture

- Flight Controller: Pixhawk 6X
- Companion Computer: Jetson Orin Nano
- Mission Computer: RDK X5
- Mission MCU: ESP32

## Development Stack

- Ubuntu 22.04
- ROS2 Humble
- PX4 Autopilot
- Gazebo SITL
- OpenCV
- YOLO
- Micro XRCE-DDS

## Current Status

Work in progress.

Main ongoing tasks:
- VTOL transition tuning
- Winch motion stabilization
- Vision-based target alignment
- Mission device balancing

## Contributors

SkyEdge Team
Paichai University
