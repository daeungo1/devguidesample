---
title: "Model router 자동 선택: 후보 모델·라우팅 모드·용량"
description: 별도 라우팅 로직을 개발하지 않고 Foundry model router를 쓰기 위한 후보 모델 범위, 모드, API 제약과 운영 기준을 설명합니다.
document_type: guide
services: [microsoft-foundry]
technologies: [rest-api]
tags: [design, operate]
topic_order: 1
status: current
verification_status: verified
sources_checked_at: 2026-12-14
last_verified: 2026-12-14
review_cycle_days: 90
applies_to: [Microsoft Foundry, model-router 2025-11-18]
official_sources:
  - title: How model router works
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-how-it-works
  - title: Call model router with Responses, Chat Completions, or Messages
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-apis
  - title: Deploy and configure model router
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-configure
  - title: Control model router routing per request (preview)
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-routing-controls
  - title: Monitor model router in Microsoft Foundry
    url: https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/monitor-model-router
  - title: Monitor model deployments in Microsoft Foundry Models
    url: https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/monitor-models
  - title: Supported models, regions, and versions for model router
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models
  - title: Quotas and limits for model router
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-quotas
  - title: Use model router with AI Gateway
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-ai-gateway
  - title: What's new in model router in Microsoft Foundry Models
    url: https://learn.microsoft.com/azure/foundry/foundry-models/whats-new-model-router
---

# Model router 자동 선택: 후보 모델·라우팅 모드·용량

[Model router 개요](../index.md)의 실측에서 같은 호출 이름으로 서로 다른 모델이
응답했습니다. 운영 구성을 설계할 때는 **어떤 모델이 후보인지**, **선택된 모델을
어느 용량에서 실행하는지**, **누가 백엔드 정책을 적용하는지**를 나눠 봅니다.

## 후보 모델 집합과 라우팅 모드 { #model-selection }

라우터는 사용 가능한 후보를 좁힌 뒤 순위를 매깁니다. 모드가 Quality여도 모델 풀이나
허용 목록 밖의 모델, 해당 리전에서 사용할 수 없는 모델, 요청의 필수 기능을 처리할
수 없는 모델까지 후보가 되는 것은 아닙니다.

| 처리 단계 | 라우터가 답하는 질문 | 앱이나 운영자가 제어하는 값 |
|---|---|---|
| 후보 필터링 | 이 요청을 처리할 수 있는 모델이 무엇인가 | 승인된 배포 모델 집합, API 형식, 구조화 출력·도구 같은 요청 기능 |
| 순위 산정 | 남은 후보 중 어떤 모델을 먼저 시도할 것인가 | Balanced·Quality·Cost |
| 실행과 대체 | 선택 모델이 어느 용량에서 실행되며, 실패하면 무엇을 시도하는가 | [배포 유형과 용량](#capacity), 남아 있는 후보 수 |

예를 들어 기존 Chat Completions 앱에 함수 도구를 추가하면, 비용 모드만 그대로
유지해도 요청을 처리할 수 있는 후보가 달라질 수 있습니다. 모델이 답을 잘못 냈지만
요청 자체는 성공했다면, 그 오답은 재시도 가능한 서비스 오류가 아닙니다. 앱의 업무
검증을 라우터의 장애 대체 동작에 맡기지 않습니다.

이 구성을 쓰면 앱에 프롬프트 분류기나 `if`/`else` 모델 매핑을 넣지 않아도 됩니다.
정책은 리소스나 배포에 설정하고 앱은 동일한 `model` 이름으로 요청합니다. 애플리케이션에는
기존 API 호출, 응답 형식 검사, 실제 선택 모델 기록을 남깁니다. 라우터가 고른 모델이
업무에서 맞는 답을 냈는지는 라우팅 성공과 별도로 검증해야 합니다.

| 제어 지점 | 후보에 미치는 영향 |
|---|---|
| 모델 풀과 리전 | 라우터 버전이 제공하는 모델 중 해당 리전과 배포 유형에서 쓸 수 있는 모델이 후보입니다. |
| 리소스 또는 배포의 모델 설정 | `auto`는 리소스의 설정, 배포형은 라우터 배포의 모델 집합을 사용합니다. 승인된 후보만 허용하려면 전체 풀 대신 모델을 명시합니다. |
| 요청 형식과 기능 | API 형식, 구조화된 출력, 함수 도구 등에서 요구하는 기능을 처리할 수 있는 후보를 남깁니다. |

| 모드 | 같은 후보 집합에서의 선택 기준 |
|---|---|
| Balanced | 가장 높은 품질에 가까운 후보 중 비용이 낮은 모델을 고릅니다. 기본 모드입니다. |
| Quality | 비용보다 품질을 우선합니다. |
| Cost | 더 넓은 품질 범위에서 낮은 비용을 우선합니다. |

전체 모델 풀은 같은 라우터 버전 안에서도 바뀝니다. 허용 모델을 명시한 배포에서는 새
모델이 자동 추가되지 않으므로 지원 종료 모델을 [지원 목록](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models#supported-models)과
대조합니다. [모델 가용성 표](../routing-evaluation/index.md#availability)는 공식 모델 풀,
실습 리소스의 카탈로그와 실제 호출에서 확인한 모델을 구분합니다.

### 모델 후보의 통제 수준 { #candidate-controls }

| 요구 사항 | 적용할 선택 기준 |
|---|---|
| 새 모델 도입을 자동으로 반영 | 전체 모델 풀을 사용하되 모델 추가·제거가 확인되면 대표 요청으로 회귀를 확인합니다. |
| 구독 정책으로 모델 사용 범위를 제한 | 배포형 라우터의 모델 집합을 승인 범위로 제한합니다. `auto`라면 관리자가 리소스의 기본 모델 집합을 제어합니다. |
| 같은 앱의 일부 요청만 다른 모드나 후보로 실행 | `routing_config.mode` 또는 `routing_config.models` (Public Preview)를 사용합니다. 이 설정은 배포나 리소스가 허용한 범위를 넓히지 못합니다. |
| 규정·출력 계약 때문에 항상 동일 모델 사용 | 해당 요청 유형에는 직접 배포를 유지하는 방법을 비교합니다. 두 모델이 모두 허용된다는 사실만으로 출력과 성능의 동등성이 보장되지는 않습니다. |

## API 형식과 파라미터 호환성 { #api-contract }

| 형식 | 엔드포인트와 경로 | 주요 적용 범위 |
|---|---|---|
| Responses API (GA) | 리소스 또는 프로젝트의 `POST /openai/v1/responses` | 스트리밍, 함수 도구, 구조화된 출력, 이미지 입력, `previous_response_id`, 백그라운드 모드 및 내장 도구 |
| Chat Completions API | 리소스 또는 프로젝트의 `POST /openai/v1/chat/completions` | 기존 `messages` 형식의 클라이언트 |
| Messages API (Public Preview) | 리소스의 `POST /anthropic/v1/messages` | Claude 전용. 같은 Foundry 리소스에 지원 버전의 Global Standard Claude 배포가 없으면 HTTP 400 |

Responses의 `model` 필드는 **응답한 모델**을 알려 주며, **요청이 어느 배포 용량에서
처리됐는지**는 표시하지 않습니다. Foundry 직접 호출에서는 선택된 모델이 지원하지
않는 선택적 파라미터가 생략될 수 있습니다. 모든 파라미터를 필수로 취급해야 한다면
[`routing_config.require_parameters` (Public Preview)](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-apis#how-model-router-handles-parameters)의
제약을 확인합니다. AI Gateway는 [별도의 호환성 규칙](#gateway)을 따릅니다.

## 모델 선택 확인: 요청별 로그와 대시보드 { #observability }

**요청 한 건은 응답의 최상위 `model`, 기간별 분포는 배포의 Monitor 탭**에서 봅니다.
요청의 `model`에는 `auto` 또는 배포 이름을 보내지만, 응답의 `model`에는 실제로
처리한 모델이 들어갑니다. [60건 반복 검증](../routing-evaluation/index.md#results)은
대시보드가 아니라 이 응답 필드를 요청마다 읽어 모델을 집계했습니다.

라우터 버전 `2025-11-18`은 **선택을 담당하는 배포의 버전**입니다. 응답에
`gpt-6-luna-2026-09-22`처럼 버전이 붙어 있다면 이는 **답변을 생성한 모델**의 버전입니다.
실측에서는 날짜가 없는 이름도 반환됐으므로 로그에는 응답 값을 그대로 보존하고,
표기되지 않은 버전을 추정하지 않습니다.

| 확인 대상 | 확인 위치 | 읽는 값 |
|---|---|---|
| 호출한 요청 한 건의 최종 모델 | Responses 또는 Chat Completions 응답 JSON, 혹은 해당 필드를 남긴 앱 로그 | 응답의 `model`. 기본 호출에서도 읽을 수 있습니다. |
| 적용 모드와 실패 후 대체 호출 | `Foundry-Features: ModelRouterControls=V1Preview`를 보낸 응답 | `model_selection_details.model_router_details`의 `mode`와 `routing_trace[].attempts[]`. 각 시도의 모델과 HTTP 상태를 순서대로 봅니다. |
| 배포의 기간별 모델 분포 | Foundry 포털 → **Build → Models → model router 배포 → Monitor → Requests by model** | 최근 24시간·7일·30일 중 선택한 기간의 모델별 요청 비중입니다. **Fallback by source model**은 대체 호출이 시작된 모델을 집계합니다. |
| Azure Monitor에서 모델별 추세 | Azure 포털 → **Foundry 리소스 → Monitoring → Metrics** | **Model Requests**를 선택한 후 `ModelDeploymentName`을 라우터 배포 이름으로 필터링하고 `ModelName`으로 분할합니다. |

포털에서 요청 한 건을 바로 체험하려면 배포의 플레이그라운드를 열어 응답에 표시되는
모델을 확인합니다. **Monitor**는 배포 단위의 집계 화면이므로 개별 요청의 정답이나
시도 순서를 대신 보여 주지 않으며, 배포 없이 쓰는 `auto`에는 그 호출 전용의 배포
Monitor 탭이 없습니다. `auto`도 응답의 `model`과 요청별 프리뷰 메타데이터는
읽을 수 있습니다.

운영 중 지연이 늘면 **Request latency**의 **Overall**에서 라우터 오버헤드와 모델
처리 시간을 구분하고 **By model**에서 느려진 모델을 찾습니다. 성공률이 떨어지면
**Request success rate over time**과 **Fallback rate over time**을 함께 봅니다.
**Requests by model**은 모델 구성 비율이지 정답률이 아닙니다. 업무별 정답이나
스키마 위반은 별도의 평가 결과나 앱 로그와 대조합니다.

나중에 특정 요청을 찾아야 한다면 앱 로그에 **상관관계 ID, 요청한 배포 이름 또는
`auto`, 응답의 `model`, HTTP 상태**를 함께 저장합니다. 프롬프트·답변 본문과
인증 헤더는 이 모델 선택 로그에 남기지 않습니다. 서비스의 리소스 로그를 Log
Analytics로 보낼 때는 [진단 설정](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/monitor-models#configure-diagnostic-settings)이
별도로 필요합니다. 이 글의 요청별 라우팅 데이터는 리소스 로그나 KQL이 아니라
API 응답에서 얻었습니다.

Responses를 스트리밍할 때는 `response.completed` 이벤트의 `response` 객체에서
`model`과 프리뷰 상세를 읽습니다. 프리뷰 필드는 생략될 수 있으며, 항목이 없다고
시도 또는 대체 호출이 없었다고 단정하지 않습니다. **한 `routing_trace` 항목 안**에
시도가 여러 개면 모델 대체 호출을 관측한 것입니다. 여기에는 처음 검토한 전체
후보의 순위나 점수가 아니라 실제 시도가 표시됩니다. 어느 PTU·종량제 배포 또는
라우터 관리 용량이 처리했는지도 이 메타데이터가 알려 주지 않습니다.

[PowerShell로 모델과 시도 순서 확인](../responses-smoke-test/index.md#routing-log)에
실제 응답 필드를 읽는 예를 두었습니다. 이어서 [배포의 모델별 분포 확인](../responses-smoke-test/index.md#monitor-check)에서
앱이 기록한 모델과 Foundry·Azure Monitor의 집계를 같은 시간 범위에서 비교합니다.
[Azure Monitor 대조 실측](../responses-smoke-test/index.md#metrics-observation)에서는
별도 배포의 Responses 응답 5건이 모델별 집계와 일치했습니다.

## 배포 쿼터와 모델 실행 용량 { #capacity }

**라우터의 요청 한도**와 **선택한 모델을 실행하는 용량**은 다른 개념입니다.
배포형 라우터에는 할당한 용량 단위만큼 TPM(분당 토큰)·RPM(분당 요청) 한도가
있습니다. `auto`는 미할당 Global Standard 라우터 쿼터를 씁니다. West US 3에서는
미할당분 전체, 다른 지원 리전에서는 그 1%를 단위 기준으로 올림한 값이 한도입니다.
Tier 1에서 미할당분이 1,000단위일 때의 10,000 TPM·10 RPM은 고정 기본값이 아닙니다.

라우터가 모델을 고른 뒤 같은 Foundry 리소스에 이름과 버전이 정확히 일치하는 배포가
있으면 먼저 사용합니다(Public Preview). 각 단계에 맞는 배포가 없거나 HTTP 429처럼
재시도 가능한 오류가 나면 같은 모델의 다음 용량을 시도합니다.

| 순서 | 용량 | 비용 또는 다음 동작 |
|---|---|---|
| 1 | OpenAI 모델의 자체 PTU 배포 | 이미 확보한 처리량을 사용하므로 요청에는 라우팅 요금만 추가됩니다. |
| 2 | 같은 모델의 자체 종량제 배포 | 배포 사용 요금과 라우팅 요금이 붙습니다. |
| 3 | 라우터 관리 용량 | 선택된 모델의 사용 요금과 라우팅 요금이 붙습니다. |
| 4 | 다음 순위 모델 | 라우터 관리 용량에서도 재시도 가능한 오류가 나면 다음 모델에 같은 용량 선택 순서를 적용합니다. |

`auto`는 Global Standard로만 데이터를 처리합니다. 처리 위치를 데이터 존으로 제한해야
한다면 배포형의 Data Zone Standard와 해당 리전의 지원 여부를 확인합니다.

## 참고: AI Gateway alias와 백엔드 정책 { #gateway }

AI Gateway의 자동 모델 선택(Public Preview)에서는 라우터가 **alias에 등록된
모델의 순위**를 계산하고, gateway가 **정책과 우선순위·가중치**를 적용해 실제
백엔드를 고릅니다. 백엔드는 Foundry·Azure OpenAI 배포일 수도 있고, 라우터가 지원하는
모델을 제공하는 외부 공급자나 OpenAI 호환 엔드포인트일 수도 있습니다.

[![AI Gateway의 자동 모델 선택: 앱이 하나의 alias를 호출하면 gateway가 인증·토큰·비용 정책을 적용하고, model router의 순위와 우선순위·가중치를 조합해 백엔드를 선택](../images/model-router-ai-gateway.png)](../images/model-router-ai-gateway.png)

*출처: Microsoft Learn, [Use model router with AI Gateway](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-ai-gateway).*

Gateway의 **Model first**는 후보 모델을 고른 뒤 우선순위를 적용하고,
**Priorities first**는 가장 높은 우선순위 그룹 안에서 모델을 고릅니다. alias에서는
백엔드들이 공통으로 지원하는 API만 사용할 수 있습니다.
`previous_response_id`로 이어지는 Responses 요청처럼 Foundry 직접 호출과 동작이 다른
경로는 [AI Gateway 제약](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-ai-gateway#limitations)을
확인합니다. 이번 실습은 Foundry에 직접 호출했으며 gateway를 배포하지 않았습니다.

## 공식 참고 자료

* [후보 모델, 라우팅 모드 및 용량 선택](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-how-it-works)
* [지원 모델·리전·버전](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models)
* [Auto와 배포형의 쿼터](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-quotas)
* [Foundry 배포 Monitor 탭과 요청별 라우팅 상세](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/monitor-model-router)
* [AI Gateway alias 구성과 제약](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-ai-gateway)
