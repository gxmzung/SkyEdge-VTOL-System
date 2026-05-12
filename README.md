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

---

## Team Operation Rules

### GitHub Usage

- Issues: 해야 할 일 / 막힌 일 / 담당자 관리
- Projects: 전체 일정표 및 진행 상태 관리
- Pull Requests: 코드 병합 전 리뷰
- Commits: 실제 수정 기록
- docs/test-logs: 실험 사진, 영상, 로그 기록
- docs/meeting-notes: 회의 결정사항 기록
- docs/master-schedule: 전체 마스터 일정 관리
- docs/templates: 회의록, 실험기록지, 수기기록지 양식

### Required Record Rule

Every task must leave at least one of the following records:

1. GitHub Issue comment
2. Commit
3. Test log
4. Meeting note
5. Experiment record
6. Photo or video evidence

