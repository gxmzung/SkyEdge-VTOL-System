# SkyEdge Software Implementation Level Review

## 1. 문서 정보

| 항목 | 내용 |
|---|---|
| 작성자 | 소프트웨어팀 이영준 |
| 작성일 | 2026-05-12 |
| 분석 대상 | Paichai-SkyEdge/skyedge-vtol-ws, vtol-vision, SkyEdge |
| 목적 | 공식 소프트웨어 레포의 실제 구현 수준 판단 |

---

## 2. 분석 요약

SkyEdge 소프트웨어는 단순 아이디어 단계가 아니라, 일부 핵심 구조가 실제 코드로 구현되어 있다.

특히 `skyedge-vtol-ws` 레포에서는 PX4/ROS2 기반 VTOL 제어 구조, Offboard 제어, 상태 머신, trajectory planner, launch 구조가 확인되었다.

다만 비전 노드와 정밀착륙/임무수행 로직은 현재 문서상 구현 예정 또는 확장 인터페이스 단계로 판단된다.

---

## 3. 구현 수준 판정표

| 항목 | 판정 | 내용 |
|---|---|---|
| GitHub 관리 체계 | 구현 완료 | 라벨, 마일스톤, 이슈, 프로젝트 보드 생성 |
| 공식 레포 분석 | 1차 완료 | 공식 레포 3개 클론 및 커밋 확인 |
| PX4/ROS2 메인 구조 | 실제 구현 있음 | `waypoint_nav_node.py` 확인 |
| Offboard 제어 | 실제 구현 있음 | `OffboardControlMode`, `TrajectorySetpoint`, `VehicleCommand` 사용 확인 |
| 상태 머신 | 실제 구현 있음 | `IDLE → ARMING → TAKEOFF → TRANSITION_TO_FW → NAVIGATE → ...` |
| 시뮬레이션 런치 | 실제 구현 있음 | `sim_launch.py`에서 주요 노드 실행 구조 확인 |
| Trajectory Planner | 구조 있음 | `trajectory_planners` 패키지 존재 |
| Mission Executor | 인터페이스 단계 | `mission_executor/base.py` 중심 |
| Precision Landing | 인터페이스 단계 | `precision_landing/base.py` 중심 |
| YOLO Vision Node | 추가 확인 필요 | 문서상 구현 예정으로 표시 |
| ArUco Vision Node | 추가 확인 필요 | 문서상 구현 예정으로 표시 |
| 테스트 구조 | 구조 있음 | `test/contract`, `test/unit`, `test/integration` 존재 |

---

## 4. 세부 판단

### 4-1. PX4/ROS2 제어

`waypoint_nav_node.py`에서 PX4 메시지 타입을 직접 사용한다.

확인된 메시지:

- `OffboardControlMode`
- `TrajectorySetpoint`
- `VehicleCommand`
- `VehicleLocalPosition`
- `VehicleStatus`
- `VehicleLandDetected`

따라서 PX4 Offboard 제어를 위한 기본 구조는 실제 구현된 것으로 판단한다.

---

### 4-2. 상태 머신

확인된 상태:

- IDLE
- ARMING
- TAKEOFF
- TRANSITION_TO_FW
- NAVIGATE
- TRANSITION_TO_MC
- LAND
- LANDING_CONFIRM
- FAILSAFE_LAND
- DONE

이는 단순 함수 수준이 아니라, VTOL 임무 흐름을 상태 기반으로 관리하려는 구조다.

---

### 4-3. 시뮬레이션 런치 구조

`sim_launch.py`는 다음 노드를 함께 실행하도록 구성되어 있다.

- `waypoint_nav_node`
- `yolo_detect_node`
- `aruco_detect_node`

이는 제어와 비전을 같은 ROS2 launch 체계 안에서 통합하려는 구조로 볼 수 있다.

---

### 4-4. 비전 노드

문서상 `yolo_detect`, `aruco_detect`는 구현 예정으로 표시되어 있다.

따라서 파일 존재만으로 실제 구현 완료라고 판단하면 안 된다.

다음 단계에서 코드 내부를 확인해야 한다.

확인할 파일:

- `src/vtol_vision/src/yolo_detect_node.py`
- `src/vtol_vision/src/aruco_detect_node.py`

---

## 5. 냉정한 결론

현재 SkyEdge 소프트웨어는 다음과 같이 판단한다.

| 영역 | 현재 단계 |
|---|---|
| PX4/ROS2 제어 | 실제 구현 단계 |
| 상태 머신 | 실제 구현 단계 |
| 경로/궤적 계획 | 구조 구현 단계 |
| 비전 인식 | 추가 확인 필요 |
| 정밀착륙 | 인터페이스 단계 |
| 임무장치 제어 | 아직 별도 연동 필요 |
| 전체 통합 | 초기 통합 구조 단계 |

---

## 6. 다음 작업

1. `yolo_detect_node.py` 내부 구현 확인
2. `aruco_detect_node.py` 내부 구현 확인
3. `trajectory_planners` 구현 수준 확인
4. `mission_executor`가 실제 임무장치와 연결되는지 확인
5. `precision_landing`이 실제 ArUco pose와 연결되는지 확인
6. Docker 기반 시뮬레이션 실행 확인
7. `ros2 topic list`로 실제 DDS 토픽 확인
8. PX4 SITL에서 Offboard 모드 진입 확인

