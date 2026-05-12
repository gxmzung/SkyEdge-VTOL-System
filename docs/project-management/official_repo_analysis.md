# Official Repository Analysis

## 작성자
- 소프트웨어팀 이영준
- 날짜: 2026-05-12

---

# 1. skyedge-vtol-ws

최근 커밋:

- Merge pull request #23
- 리펙토링
- fix ci
- feature-vtol-control-nav-mission-state-machine

분석:

- PX4 / ROS2 기반 VTOL 통합 개발 진행 중
- 브랜치 기반 협업 구조 존재
- PR 및 merge 기록 존재
- 상태머신 기반 제어 구조 흔적 존재
- CI 수정 기록 존재

판단:

단순 실험 저장소가 아니라 실제 팀 개발 흐름이 존재한다.

---

# 2. vtol-vision

최근 커밋:

- Add basket mannequin dataset and training bundle
- vision system paper section
- deployment tooling
- YOLO training tooling

분석:

- 데이터셋 구축 진행 중
- YOLO 학습 환경 존재
- 배포 툴링 존재
- 논문/문서화 병행 중

판단:

비전 파트는 단순 아이디어 단계가 아니라 실제 학습 및 배포 준비 단계에 진입한 것으로 판단된다.

---

# 3. SkyEdge

최근 커밋:

- CUDA + PX4 + Gazebo stack
- Docker entry commands
- Docker workspace

분석:

- 개발환경 표준화 시도 존재
- Docker 기반 재현환경 구축 중
- Gazebo/PX4 통합 개발환경 관리 흔적 존재

판단:

팀 단위 개발환경 통합을 시도 중인 레포로 판단된다.

---

# 종합 판단

SkyEdge 소프트웨어는 단순 아이디어 수준이 아니라:

- PX4 / ROS2 통합 개발
- 비전 데이터셋 구축
- YOLO 학습
- Docker 기반 개발환경
- GitHub PR 기반 협업
- 상태머신 기반 제어

등 실제 개발 흐름이 일부 진행 중이다.

따라서 앞으로는:

1. HW 진행 상황
2. 실험 로그
3. 일정표
4. 회의록
5. 공식 SW 레포 진행상황

을 연결해서 관리하는 방향이 중요하다.

