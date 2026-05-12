
---

## 4차 결과: XRCE Agent Docker 이미지 빌드 성공

## 작성자

- 소프트웨어팀 이영준
- 날짜: 2026-05-12

## 해결 내용

`Micro-XRCE-DDS-Agent v2.4.2` 빌드 중 Fast-DDS `2.12.x` ref를 찾지 못해 실패하던 문제를 확인했다.

실제 Fast-DDS 저장소에는 `2.12.x` ref가 없고, `v2.12.0`, `v2.12.1`, `v2.12.2` 태그가 존재함을 확인했다.

이에 Dockerfile에서 `2.12.x` 참조를 `v2.12.2`로 치환하도록 패치하여 `docker-xrce_agent:latest` 이미지 빌드에 성공했다.

## 결과

- `docker-xrce_agent:latest` 빌드 성공
- 다음 단계: 전체 PX4 SITL + XRCE-DDS + ROS2 stack 실행 확인
