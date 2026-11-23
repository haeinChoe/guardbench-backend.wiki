# k6 빈 iteration busy loop: 할 일이 끝난 VU를 쉬게 하는 법

> 관련: [Issue #36](https://github.com/haeinChoe/guardbench-backend/issues/36) · [PR #42](https://github.com/haeinChoe/guardbench-backend/pull/42) · [ADR 0016](https://github.com/haeinChoe/guardbench-backend/blob/dev/docs/decisions/0016-performance-experiment-plan.md)
> 작성일: 2026-11-23

로컬 SMOKE 실행에서 실제 요청은 2번만 보냈다. 그런데 k6 summary에는 `iterations: 676518`이 찍혔다. 이 페이지는 그 숫자가 왜 나왔는지, 어떤 수정안을 비교해 무엇을 골랐는지, 회귀 테스트를 어떻게 설계했는지 정리한 학습 기록이다.

## 한 줄 요약

| 항목 | 내용 |
| --- | --- |
| 증상 | VU당 1회만 일하도록 설정했는데, k6가 1초에 수십만 번 iteration을 돌림 |
| 원인 | `ramping-vus` executor는 stage 시간이 끝날 때까지 VU에 iteration을 계속 준다. 상한에 도달한 VU는 `return`만 하므로 빈 iteration이 쉬지 않고 돈다 |
| 피해 | VU 2개로 CPU 약 3코어를 씀(실측). 측정 호스트를 바쁘게 해 지연 측정을 왜곡할 수 있음. 판정에는 영향 없음 |
| 조치 | 상한에 도달한 VU는 `return` 전에 `sleep(1)` |
| 결과 | 5초 실험에서 iterations 337만 → 12, CPU 15.2초 → 0.06초 |

핵심은 다음 한 문장이다. **k6에서 `return`은 VU를 멈추지 않는다. 지금 iteration만 끝낼 뿐이고, 다음 iteration은 곧바로 시작된다.**

---

## 1. 배경: k6의 VU, iteration, executor

이 문제를 이해하려면 k6의 실행 모델 세 가지를 알아야 한다.

- **VU(Virtual User)**: 가상 사용자다. VU 하나가 JavaScript 실행 환경 하나를 가진다.
- **iteration**: `export default function`을 한 번 실행하는 것이다. VU는 이 함수를 **반복해서** 호출한다.
- **executor**: VU를 몇 개 띄울지, 그리고 **언제까지 iteration을 돌릴지** 정하는 스케줄러다.

executor마다 "언제까지"의 기준이 다르다.

| executor | 반복 기준 | 우리에게 맞나 |
| --- | --- | --- |
| `per-vu-iterations` | VU마다 정해진 횟수만 돌고 끝 | 단계형 `stages`를 쓸 수 없음 |
| `shared-iterations` | 전체 VU가 정해진 총 횟수를 나눠 돌고 끝 | 단계형 `stages`를 쓸 수 없음 |
| `constant-vus` | 정해진 시간 동안 가능한 한 많이 | 단계형 `stages`를 쓸 수 없음 |
| **`ramping-vus`** | **stage 시간 동안 가능한 한 많이** | 단계형 `stages` 지원. 우리가 쓰는 것 |

`ramping-vus`의 기준은 **횟수가 아니라 시간**이다. k6 문서의 설명도 "지정한 시간 동안 가능한 한 많은 iteration을 실행한다"이다. VU가 iteration을 아무리 빨리 끝내도 stage가 끝나지 않았다면 k6는 다음 iteration을 바로 시작한다.

GuardBench가 `ramping-vus`를 쓰는 이유는 ADR 0016이 단계형 workload(`stages`)를 요구하기 때문이다. 예: 1초 동안 1명, 2초 동안 2명, 1초 동안 0명. 이런 시간별 VU 수 변화를 표현하는 executor는 `ramping-vus`다.

## 2. 원인: 시간 기준 executor 위에 횟수 상한을 얹었다

시나리오 YAML에는 `max_iterations_per_vu`가 있다. "VU 하나는 TestRun을 최대 N번만 만든다"는 뜻이다. k6에는 `ramping-vus`와 함께 쓸 수 있는 VU당 횟수 상한 옵션이 없다. 그래서 스크립트가 직접 구현했다.

```js
export default function () {
  if (maxIterationsPerVu > 0 && __ITER >= maxIterationsPerVu) {
    return;          // 상한에 도달 → 아무것도 안 하고 끝
  }
  // TestRun 생성 요청 + 완료까지 polling
}
```

`__ITER`는 k6가 넣어 주는 전역 변수다. 이 VU의 현재 iteration 번호이며 0부터 센다.

SMOKE fixture(VU 2개, VU당 1회, 1초 유지)에서 실제로 일어난 일은 이렇다.

```text
VU 1: iter 0 → TestRun 생성·polling (수백 ms)
      iter 1 → __ITER(1) >= 1 → return  (1µs 미만)
      iter 2 → return
      iter 3 → return
      ... stage가 끝날 때까지 쉬지 않고 반복
```

`return`은 "이 VU는 끝"이라는 신호가 아니다. 다음 iteration이 즉시 시작되므로 VU는 사실상 `while (true) {}`와 같은 **busy loop**에 빠진다.

> **busy loop**: 기다릴 일이 있는데도 쉬지 않고 조건만 계속 확인하며 CPU를 쓰는 반복이다. 기다리는 동안 CPU를 내려놓는 `sleep`과 반대다.

## 3. 실험: 정말 CPU를 먹나?

이슈에는 iterations 숫자만 있었다. CPU 영향은 추정이었다. 그래서 애플리케이션 없이 k6만으로 최소 재현을 만들어 쟀다(스크립트는 맨 아래 「직접 해보기」).

- 조건: `ramping-vus`, VU 2개, 5초, VU당 1회 상한. 첫 iteration은 실제 작업 대신 `sleep(0.1)`
- 측정: k6 summary의 `iterations`, 그리고 k6 프로세스의 user+sys CPU 시간

| k6 버전 | 상한 도달 후 | iterations | CPU 시간 | 벽시계 시간 |
| --- | --- | --- | --- | --- |
| 0.55.0 (저장소 선언 버전) | `return`만 | 3,377,832 | 15.16초 | 5.12초 |
| 0.55.0 | `sleep(1)` 후 `return` | 12 | 0.06초 | 5.13초 |
| 2.2.0 | `return`만 | 3,729,590 | 15.63초 | 5.14초 |
| 2.2.0 | `sleep(1)` 후 `return` | 12 | 0.07초 | 5.13초 |

읽는 법:

- **5초 동안 CPU 15초**는 평균 약 3코어를 계속 썼다는 뜻이다. VU가 2개인데 3코어인 이유는 빈 iteration도 매번 `iterations`·`iteration_duration` 같은 기본 지표 샘플을 만들기 때문으로 추정한다. 이 샘플을 모으고 정리하는 작업이 다른 goroutine에서 CPU를 더 쓴다. 이 부분은 직접 확인하지 않았다.
- `sleep(1)`을 넣으면 CPU가 250분의 1 이하로 준다.
- 두 버전 결과가 같으므로, 이것은 k6 버그가 아니라 executor의 정상 동작이다.

### 왜 측정을 왜곡하나

k6가 재는 응답 시간은 **클라이언트에서 본 시간**이다. 같은 호스트에서 busy loop가 CPU를 점유하면, 실제 요청을 보내는 VU가 응답을 받고도 CPU를 늦게 받는다. 그러면 측정된 지연이 서버 실제 지연보다 커질 수 있다. Runner는 CodeBuild에서 돌고 vCPU 수가 정해져 있다. 그래서 부하 도구가 스스로 CPU를 먹는 상황은 피해야 한다.

### 그런데 판정은 왜 멀쩡했나

판정(acceptance)은 k6 기본 `iterations`를 쓰지 않는다. 스크립트가 직접 올리는 **자체 counter**만 본다.

```js
export const iterationsStarted = new Counter('test_run_iterations_started');
export const iterationsCompleted = new Counter('test_run_iterations_completed');
```

`acceptance.py`는 `started = completed > 0`인지 확인하고, `started - completed`를 interrupted로 센다. 빈 iteration은 상한 분기에서 바로 빠지므로 이 counter를 건드리지 않는다. 그래서 iterations가 60만이어도 판정은 `started 2 / completed 2`로 정확했다.

> 배운 점: **판정에 쓰는 숫자를 도구 기본 지표 대신 의미가 분명한 자체 지표로 만들어 둔 설계**가 이번 결함의 피해를 판정 밖으로 막았다.

## 4. 수정안 비교

| 안 | 내용 | 판단 |
| --- | --- | --- |
| A | executor를 `per-vu-iterations`로 교체 | **기각**. 횟수 상한은 k6가 해결해 주지만 `stages`를 못 쓴다. ADR 0016 위반 |
| B | 상한 도달 시 `exec.test.abort()` 등으로 중단 | **기각**. VU 하나가 아니라 테스트 전체를 멈춘다. 다른 VU의 측정이 끊긴다 |
| C | 남은 stage 시간만큼 한 번에 길게 `sleep` | **기각**. ramp-down이나 종료 시 k6가 진행 중 iteration을 기다린다. 긴 sleep만큼 종료가 늦어지고, 유예 시간을 넘으면 interrupted가 된다 |
| D | 짧게 `sleep(1)` 후 `return`, 이를 반복 | **채택** |

D를 고른 이유:

- **CPU**: 빈 iteration이 VU당 초당 수십만 회에서 1회 이하로 준다.
- **종료 지연이 짧다**: stage가 끝나거나 VU 수가 줄 때 자고 있던 VU는 최대 1초 안에 깨어나 끝난다. 단계형 경로의 `gracefulRampDown`과 `gracefulStop`(완료 timeout + 여유, SMOKE 기준 11초)보다 훨씬 짧아서 강제 중단되지 않는다.
- **변경이 작다**: 한 줄 추가로 끝나고, 요청 흐름과 counter는 그대로다.

1초는 "충분히 드물게 깨어나되, 끝날 때는 충분히 빨리 끝나는" 값이다. 0.1초로 해도 CPU는 충분히 줄지만 빈 iteration 수가 10배가 되고, 얻는 것은 없다.

### 수정 코드

```js
const IDLE_SLEEP_SECONDS = 1;

export default function () {
  if (maxIterationsPerVu > 0 && __ITER >= maxIterationsPerVu) {
    // ramping-vus keeps assigning iterations to a VU until its stage ends, so an empty
    // iteration would spin at full speed. Sleep to keep idle VUs from consuming CPU.
    sleep(IDLE_SLEEP_SECONDS);
    return;
  }
  // ...기존과 같음
}
```

`max_iterations_per_vu: 0`(상한 없음)이면 이 분기에 들어가지 않는다. 그래서 staged fixture처럼 상한이 없는 시나리오는 동작이 전혀 바뀌지 않는다.

## 5. 회귀 테스트 설계

"다시 busy loop가 생기면 테스트가 실패해야 한다." 이것을 무엇으로 검사할지가 고민거리였다.

### CPU 대신 iteration 수를 검사한 이유

- **CPU 시간**은 기계마다, 실행할 때마다 다르다. 임계값을 정하기 어렵고 flaky해지기 쉽다.
- **k6 기본 `iterations` 수**는 결정적에 가깝다. busy loop일 때는 수십만, 정상일 때는 한 자릿수다. **자릿수 차이**가 나므로 넉넉한 상한을 둬도 오탐 없이 잡힌다.

### 상한식 유도

정상일 때 iteration은 두 종류다.

1. **실제 iteration**: `test_run_iterations_started` 수와 같다.
2. **빈 iteration**: 상한에 도달한 VU가 1초에 하나씩 만든다.
   - VU당 최대 `duration / 1초`개
   - 끝에 걸쳐 시작된 iteration 1개. 자고 있다가 graceful stop 안에 끝남
   - 스케줄링 지터 여유 1개

그래서 상한은 다음과 같다.

```text
상한 = started + VU 수 × (duration / IDLE_SLEEP_SECONDS + 2)
```

- 단일 target 경로: `duration = ramp_up_seconds + duration_seconds`
- 단계형 경로: `duration = stage duration의 합`, VU 수 = 최상위 `concurrent_test_runs`

단계형에서 VU 수로 최상위 값을 써도 되는 근거는 `config.py`의 검증이다. 최상위 `concurrent_test_runs`가 **stage target의 최댓값과 같아야** 한다고 강제한다. 리뷰할 때 "stage마다 VU 수가 다른데 최상위 값으로 계산해도 되나?"를 의심했다가, 이 검증을 확인하고 철회했다. 최댓값으로 계산하면 상한이 넉넉해질 뿐 좁아지지 않는다.

SMOKE에 대입하면 다음과 같다.

| 값 | 계산 |
| --- | --- |
| 상한 | 2 + 2 × (1 / 1 + 2) = **8** |
| 수정 후 실제 | **4** (실제 2 + 빈 iteration 2) |
| 수정 전 실제 | **606,566** |

### 테스트 두 겹

1. **local E2E 안의 assert** (`local_e2e.py`): 실제 k6로 SMOKE를 돌린 뒤 `k6-summary.json`의 `iterations`가 상한 이하인지 확인한다. busy loop를 실제로 잡는 테스트다.
2. **상한식 단위 테스트** (`test_local_e2e.py`): k6 없이 `max_expected_k6_iterations`가 SMOKE에서 8, 단계형에서 `2 + 2 × (3 + 2)`를 내는지 고정한다. k6가 없는 환경에서도 상한식이 실수로 느슨해지지 않게 막는다.

### 테스트를 먼저 깨뜨려 보기

수정 전 `test-run.js`로 되돌려 같은 테스트를 돌렸다. 결과는 `iterations 606,566 > 상한 8`로 **실패**했다. 회귀 테스트는 "수정 후 통과"만으로는 부족하다. **결함이 있을 때 실패하는지**까지 봐야 그 테스트가 결함을 잡는다고 말할 수 있다.

### 상수 중복 주의

`IDLE_SLEEP_SECONDS`는 JavaScript(k6 스크립트)에, `K6_IDLE_SLEEP_SECONDS`는 Python(E2E 하네스)에 있다. 언어가 달라 한 곳에서 import할 수 없어서 값이 두 곳에 있다. 한쪽만 바꾸면 상한식이 틀어지므로 Python 쪽에 `# Must match IDLE_SLEEP_SECONDS in performance/k6/test-run.js.` 주석을 남겼다.

## 6. 검증 결과

| 확인 | 결과 |
| --- | --- |
| `python3 -m unittest discover -s performance -p 'test_*.py' -t .` (k6 0.55.0, 저장소 선언 버전) | 58개 PASS |
| 같은 명령 (k6 2.2.0, 로컬 기본 설치) | 58개 PASS |
| SMOKE k6 summary (2.2.0) | `iterations` 4, started 2, completed 2, interrupted 0 |
| 수정 전 스크립트로 같은 테스트 (2.2.0) | FAIL, 606,566 > 8 |
| staged fixture (`max_iterations_per_vu: 0`) | 새 분기를 타지 않음, 통과 |

아직 확인하지 못한 것: 실제 CodeBuild Runner에서의 CPU 사용량. 성능 환경이 아직 없다.

## 7. 배운 점

1. **도구의 실행 모델을 먼저 확인하자.** `ramping-vus`는 시간 기준이다. 시간 기준 루프 안에서 "할 일 없음"을 `return`으로 표현하면 busy loop가 된다. 반복을 멈추게 하는 것은 executor이고, 스크립트는 반복 하나를 끝낼 뿐이다.
2. **숫자가 이상하면 자릿수를 보자.** 요청 2번에 iterations 67만은 "조금 많다"가 아니라 다른 종류의 동작이다. 자릿수 차이는 회귀 테스트의 좋은 기준도 된다.
3. **추정은 최소 재현으로 확인하자.** "CPU를 쓸 것이다"는 이슈 작성 시점의 추정이었다. 20줄 스크립트로 재 보니 VU 2개가 약 3코어를 썼다. 추정보다 훨씬 컸다.
4. **판정은 의미가 분명한 자체 지표로 하자.** 도구 기본 지표는 도구 내부 동작에 따라 의미가 바뀐다. 자체 counter 덕분에 이 결함은 판정을 오염시키지 않았다.
5. **대기 시간은 종료 계약과 같이 보자.** sleep 길이는 CPU만의 문제가 아니다. `gracefulRampDown`·`gracefulStop`과 함께 "종료가 얼마나 늦어질 수 있나"의 문제다. AGENTS.md의 "시간 기반 설정은 하나의 cross-component contract로 검토한다"가 여기에도 적용된다.
6. **회귀 테스트는 결함 코드에서 실패하는 것까지 확인하자.**

---

## 8. 직접 해보기

k6만 있으면 된다. 저장소와 무관한 최소 재현이다.

```js
// idle.js
import { sleep } from 'k6';
const SLEEP = Number(__ENV.IDLE_SLEEP || 0);
export const options = {
  scenarios: { w: { executor: 'ramping-vus', startVUs: 0,
    stages: [{ duration: '0s', target: 2 }, { duration: '5s', target: 2 }],
    gracefulRampDown: '0s' } },
};
export default function () {
  if (__ITER >= 1) {          // VU당 1회 상한에 이미 도달
    if (SLEEP > 0) sleep(SLEEP);
    return;
  }
  sleep(0.1);                  // 실제 작업 대신 0.1초
}
```

```bash
k6 run -e IDLE_SLEEP=0 idle.js   # iterations 수백만, 다른 터미널의 top에서 k6 CPU 200~300%
k6 run -e IDLE_SLEEP=1 idle.js   # iterations 12
```

해볼 만한 변형:

- `IDLE_SLEEP=0.1`로 바꾸면 iterations가 몇 개가 될지 먼저 계산해 보고 돌려 보기. VU마다 5초 동안 0.1초 간격이므로 약 2 + 2 × 49 ≈ 100. 실측 100
- executor를 `per-vu-iterations`(`vus: 2, iterations: 1`)로 바꾸고 상한 분기를 지워 보기. k6가 1회 뒤 VU를 직접 끝내므로 busy loop가 원천적으로 사라진다. 그 대신 `stages`를 쓸 수 없다.
- `stages` 마지막에 `{ duration: '2s', target: 0 }`을 넣고 `gracefulRampDown`을 바꿔 보기. 자고 있는 VU가 ramp-down 때 얼마나 늦게 끝나는지 관찰할 수 있다.
