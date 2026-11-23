# guardbench-backend 위키

공부와 회고를 위한 기록이다. 결정의 정본은 저장소의 `docs/decisions/`(ADR)에 있고, 이 위키는 그 결정에 이르기까지의 조사 과정과 배운 점을 정리한다.

## 학습 기록

- [LocalStack → Floci 전환: 테스트 실패에서 배운 것](LocalStack-to-Floci-테스트-실패-분석) — 에뮬레이터의 visibility timeout 정밀도 차이가 숨어 있던 테스트 가정을 드러낸 사례 (ADR 0015, PR #15)
- [k6 빈 iteration busy loop: 할 일이 끝난 VU를 쉬게 하는 법](k6-빈-iteration-busy-loop-분석) — `ramping-vus`에서 `return`은 VU를 멈추지 않는다. 실측, 수정안 비교, 회귀 테스트 설계 (Issue #36, PR #42)
