# LocalStack → Floci 전환: 테스트 실패에서 배운 것

> 관련: [Issue #14](https://github.com/haeinChoe/guardbench-backend/issues/14) · [PR #15](https://github.com/haeinChoe/guardbench-backend/pull/15) · [ADR 0015](https://github.com/haeinChoe/guardbench-backend/blob/agent/14-floci-sqs-emulator/docs/decisions/0015-floci-sqs-test-emulator.md) (PR 머지 전에는 브랜치 링크)
> 작성일: 2026-11-07

SQS 통합 테스트의 에뮬레이터를 LocalStack에서 Floci로 바꿨더니 21개 중 3개가 실패했다. 이 페이지는 실패 원인을 어떻게 추적했는지, 그리고 거기서 배운 내용을 정리한 학습용 기록이다.

## 한 줄 요약

| 실패 | 원인 | 누구의 문제? | 조치 |
| --- | --- | --- | --- |
| Reliability Scenario 1, 4 | LocalStack의 visibility timeout이 부정확(1초 → 실제 2초)해서 통과하던 테스트 | **우리 테스트 가정** | 테스트 visibility 1초 → 2초 |
| 제어 문자 batch 부분 실패 | Floci가 `\u0000` 본문을 거부하지 않음 | **Floci 호환성 공백** | mock 기반 단위 테스트로 이동 |

첫 번째가 핵심이다. **에뮬레이터를 바꾸자 테스트가 에뮬레이터의 버그에 기대고 있었다는 사실이 드러났다.**

---

## 1. Reliability 테스트 실패: "너무 정확해서" 실패

### 증상

`SqsReliabilityConvergenceIntegrationTest`의 Scenario 1과 4가 Floci에서 **매번** 실패했다. 간헐적 실패(flaky)가 아니었다.

```text
ConditionTimeoutException: ... was not fulfilled within 15 seconds.
```

Provider가 계속 timeout을 내도, Worker가 최대 3번 시도한 뒤 `TIMED_OUT`으로 끝나야 한다. 그런데 Floci에서는 끝나지 않았다.

### 추적 1: 로그 타임라인 비교

같은 메시지(snapshot 90101)가 처리되는 흐름을 두 에뮬레이터에서 나란히 놓고 봤다.

**LocalStack**

```text
14.440  수신 → attempt 1 (timeout)
15.616  수신 → AlreadyHeld (lease 3초 아직 유효)
17.672  수신 → attempt 2
19.700  수신 → AlreadyHeld
21.461  수신 → attempt 3 → TIMED_OUT 저장 → ACK ✅
```

**Floci**

```text
01.240  수신 → attempt 1 (timeout)
02.275  수신 → AlreadyHeld
03.312  수신 → AlreadyHeld
04.348  수신 → attempt 2
05.385  수신 → AlreadyHeld
(이후 수신 없음 — 메시지가 DLQ로 이동) ❌
```

차이가 보인다. **LocalStack은 약 2초마다, Floci는 1초마다** 메시지를 다시 줬다. 테스트 설정은 visibility timeout 1초다.

### 추적 2: 에뮬레이터만 따로 측정

애플리케이션 없이 boto3로 직접 측정했다. 메시지를 `VisibilityTimeout=1`로 받은 뒤 50ms 간격으로 다시 받아보며 재전달 간격을 쟀다.

```text
localstack3  gaps=[1.35, 2.02, 2.02, 1.96, 2.02, 2.02]  median=2.02s
localstack4  gaps=[1.03, 2.02, 1.96, 2.01, 2.01, 2.02]  median=2.01s
floci        gaps=[1.01, 1.02, 1.01, 1.01, 1.01, 1.02]  median=1.01s
```

LocalStack은 visibility 만료를 약 2초 단위로 처리한다(내부 타이머 주기로 추정). Floci는 지정한 값을 정확히 지킨다. 실제 SQS도 Floci처럼 지정한 값에 가깝게 동작한다.

### 왜 이게 실패로 이어지나: 시간 예산 계산

설정값은 다음과 같다.

- visibility timeout = 1초 (#149 재현용으로 일부러 lease보다 짧게 설정)
- claim lease = 3초
- Worker 최대 attempt = 3회
- DLQ `maxReceiveCount` = 5

**필요한 시간**: attempt는 lease가 만료돼야 다시 할 수 있다. 따라서 attempt 1 → 2 → 3에 최소 `(3 - 1) × 3초 = 6초`가 필요하다.

**버틸 수 있는 시간**: 메시지는 5번 수신되면 DLQ로 간다. 따라서 `5 × visibility` 동안만 큐에 머문다.

| | 버티는 시간 | 필요 시간 | 결과 |
| --- | --- | --- | --- |
| LocalStack (실제 2초 간격) | 5 × 2 = 10초 | 6초 | 통과 |
| Floci (정확히 1초) | 5 × 1 = 5초 | 6초 | **DLQ로 이동, 실패** |
| 실제 SQS (≈1초) | ≈ 5초 | 6초 | **실패할 것** |

즉 이 테스트는 **LocalStack의 부정확함 덕분에** 통과하고 있었다.

### 조치

테스트의 visibility timeout을 2초로 바꿨다.

- `2초 < lease 3초` → #149 재현 조건 유지
- `5 × 2초 = 10초 > 6초` → 재시도를 다 쓰기 전에 DLQ로 가지 않음

이 관계식을 테스트 주석에 남겨, 나중에 값을 바꿀 때 같은 실수를 하지 않게 했다.

### 운영은 괜찮은가?

괜찮다. 운영은 visibility 90초, lease 45초다. visibility가 lease보다 길기 때문에, 재전달될 때마다 lease가 이미 풀려 있다. 그래서 수신 5번 안에 attempt 3회를 충분히 쓸 수 있다.

### 배운 점

1. **에뮬레이터가 통과시켜 주는 테스트가 실제 환경에서도 통과한다는 보장은 없다.** 특히 시간에 의존하는 테스트는 에뮬레이터의 타이머 정밀도에 숨은 의존을 갖기 쉽다.
2. **시간 설정은 하나의 식으로 봐야 한다.** visibility, lease, 최대 attempt, `maxReceiveCount`는 따로 노는 값이 아니다. 다음 관계가 성립해야 재시도가 끝까지 돈다.

   ```text
   maxReceiveCount × (실제 재전달 간격) > (MAX_ATTEMPTS - 1) × claim lease
   ```

   AGENTS.md의 "timeout, visibility timeout, claim lease 등 시간 기반 설정은 독립 값이 아니라 하나의 cross-component contract로 검토한다"가 바로 이 얘기다.
3. **flaky가 아니라 매번 실패하면 환경의 '동작 차이'를 의심하자.** 로그 타임라인을 나란히 놓고 비교하면 바로 보인다.
4. **가설은 애플리케이션 밖에서 최소 재현으로 확인하자.** 처음에는 DLQ 이동 시점(`maxReceiveCount` 처리)이 다르다고 의심했다. 하지만 직접 측정해 보니 세 에뮬레이터가 같았다. 그래서 가설을 버리고 재전달 간격을 쟀다.

---

## 2. 제어 문자 테스트 실패: Floci의 호환성 공백

### 증상

`SqsPublishAdapterIntegrationTest`의 "batch 안 한 항목이 허용되지 않는 문자를 포함하면 그 항목만 실패" 테스트가 실패했다.

```text
[허용되지 않는 문자를 포함한 항목은 실패로 반환돼야 한다]
Expecting value to be false but was true
```

### 원인

실제 SQS는 `\u0000` 같은 제어 문자가 든 본문을 `InvalidMessageContents`로 **항목별** 거부한다. LocalStack도 똑같이 거부한다. Floci는 그냥 받아들인다.

```text
localstack  ctrl_char_rejected = true
floci       ctrl_char_rejected = false
```

이번에는 테스트가 아니라 **Floci 쪽이 실제 SQS를 덜 정확하게 흉내 내는** 경우다.

### 조치

이 테스트가 검증하고 싶은 것은 SQS의 문자 검증이 아니다. **"SQS가 일부 항목만 실패로 돌려주면, 어댑터가 그 항목만 실패로 매핑하는가"**다. 그래서 SQS 응답을 mock으로 직접 만들어 검증하는 단위 테스트(`SqsPublishAdapterTest`)로 옮겼다.

### 배운 점

- 테스트가 **무엇을** 검증하는지(어댑터의 매핑)와 **어떻게** 그 상황을 만드는지(제어 문자로 SQS가 거부하게 함)를 구분하자. 상황을 만드는 방법이 환경에 의존하면, 환경을 바꿀 때 깨진다.
- `@Disabled`로 끄는 것보다 같은 계약을 다른 방식으로 지키는 쪽이 낫다.

---

## 3. 같다고 확인한 것들

혹시 몰라 아래 SQS 동작도 세 에뮬레이터(LocalStack 3.0, 4.0, Floci 2.4.0)에서 직접 비교했다. 모두 같았다.

- `maxReceiveCount` 초과 시 DLQ 이동 시점
- `ReceiveMessage`의 `VisibilityTimeout` 지정
- `ChangeMessageVisibility`
- 큐 단위 `VisibilityTimeout`
- long polling 대기 시간
- `ApproximateReceiveCount`

## 4. 성능과 자원 (참고)

| | LocalStack 3.0 | Floci 2.4.0 |
| --- | --- | --- |
| 이미지 크기 | 1,085 MB | 280 MB |
| 실행 중 메모리 | 343 MB | 25 MB |
| 컨테이너 시작 | 약 1.2초 | 약 2.5초 |
| 컨테이너 종료 | 4.7초 | 0.3초 |
| 7개 테스트 클래스 시간 합계 | 104~111초 | 92초 |

블로그에서 말하는 "ms 단위 시작"은 Testcontainers 환경에서는 재현되지 않았다. Gradle 전체 시간은 오히려 길었는데, 원인은 확인하지 못했다.

## 5. 직접 해보기

측정에 쓴 최소 재현 스크립트. Docker와 boto3가 있으면 돌릴 수 있다.

```bash
docker run -d --rm --name ls -p 24566:4566 -e SERVICES=sqs localstack/localstack:3.0
docker run -d --rm --name fl -p 14566:4566 floci/floci:2.4.0
```

```python
import boto3, time, statistics

def gaps(port):
    s = boto3.client('sqs', endpoint_url=f'http://localhost:{port}', region_name='us-east-1',
                     aws_access_key_id='test', aws_secret_access_key='test')
    q = s.create_queue(QueueName=f'vt{int(time.time()*1000)}')['QueueUrl']
    s.send_message(QueueUrl=q, MessageBody='x')
    s.receive_message(QueueUrl=q, VisibilityTimeout=1, WaitTimeSeconds=1)
    t, out = time.time(), []
    while len(out) < 6:
        if s.receive_message(QueueUrl=q, VisibilityTimeout=1).get('Messages'):
            now = time.time(); out.append(round(now - t, 2)); t = now
        else:
            time.sleep(0.05)
    return out, statistics.median(out)

print('localstack', gaps(24566))
print('floci     ', gaps(14566))
```
