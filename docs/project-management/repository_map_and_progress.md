# SkyEdge Repository Map and Software Progress

## 1. 문서 정보

| 항목 | 내용 |
|---|---|
| 작성자 | 소프트웨어팀 이영준 |
| 작성일 | 2026-05-12 |
| 문서 목적 | SkyEdge 공식 GitHub 레포와 개인 관리 레포의 역할 정리 |

---

## 2. 핵심 결론

SkyEdge 프로젝트는 이미 Paichai-SkyEdge 조직 GitHub에 공식 소프트웨어 레포가 존재한다.

따라서 `gxmzung/SkyEdge-VTOL-System` 레포는 메인 코드 저장소가 아니라, 개발관리/문서화/일정관리 허브로 사용한다.

---

## 3. 레포 역할 정리

| 구분 | Repository | 역할 |
|---|---|---|
| 메인 SW | https://github.com/Paichai-SkyEdge/skyedge-vtol-ws | PX4 / ROS2 / VTOL 통합 개발 |
| 비전 SW | https://github.com/Paichai-SkyEdge/vtol-vision | YOLO / ArUco / 카메라 인식 개발 |
| 팀 대표 | https://github.com/Paichai-SkyEdge/SkyEdge | 팀 전체 대표 자료 및 최종 산출물 |
| 개인 관리 | https://github.com/gxmzung/SkyEdge-VTOL-System | 일정, 회의록, 실험기록, HW/SW 인터페이스 관리 |

---

## 4. 공식 소프트웨어 레포

### 4-1. skyedge-vtol-ws

URL: https://github.com/Paichai-SkyEdge/skyedge-vtol-ws

역할:

- SkyEdge VTOL 메인 ROS2 워크스페이스
- PX4 / ROS2 / XRCE-DDS 연동
- VTOL 자율비행 통합 코드 관리
- SITL 및 시뮬레이션 기반 검증

의미:

- 실제 소프트웨어 개발 중심 레포
- 비행 제어, 경로, PX4 연동, ROS2 노드 통합 기준

---

### 4-2. vtol-vision

URL: https://github.com/Paichai-SkyEdge/vtol-vision

역할:

- 비전 인식 모듈 전용 레포
- YOLO 기반 객체 탐지
- ArUco / AprilTag 기반 마커 인식
- 카메라 입력 및 비전 토픽 처리

의미:

- 조난자 / 바구니 / 착륙 마커 인식 개발
- 비전 파트 성능 검증 및 실험 기록과 연결

---

### 4-3. SkyEdge

URL: https://github.com/Paichai-SkyEdge/SkyEdge

역할:

- SkyEdge 팀 전체 프로젝트 대표 레포
- 팀 소개, 문서, 통합 관리 가능성 있음
- 최종 산출물 정리용으로 활용 가능

---

## 5. 개인 관리 레포

### gxmzung/SkyEdge-VTOL-System

URL: https://github.com/gxmzung/SkyEdge-VTOL-System

역할:

- 소프트웨어팀 이영준이 구축한 개발관리 및 문서화 허브
- 회의록 관리
- 일정표 관리
- 실험 기록지 관리
- HW/SW 인터페이스 정리
- 공식 레포들의 진행 상황 연결

주의:

- 이 레포는 메인 코드 저장소가 아니다.
- 실제 코드 개발은 Paichai-SkyEdge 조직 레포를 기준으로 한다.
- 이 레포는 일정, 문서, 실험기록, 회의록, 개발관리 체계 정리를 담당한다.

---

## 6. 현재까지 구축한 관리 체계

현재 `gxmzung/SkyEdge-VTOL-System` 레포에 구축한 항목은 다음과 같다.

1. GitHub 로컬 레포 생성
2. 기본 폴더 구조 생성
3. README 초안 작성
4. HW/SW 인터페이스 문서 생성
5. 회의록 1개 생성
6. 테스트 로그 폴더 생성
7. Git 초기 커밋 완료
8. GitHub 원격 레포 연결
9. GitHub push 완료
10. Issues 15개 등록
11. GitHub CLI 로그인 확인
12. master_schedule.md 생성
13. github_workflow.md 생성
14. 기록지 양식 생성
15. 팀 운영 규칙 README 반영

---

## 7. 운영 원칙

### 코드 개발

공식 조직 레포 사용:

- Paichai-SkyEdge/skyedge-vtol-ws
- Paichai-SkyEdge/vtol-vision

### 일정 / 회의록 / 실험기록

개인 관리 레포 사용:

- gxmzung/SkyEdge-VTOL-System

### 최종 발표 / 대표 자료

팀 대표 레포 또는 별도 문서 사용:

- Paichai-SkyEdge/SkyEdge

---

## 8. 앞으로 해야 할 작업

1. 공식 SW 레포의 현재 코드 구조 분석
2. `skyedge-vtol-ws`와 `vtol-vision`의 README 및 실행법 확인
3. 관리 레포의 `master_schedule.md`에 공식 레포 기반 작업 반영
4. 팀원별 담당 이슈를 공식 레포와 연결
5. HW 실험 기록과 SW 레포 진행 상황을 같은 일정표에서 추적
6. 실제 테스트 사진과 로그 업로드
7. Issues를 GitHub Projects 보드에 연결

---

## 9. 정리

SkyEdge 소프트웨어는 단순 구상 단계가 아니라, 이미 조직 GitHub 레포를 통해 일부 개발 진척이 존재한다.

따라서 앞으로의 방향은 새로운 개인 코드 레포를 만드는 것이 아니라, 기존 공식 소프트웨어 레포의 진행 상황을 인정하고, 이를 일정표/회의록/실험기록/HW-SW 인터페이스와 연결하는 것이다.

