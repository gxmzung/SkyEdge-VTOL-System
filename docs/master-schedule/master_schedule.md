# SkyEdge Master Schedule

## Project Goal

KRAC 2026 VTOL Rescue Mission Demonstration

---

# Phase 1 - System Setup

| Task | Owner | Deadline | Status |
|---|---|---|---|
| GitHub repository setup | 이영준 | 05-12 | DONE |
| Folder structure setup | 이영준 | 05-12 | DONE |
| HW/SW interface definition | 이영준 | 05-13 | IN PROGRESS |
| PX4 SITL environment | SW Team | 05-15 | TODO |
| ROS2 DDS communication test | SW Team | 05-16 | TODO |

---

# Phase 2 - Mission Device

| Task | Owner | Deadline | Status |
|---|---|---|---|
| Winch 3D print v1 | HW Team | 05-18 | TODO |
| Gyro balancing test | HW Team | 05-20 | TODO |
| Servo gripper test | HW Team | 05-20 | TODO |
| ESP32 PWM control | Control Team | 05-22 | TODO |

---

# Phase 3 - Vision & Recognition

| Task | Owner | Deadline | Status |
|---|---|---|---|
| YOLO dataset collection | Vision Team | 05-25 | TODO |
| ArUco marker test | Vision Team | 05-26 | TODO |
| D435i outdoor test | Vision Team | 05-27 | TODO |
| Bounding box alignment test | Vision Team | 05-28 | TODO |

---

# Phase 4 - Flight Integration

| Task | Owner | Deadline | Status |
|---|---|---|---|
| Offboard control integration | SW Team | 06-01 | TODO |
| VTOL transition tuning | Control Team | 06-05 | TODO |
| RTL failsafe verification | PX4 Team | 06-06 | TODO |
| Flight log analysis | SW Team | 06-08 | TODO |

---

# Phase 5 - Final Integration

| Task | Owner | Deadline | Status |
|---|---|---|---|
| Full mission simulation | All Team | 06-10 | TODO |
| Rescue mission integrated test | All Team | 06-15 | TODO |
| Final system tuning | All Team | 06-18 | TODO |
| Competition preparation | All Team | 06-20 | TODO |

---

# Current Critical Issues

1. Winch vibration during descent
2. Back-transition altitude loss
3. Mission device stabilization
4. Outdoor depth camera reliability

---

# Weekly Review Rules

- Every issue must have:
  - status
  - owner
  - evidence
  - next action

- Every experiment must upload:
  - image
  - log
  - result summary

- Every major change requires:
  - commit
  - PR review
  - test verification

