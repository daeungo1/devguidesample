---
title: "Model router 자동 선택 검증: 기본 호출·모드·가용 모델"
description: 같은 Foundry 배포에 다섯 가지 업무 요청을 반복해 기본 자동 선택과 Balanced·Quality·Cost를 비교하고 모델 후보의 실제 사용 가능 범위를 확인합니다.
document_type: research
services: [microsoft-foundry]
technologies: [powershell, rest-api]
tags: [design, evaluate]
topic_order: 2
status: current
published_at: 2026-12-14
verification_status: verified
sources_checked_at: 2026-12-14
official_sources:
  - title: How model router works
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-how-it-works
  - title: Supported models, regions, and versions for model router
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models
  - title: Control model router routing per request (preview)
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-routing-controls
  - title: Keep a conversation on one model with model router (preview)
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-session-affinity
  - title: Evaluate model router for your workload
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/evaluate-model-router
  - title: What is model router?
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router
---

# Model router 자동 선택 검증: 기본 호출·모드·가용 모델

## 실험 설계: 응답 성공과 업무 정답의 분리 { #method }

목표는 앱에서 모델 선택기를 별도로 구현하지 않아도, Foundry가 한 배포 이름 뒤에서
서로 다른 요청을 처리하는지 확인하는 것입니다. 스모크 테스트보다 입력 범위를 넓혀
**API 성공**, **선택 모델**, **업무 정답**을 구분했습니다. 품질 점수를 모델로
판정하지 않고, 다섯 가지의 합성 요청마다 예상 출력을 고정했습니다.

| 업무 유형 | 입력 조건 | 정답 기준 |
|---|---|---|
| 값 추출 | `Dispatch filed ticket OPS-0142 on Tuesday.`에서 티켓 ID 하나 추출 | `OPS-0142` |
| 분류 | 인증 후 HTTP 429와 `Retry-After`가 온 알림을 `AUTH`·`CAPACITY`·`NETWORK` 중 하나로 분류 | `CAPACITY` |
| 구조화 출력 | `Requested 3 notebooks.`에서 `product`와 `quantity` 추출. JSON Schema로 문자열과 정수 필수, 추가 속성 금지 | `{"product":"notebooks","quantity":3}`와 값·타입 일치 |
| 다단계 계산 | 70% 요청이 3ms에 끝남. 나머지 중 60%가 14ms, 남은 요청은 90ms. 전체 기대 지연 계산 | `15.42` |
| 코드 동작 추적 | `x=0`, `n=1..7`. 3의 배수면 `x=2*x-n`, 그 외 짝수면 `x-=n`, 나머지는 `x+=n*n` | `75` |

2026-12-14, East US 2의 전용 Foundry 리소스에서 `model-router` `2025-11-18`
Global Standard 배포를 사용했습니다. Microsoft Entra ID로 같은
`POST /openai/v1/responses`와 배포 이름을 60회 호출했습니다. 5개 입력에 4개
조건을 적용하고 3회 반복했습니다. 조건별로 요청 순서를 순환하며 `store: false`,
`max_output_tokens: 768`을 유지했습니다. 테스트용 추론 모델을 별도로 배포하지
않았고, 구독 정책상 사용하지 않는 Claude는 등록하거나 배포하지 않았습니다.

| 호출 조건 | 변경한 값 |
|---|---|
| 기본 | 프리뷰 헤더·요청별 설정 없이 배포 이름만 사용 |
| Balanced / Quality / Cost | 프리뷰 헤더와 `routing_config.mode` 지정. 세션 연속 효과를 빼기 위해 `session_affinity.strategy: "none"` 설정 |

스톱워치는 클라이언트가 HTTP 요청을 시작해서 전체 응답을 받은 시간을 잰 값입니다.
네트워크와 추론 시간을 포함하며 라우터 오버헤드가 아닙니다. 중앙값은 이 표본을
읽는 데만 사용하고, 15건씩 비교하므로 P95나 추론 비용을 일반화하지 않습니다.
본문이 정확히 일치하는지 검사하되 구조화 출력은 JSON 파싱 뒤 필드·값·타입을 검사합니다.

## Azure 실측: 동일 배포의 모델 선택과 업무 정답 { #results }

60개 요청 모두 HTTP 200 및 `completed`를 반환했습니다. 프리뷰 옵션을 보내지 않은
기본 호출에서도 세 모델이 선택됐으며, 이번 입력과 반복에서는 Balanced 지정 때와
선택 모델이 모두 같았습니다. 반면 같은 API 성공률에도 업무 정답 기준을 통과한
횟수는 조건마다 달랐습니다.

| 입력 | 기본 / Balanced | Quality | Cost |
|---|---|---|---|
| 값 추출 | `gpt-5.6-luna`, 3/3씩 | `gpt-5.6-terra`, 3/3 | `gpt-6-luna`, 3/3 |
| 분류 | `gpt-5.6-luna`, 3/3씩 | `gpt-5`, 3/3 | `gpt-6-luna`, 3/3 |
| 구조화 출력 | `DeepSeek-V4.1-Flash-2026-09-10`, 0/3씩 | `gpt-5.1`, 3/3 | `grok-4-1-fast-reasoning-1`, 3/3 |
| 다단계 계산 | `gpt-5.4-nano`, 0/3씩 | `gpt-5.4`, 0/3 | `gpt-6-luna`, 3/3 |
| 코드 동작 추적 | `gpt-5.4-nano`, 0/3씩 | `gpt-6.1-sol`, 3/3 | `gpt-6-luna`, 3/3 |

표의 비율은 해당 모델을 고른 횟수가 아니라 **정답을 통과한 횟수**입니다. 각 입력·조건
조합에서 표에 적힌 모델이 세 번 모두 선택됐습니다.

| 조건 | HTTP 200 및 완료 | 업무 정답 | 클라이언트 지연 중앙값 | 출력 토큰 합 |
|---|---:|---:|---:|---:|
| 기본 | 15/15 | 6/15 | 1.887초 | 133 |
| Balanced | 15/15 | 6/15 | 1.959초 | 106 |
| Quality | 15/15 | 12/15 | 2.013초 | 744 |
| Cost | 15/15 | 15/15 | 2.318초 | 1,083 |

![네 조건 모두 HTTP 완료 15건. 업무 정답은 기본과 Balanced 각각 6건, Quality 12건, Cost 15건](../images/routing-evaluation-outcomes.svg)

45건의 모드 지정 요청은 응답의 `model_selection_details`에서 지정 모드와
`session_affinity.strategy: "none"`을 확인했습니다. 기본 호출은 프리뷰 헤더를 보내지
않아 모드 메타데이터가 없었습니다. 네 조건 모두 최종 모델은 응답의 최상위
`model`을 요청마다 기록해 집계했습니다. 운영에서는 [요청별 로그와 배포 대시보드](../routing-architecture/index.md#observability)를
구분해 사용합니다.

* **앱의 모델 선택 로직은 생략할 수 있습니다.** 같은 배포 이름과 같은 API 계약으로
  업무 유형에 따라 다른 모델이 실제로 응답했습니다. 테스트 클라이언트에는 프롬프트의
  난도를 평가하거나 특정 모델로 분기하는 코드가 없었습니다.
* **모드 이름만으로 정답률·속도·청구액을 판단할 수 없습니다.** 이 표본에서 Cost가
  15/15였지만 지연 중앙값과 출력 토큰 합은 네 조건 중 가장 컸습니다. 모델별 청구액은
  측정하지 않았고, 이 표본으로 Cost가 더 저렴하다거나 일반적으로 Quality보다 정확하다고
  결론 내릴 수 없습니다.
* **성공 응답과 도메인 검증은 분리합니다.** 기본 경로의 값 추출·분류는 모두 맞았지만
  구조화 출력·다단계 계산·코드 추적은 모두 정답 기준을 놓쳤습니다. 스키마로 응답의
  형태를 정해도 필드 값의 의미까지 검증되지는 않습니다.

원인을 좁히기 위한 후속 호출에서 구조화 출력은 `{"product":"notebooks","quantity":3}` 대신
`Product: notebooks`와 `Quantity: 3`을 담은 일반 텍스트를 반환했습니다. 계산의 기대값은
`0.7×3 + 0.3×0.6×14 + 0.3×0.4×90 = 15.42`지만 기본 호출에서 `32.8`,
Quality 지정에서 `16.4`를 받았습니다. 코드 추적은 `75` 대신 `29`였습니다.
구조화 출력은 값이 맞아도 **출력 계약**을 통과하지 못한 경우이고, 계산과 코드는
**답 자체**가 틀렸습니다. 이 후속 호출은 표의 60건에 포함하지 않았습니다.

### 구조화 출력 재검증: 필수 파라미터와 후보 제한 { #schema-recheck }

같은 JSON Schema와 입력을 Balanced로 다시 보냈습니다. 후보는 그대로 두고
`require_parameters: true` (Public Preview)만 추가하자 선택이
`DeepSeek-V4.1-Flash-2026-09-10`에서 `gpt-5.6-luna`로 바뀌고, 3/3에서
올바른 JSON을 받았습니다. 같은 옵션에서 `gpt-5.1` 하나로 후보를 제한한 별도 조건도
3/3이 통과했습니다. 두 조건 모두 값과 타입까지 검사했습니다.

```json
{
  "model": "model-router",
  "input": "Extract the product and quantity from: Requested 3 notebooks.",
  "store": false,
  "max_output_tokens": 768,
  "text": {
    "format": {
      "type": "json_schema",
      "name": "order",
      "strict": true,
      "schema": {
        "type": "object",
        "properties": {
          "product": {"type": "string"},
          "quantity": {"type": "integer"}
        },
        "required": ["product", "quantity"],
        "additionalProperties": false
      }
    }
  },
  "routing_config": {
    "mode": "balanced",
    "require_parameters": true,
    "session_affinity": {"strategy": "none"}
  }
}
```

위 본문을 [리소스의 Responses 엔드포인트](../responses-smoke-test/index.md#auto-call)에
보낼 때 `Foundry-Features: ModelRouterControls=V1Preview` 헤더를 추가합니다. 특정
후보만 비교하려면 `routing_config.models`에 `["gpt-5.1"]`을 추가합니다. 이 결과는
해당 구성에서 재현된 변화이며, 기존 응답이 스키마를 따르지 않은 내부 원인이나
다른 JSON Schema에서의 일관성을 입증하지는 않습니다.

## 요청별 후보 제한과 모델 가용성 { #availability }

공식 라우터 목록, 지역 카탈로그, 개별 리소스의 배포 가능 목록과 호출 성공은 다른
범위입니다. [지원 모델 표](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models#supported-models)는
정확한 `format`, `name`, `version`과 후보 자격을 확인하는 기준입니다. 전체 풀이 실시간으로
모두 사용 가능하다는 뜻은 아니므로, 운영에서 필요한 후보는 대상 리소스에서 별도로
검증해야 합니다.

### 라우터 모델 풀과 리소스 카탈로그 { #model-catalog }

같은 날짜 East US 2에서 지역 Models API의 `model-router` `2025-11-18`
`model.capabilities.models`에 **45개**의 `(format, name, version)` 조합이 있었습니다.
실습 리소스의 모델 카탈로그에서 같은 조합에 `GlobalStandard` SKU가 표시된 항목은
**39개**였습니다. 아래는 그 스냅샷으로, 풀의 모델 이름을 공급자별로 나눈 것입니다.

| 형식 | 풀 / 카탈로그의 일치 조합 | 지역 Models API가 반환한 모델 이름 |
|---|---:|---|
| OpenAI | 23 / 22 | `gpt-6.1-terra`, `gpt-6.1-sol`, `gpt-6-astra`, `gpt-6-sol`, `gpt-6-luna`, `gpt-5.6-terra`, `gpt-5.6-sol`, `gpt-5.6-luna`, `gpt-5.5`, `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.4-nano`, `gpt-5.2`, `gpt-5.1`, `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-4.1`, `gpt-4.1-mini`, `gpt-4.1-nano`, `gpt-4o`, `gpt-4o-mini`, `o4-mini` |
| OpenAI-OSS | 1 / 1 | `gpt-oss-120b` |
| Anthropic | 11 / 11 | `claude-fable-5-1`, `claude-haiku-4-5`, `claude-haiku-5-5`, `claude-opus-4-6`, `claude-opus-4-7`, `claude-opus-4-8`, `claude-opus-5`, `claude-opus-5-5`, `claude-sonnet-4-5`, `claude-sonnet-5`, `claude-sonnet-5-5` |
| DeepSeek | 2 / 2 | `DeepSeek-V3.2`, `DeepSeek-V4.1-Flash` |
| xAI | 3 / 2 | `grok-4`, `grok-4-1-fast-reasoning`, `grok-4.6` |
| Microsoft | 1 / 0 | `mai-code-2-flash` |
| Meta | 1 / 1 | `Llama-4-Maverick-17B-128E-Instruct-FP8` |
| Fireworks | 3 / 0 | `FW-GLM-5.3`, `FW-GLM-5.3-Flash`, `FW-Kimi-K3` |

이 목록을 실시간 호출의 허용 목록으로 복사하지 않습니다. 예를 들어 `o4-mini`는 API
목록에 남아 있었지만 Learn에는 2026-11-19 종료로 표시돼 있어 호출 후보로 검증하지
않았습니다. Claude는 카탈로그에 11개가 표시돼도 이번 구독의 정책상 사용 대상이
아니었습니다.

* 같은 리소스에 요구 버전의 Global Standard Claude 배포가 없으면 Claude는 후보가
  되지 않습니다. 구독 정책으로 배포할 수 없는 경우에는 목록에 포함하지 않습니다.
* Fireworks 모델은 구독에서 해당 기능이 활성화된 경우에만 후보가 됩니다. 이번 검증을
  위해 기능을 활성화하지 않았습니다.
* `routing_config.models`는 현재 허용 범위를 좁힙니다. 이름만 적고 버전은 넣지 않습니다.
  후보 하나로 성공하면 **해당 요청 형식에서 라우터를 통한 호출이 가능했다**는 뜻이며,
  모델을 개별 배포할 쿼터가 있다는 증거는 아닙니다.

### 단일 후보와 두 후보의 실제 호출 { #candidate-probes }

값 추출 요청에 후보 모델을 하나씩 지정해 8개를 더 확인했습니다. 뒤이어 두 후보를
지정한 한 건과 모드 및 세션 설정 확인용 요청 한 건을 보냈습니다. 이 10건은
모드별 정답률의 분모인 60건에 넣지 않았습니다.

| 요청에 지정한 후보 | 관측 결과 |
|---|---|
| `gpt-6-luna`, `gpt-5.4-nano`, `gpt-6-sol`, `gpt-6.1-sol`, `gpt-5.4-mini`, `gpt-5.6-luna`, `gpt-4.1-mini` 각각 하나 | 7개 모두 HTTP 200. 지정한 모델이 응답했고 값 추출도 통과했습니다. |
| `gpt-6.1-terra` 하나 | HTTP 400 `invalid_routing_models`. 풀에는 표시됐지만 이 환경의 요청별 단일 후보로는 사용할 수 없었습니다. |
| `gpt-6-luna`와 `gpt-5.4-nano`를 동시에 지정 | HTTP 200, `gpt-5.4-nano` 선택. 같은 값 추출의 전체 풀에서는 `gpt-5.6-luna`가 선택됐습니다. |

두 후보 테스트에서 앱은 여전히 `model-router`를 호출했습니다. 후보를 제한하고도
선택은 서비스에 맡길 수 있지만, 승인 정책은 프리뷰 요청값에만 의존하지 말고 배포의
후보 집합에서 적용합니다. 호환되거나 허용되는 모델이 하나뿐이면 자동 선택의
선택 폭이 줄어듭니다.

## 운영 도입 기준: 단일 모델 비교와 제한 전환 { #adoption }

이 테스트는 라우터를 거친 최종 답을 검증한 소규모 실험입니다. 같은 다섯 요청을
기존 단일 모델에도 직접 보내 비교한 것은 아니므로, 실서비스 트래픽을 옮길 근거로
쓰려면 별도 기준선 평가가 필요합니다.

1. **기준선과 평가 데이터 고정.** 기존 모델 또는 직접 배포할 모델 하나를 비교
   기준으로 둡니다. 일반 요청, 긴 입력, 도구·JSON을 쓰는 요청과 중요한 예외를
   업무 유형별로 나눕니다. 두 경로에서 프롬프트, 출력 제한, 평가 기준은 같게 둡니다.
2. **목표 구성으로 비교.** 운영이 프리뷰를 허용하지 않는다면 요청별 프리뷰 제어
   대신 실제로 쓸 기본 모드와 [배포 후보 집합](../routing-architecture/index.md#candidate-controls)으로
   평가합니다. Foundry의 **Evaluation → Create → Model**에서 라우터와 기준선에
   각각 같은 데이터와 평가자를 적용할 수 있습니다. 모델이 답을 채점하는 평가에서는
   model router를 채점 모델이 아니라 평가 대상으로만 사용합니다.
3. **작게 전환하고 함께 관측.** 업무별 정답률과 스키마 위반은 앱 로그나 평가 결과로,
   지연·오류·대체 호출·모델 분포는 [Monitor와 요청 로그](../routing-architecture/index.md#observability)로
   대조합니다. 기준을 위반하면 해당 업무를 기존 모델로 되돌리고 원인을 확인합니다.

| 전환 조건 | 볼 지표와 판단 방법 |
|---|---|
| 값 추출·분류 | 업무별로 동일한 정답 검사와 기준선의 통과율을 비교합니다. 전체 평균이 좋아도 핵심 업무의 통과율이 기준에 못 미치면 해당 업무는 옮기지 않습니다. |
| JSON·함수 호출 | HTTP 완료, 스키마/인자 유효성, 실제 값의 정답을 별도로 집계합니다. 중요 식별자나 필수 필드 하나의 오류도 허용할 수 없는 흐름이라면 그 요청에 별도 통과 기준을 둡니다. |
| 지연·안정성 | 응답 시간의 중앙값(P50)과 95백분위(P95)를 예상 부하에서 비교합니다. 실패율이나 대체 호출률이 높아졌다면 모드만 바꾸기 전에 특정 모델·시간대·요청 유형에 몰리는지 확인합니다. |
| 추정 비용 | 같은 데이터에서 요청당 추정 비용을 비교합니다. 입력·출력 토큰 수만으로 비용을 비교하지 않으며, 실제 청구액은 Cost Management에서 확인합니다. |
| 데이터·모델 정책 | 리소스 카탈로그에 보이는 모델과 조직이 허용한 모델을 구분하고, 테스트에서 선택된 모델과 데이터 처리 위치가 허용 범위를 벗어나지 않는지 확인합니다. |

예를 들어 승인 시점에 “핵심 JSON 샘플에 스키마 위반 0건, 업무 정답률은 기존 모델
이상, P95는 서비스 목표 이내”라고 정하면, 응답 자체가 성공해도 스키마 위반이
나온 업무는 전환하지 않습니다. 이 조건은 예시이며, 테스트 데이터나 서비스 목표에
맞게 조정합니다. 모드·모델 집합을 한 번에 하나만 바꾸고 같은 데이터를 재실행하면
어떤 변경으로 결과가 달라졌는지 비교할 수 있습니다.

## 공식 참고 자료

* [지원 모델·지역·버전](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models)
* [요청별 라우팅 제어](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-routing-controls)
* [워크로드 품질·지연·비용 평가](https://learn.microsoft.com/azure/foundry/openai/how-to/evaluate-model-router)
