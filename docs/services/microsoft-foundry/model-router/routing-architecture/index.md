---
title: "Model router 라우팅 구조: 후보·용량·AI Gateway alias"
description: Foundry model router의 후보 모델과 라우팅 모드, 동일 모델의 용량 전환, API 제약과 AI Gateway의 백엔드 선택 순서를 설명합니다.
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
  - title: Supported models, regions, and versions for model router
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models
  - title: Quotas and limits for model router
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-quotas
  - title: Use model router with AI Gateway
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-ai-gateway
  - title: What's new in model router in Microsoft Foundry Models
    url: https://learn.microsoft.com/azure/foundry/foundry-models/whats-new-model-router
---

# Model router 라우팅 구조: 후보·용량·AI Gateway alias

[Model router 개요](../index.md)의 실측에서 같은 호출 이름으로 서로 다른 모델이
응답했습니다. 운영 구성을 설계할 때는 **어떤 모델이 후보인지**, **선택된 모델을
어느 용량에서 실행하는지**, **누가 백엔드 정책을 적용하는지**를 나눠 봅니다.

## 후보 모델 집합과 라우팅 모드 { #model-selection }

라우터는 사용 가능한 후보를 좁힌 뒤 순위를 매깁니다. 모드가 Quality여도 모델 풀이나
허용 목록 밖의 모델, 해당 리전에서 사용할 수 없는 모델, 요청의 필수 기능을 처리할
수 없는 모델까지 후보가 되는 것은 아닙니다.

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
대조합니다. 모델 카탈로그에 있다는 사실과 구독에서 그 모델을 개별 배포할 수 있다는
사실은 다릅니다. [실습](../responses-smoke-test/index.md#observations)은 라우터 응답과
카탈로그를 확인했으며 개별 모델 배포는 하지 않았습니다.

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

## AI Gateway alias와 백엔드 정책 { #gateway }

AI Gateway의 자동 모델 선택(Public Preview)에서는 라우터가 **alias에 등록된
모델의 순위**를 계산하고, gateway가 **정책과 우선순위·가중치**를 적용해 실제
백엔드를 고릅니다. 백엔드는 Foundry·Azure OpenAI 배포일 수도 있고, 라우터가 지원하는
모델을 제공하는 외부 공급자나 OpenAI 호환 엔드포인트일 수도 있습니다.

[![AI Gateway의 자동 모델 선택: 앱이 하나의 alias를 호출하면 gateway가 인증·토큰·비용 정책을 적용하고, model router의 순위와 우선순위·가중치를 조합해 백엔드를 선택](../images/model-router-ai-gateway.png)](../images/model-router-ai-gateway.png)

*출처: Microsoft Learn, [Use model router with AI Gateway](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-ai-gateway).*

| 설정 | 적용 방식 |
|---|---|
| `autoModelSelection.objective` | `Balanced`, `Quality`, `Cost` 중 모델 순위 기준을 지정합니다. |
| Model first | 모든 그룹에서 최적 후보 모델을 고른 뒤 그 모델이 있는 그룹 중 우선순위가 가장 높은 곳을 사용합니다. |
| Priorities first | 가장 높은 우선순위 그룹 안에서만 모델을 고릅니다. |
| Priority / Weight | Priority는 0–100이며 낮은 값이 우선합니다. Weight는 1–100이며 같은 모델·우선순위의 백엔드 사이에서 요청을 나눕니다. |

예를 들어 우선순위 0에 모델 A, 우선순위 1에 모델 B가 있고 현재 프롬프트에 B가 더
적합하다면, Model first는 B를 선택하고 Priorities first는 A를 선택합니다. 가중치는
A와 B의 모델 순위를 뒤집는 값이 아니라, 모델과 우선순위가 같은 백엔드가 여러 개일 때
트래픽을 나누는 값입니다.

alias는 모든 백엔드가 공통으로 지원하는 API 형식만 제공합니다. Claude와 OpenAI 모델은
한 alias에 섞을 수 없고, 백엔드가 지원하지 않는 파라미터는 변환 없이 오류를 반환합니다.
Responses에서 `previous_response_id`로 이어지는 요청은 순위를 다시 매기지 않고 이전
백엔드로 갑니다. 프리뷰 동안 자동 모델 선택에 라우팅 요금은 없지만 gateway와
백엔드 사용 요금은 별도입니다. 이 절은 공식 문서 기준이며 실습에서는 gateway를 만들지
않았습니다.

## 공식 참고 자료

* [후보 모델, 라우팅 모드 및 용량 선택](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-how-it-works)
* [지원 모델·리전·버전](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models)
* [Auto와 배포형의 쿼터](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-quotas)
* [AI Gateway alias 구성과 제약](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-ai-gateway)
