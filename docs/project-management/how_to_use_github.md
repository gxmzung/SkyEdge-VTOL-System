# SkyEdge GitHub 사용법

## 1. Code

프로젝트 파일을 확인하는 공간이다.

주요 위치:
- README.md: 프로젝트 요약
- docs/architecture: 시스템 구조
- docs/master-schedule: 전체 일정표
- docs/meeting-notes: 회의록
- docs/test-logs: 실험 증거
- docs/templates: 기록지 양식

---

## 2. Issues

해야 할 일과 막힌 일을 관리한다.

사용 규칙:
- 모든 작업은 Issue로 만든다.
- 담당자를 지정한다.
- 진행 상황을 댓글로 남긴다.
- 막히면 Blocked 라벨을 붙인다.
- 실험 결과는 test-log와 연결한다.

---

## 3. Projects

전체 일정판이다.

기본 흐름:
TODO → IN PROGRESS → BLOCKED → TESTING → DONE

---

## 4. Pull Requests

코드를 main 브랜치에 합치기 전 검토하는 공간이다.

PR에는 반드시 다음을 적는다:
- 무엇을 바꿨는지
- 왜 바꿨는지
- 테스트 결과
- 관련 Issue 번호

---

## 5. docs/test-logs

실험 증거를 남기는 공간이다.

필수 기록:
- 사진
- 영상
- 로그
- 실패 원인
- 다음 개선점

---

## 6. 팀별 사용법

### HW팀
- Issue 확인
- 실험 후 사진/결과 업로드
- 실패 원인 기록
- 다음 개선점 작성

### SW팀
- Issue 확인
- 코드 수정 후 commit
- 필요 시 PR 생성
- 테스트 결과 기록

### Vision팀
- 데이터셋 수집 기록
- 인식 결과 캡처
- 실패 케이스 저장

### Control팀
- PWM, 센서, 제어 결과 기록
- 그래프 또는 로그 저장
- 튜닝값 변경 내역 기록
