---
title: "Microsoft Foundry model router: 자동 모델 선택과 Azure 검증"
description: 별도 모델 선택기를 만들지 않고 Foundry model router를 사용하는 흐름과 실제 Azure 요청의 선택 모델·정답률·가용 후보를 정리합니다.
document_type: guide
services: [microsoft-foundry]
technologies: [rest-api]
tags: [design, evaluate]
status: current
verification_status: verified
sources_checked_at: 2026-12-14
last_verified: 2026-12-14
review_cycle_days: 90
applies_to: [Microsoft Foundry, model-router 2025-11-18]
official_sources:
  - title: What is model router?
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router
  - title: Call model router with Responses, Chat Completions, or Messages
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-apis
  - title: Monitor model router in Microsoft Foundry
    url: https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/monitor-model-router
  - title: Quotas and limits for model router
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-quotas
  - title: Use model router with AI Gateway
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-ai-gateway
  - title: Evaluate model router for your workload
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/evaluate-model-router
---

# Microsoft Foundry model router: 자동 모델 선택과 Azure 검증

## 핵심 흐름: 단일 호출 이름과 실제 응답 모델 { #message }

Microsoft Foundry model router를 쓰면 앱에 개별 모델 이름을 선택하는 로직을 넣지
않아도 됩니다. 앱은 라우터 이름으로 요청하고, 라우터는 요청에 맞는 모델을 고르며,
응답에는 실제로 처리한 모델이 표시됩니다. 예를 들어 고객지원 앱은 티켓 ID를
추출하는 요청과 여러 조건을 계산하는 요청을 같은 라우터에 보낼 수 있습니다.
라우터는 **어느 모델을 호출할지** 정하며, 답이 업무상 맞는지까지 판정하지는 않습니다.

1. 앱이 Responses API에 `model: "auto"` 또는 라우터 배포 이름을 보냅니다.
2. 라우터가 리전·설정·요청 기능에 맞는 후보를 남기고, 라우팅 모드에 따라 모델 순위를 매깁니다.
3. 선택된 모델을 실행할 용량을 찾고, 응답의 `model`에 실제로 답한 모델을 표시합니다.

[![Model router의 요청 처리: 적격 모델을 찾고 Balanced·Quality·Cost 기준으로 순위를 매긴 뒤, 선택한 모델의 PTU·종량제·라우터 관리 용량을 순서대로 확인](images/model-router-request-flow.png)](images/model-router-request-flow.png)

*출처: Microsoft Learn, [How model router works](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-how-it-works).
그림의 모델명은 설명용 예이며 아래 Azure 실측과는 구분합니다.*

2026-12-14 East US 2에서 모델 선택 코드 없이 Global Standard 라우터 배포 이름
하나로 다섯 유형의 요청을 보냈습니다. 기본 호출은 프리뷰 헤더나 개별 모델 배포
없이 세 모델을 골랐습니다. 같은 프롬프트에 라우팅 모드만 바꿔 요청했을 때는
선택 모델과 정답 기준 통과 횟수도 달라졌습니다.

| 조건 | HTTP 200 및 완료 | 업무 정답 | 선택 결과 |
|---|---:|---:|---|
| 기본 | 15/15 | 6/15 | 값 추출·분류는 `gpt-5.6-luna`, 계산·코드 추적은 `gpt-5.4-nano`, 구조화 출력은 `DeepSeek-V4.1-Flash-2026-09-10` |
| Balanced (요청별 지정) | 15/15 | 6/15 | 이번 표본에서는 기본 호출과 같은 모델 조합 |
| Quality (요청별 지정) | 15/15 | 12/15 | 5개 모델, 계산 유형은 0/3 |
| Cost (요청별 지정) | 15/15 | 15/15 | 2개 모델, 이번 표본에서 지연 중앙값과 출력 토큰은 가장 큼 |

이 실험에서 앱의 **모델 선택기**는 없애도 됐지만 **업무 응답 검사**까지 없앨 수는
없었습니다. 특히 기본 호출은 HTTP 200이어도 JSON Schema에 맞지 않는 답을 반환한
사례가 있었습니다. 모드 이름은 실제 비용·속도·정답률을 보장하지 않습니다.
[반복 검증 결과](routing-evaluation/index.md#results)에는 모드별 선택 모델과 실패 사례를,
[가용 모델 확인](routing-evaluation/index.md#availability)에는 공식 풀·카탈로그·실호출의
차이를 정리했습니다.

특정 요청에 **어떤 모델이 답했는지**는 응답의 `model`이나 그 값을 남긴 앱 로그에서
확인합니다. 배포의 **전체 모델 분포**는 Foundry의 **Monitor → Requests by model**에서
확인합니다. [요청별 로그와 대시보드](routing-architecture/index.md#observability)에
각 화면과 필요한 필드를 정리했습니다.

## 읽기 순서: 모델 선택 원리·실측 결과·재현 절차 { #reading-order }

| 필요한 것 | 시작 지점 |
|---|---|
| 첫 호출과 선택 모델 확인 | [Responses API 실습](responses-smoke-test/index.md). Foundry를 준비한 뒤 `auto`와 배포형을 비교하는 15분 내외의 유료 실습입니다. |
| 모델이 달라지는 이유 확인 | [자동 선택 원리와 제어 범위](routing-architecture/index.md#model-selection). 후보 집합, 순위, 실행 용량을 분리해 설명합니다. |
| 요청 로그·집계 대시보드 설정 | [요청별 로그와 대시보드](routing-architecture/index.md#observability). 개별 응답 모델과 기간별 모델 분포를 확인합니다. |
| 운영 전 성능과 품질 판단 | [자동 선택 반복 검증](routing-evaluation/index.md)과 [도입 체크리스트](routing-evaluation/index.md#adoption). 실측의 한계를 이해하고 단일 모델 기준선과 비교합니다. |

## 호출 방식 선택: Auto와 배포형 라우터 { #entry-points }

Responses와 Chat Completions는 앱이 쓰는 **API 형식**입니다. `auto`와 배포 이름은
Foundry에 보낼 **호출 대상**입니다. 배포형 자동 선택을 사용하려면
`POST /openai/v1/responses`의 `model` 값을 라우터 배포 이름으로 둡니다.
요청 형식은 기존 Responses 클라이언트와 같고 기본 자동 선택에 프리뷰 헤더는 필요하지 않습니다.

```json
{
  "model": "model-router",
  "input": "Return only the ticket ID from this sentence: Dispatch filed ticket OPS-0142 on Tuesday."
}
```

| 필요한 것 | 시작 지점 | 확인할 조건 |
|---|---|---|
| 배포 없이 라우팅 응답 확인 | Foundry `auto` | Public Preview, Global Standard, 구독의 미할당 쿼터에 따른 요청 한도 |
| 전용 요청 한도와 라우터별 후보·정책 | model router 배포 이름 | 배포 쿼터, 허용 모델 집합, 처리 위치에 맞는 배포 유형 |
| 항상 같은 추론 모델 사용 | 해당 모델의 직접 배포 이름 | 모델을 바꾸면 응답 계약이 깨지는 요청에 적합. 자동 모델 선택은 하지 않습니다. |

처음에는 정책이 허용하는 실험 환경에서 `auto`로 호출과 응답을 확인합니다. 프리뷰를
사용할 수 없거나 모델 집합·할당량을 제어해야 한다면 `auto`를 건너뛰고 배포형으로
시작합니다. 기존 앱을 옮길 때는 현재 모델을 비교 기준으로 유지하고, 라우터로 바꾼 뒤에도
기존 응답 계약과 업무 정답 기준을 통과하는지 확인합니다.

Claude를 배포할 수 없는 구독이라면 Messages API를 적용 범위에서 빼고, 허용 모델로
Responses 또는 Chat Completions를 평가합니다. 이번 실습에서도 두 API는 Claude 없이
성공했습니다. 반면 Messages의 HTTP 400은 성공 검증이 아니라 Claude 전제조건이
빠졌을 때의 결과입니다.

이미 gateway를 쓰면서 여러 백엔드를 alias 뒤에 두는 팀은
[AI Gateway 자동 모델 선택](routing-architecture/index.md#gateway)도 참고할 수
있습니다. Foundry에서 요청별 모델을 자동 선택하는 데 gateway는 필요하지 않습니다.

## 운영 전 검증: 단일 모델 기준선과 전환 조건 { #workload-evaluation }

운영 전에는 대표 요청을 현재 단일 모델과 배포형 라우터에 같은 조건으로 보내고,
품질·P50/P95 지연·요청당 추정 비용을 함께 비교합니다. 대표 요청을 업무별로 나눠
평가하면 전체 평균이 좋아져도 특정 요청 유형의 품질이 떨어지는 경우를 찾기 쉽습니다.

| 전환 판단 기준 | 확인 방법 |
|---|---|
| 요청 유형별 품질 | 같은 프롬프트·출력 제한·평가 기준으로 비교하고 중요한 유형에 따로 통과 기준을 둡니다. |
| 지연·비용 | 응답에 기록된 모델 분포와 P50/P95, 추정 비용을 같이 봅니다. 소수 프롬프트를 반복한 결과를 비용 절감 근거로 쓰지 않습니다. |
| 정책·데이터 처리 범위 | 승인된 모델과 구독에서 쓸 수 있는 리전·배포 유형의 교집합을 확인합니다. 특정 업무가 항상 같은 모델을 요구하면 그 업무는 직접 배포를 유지하는 방법도 비교합니다. |

**권장 전환 순서**는 기준선 비교 → 제한된 트래픽 → 범위 확대입니다. 모델 분포가
바뀌었다는 사실만으로 롤백하지는 않습니다. 그 변화와 함께 품질·출력 계약·지연 기준이
깨졌는지 확인하고, 위반 시 기존 모델 경로로 되돌릴 조건을 전환 전에 합의합니다.
[도입 체크리스트](routing-evaluation/index.md#adoption)에 지표별 판정 방법을 정리했습니다.

## 적용 범위: 미리 보기 기능과 실측 경계 { #constraints }

배포형 Responses와 Chat Completions는 Azure에서 호출을 확인했습니다. `auto`도
실제로 호출했지만, 실제 호출 성공과 기능의 Public Preview 상태는 별개입니다.
내 배포 용량으로의 라우팅과 AI Gateway 자동 모델 선택은
[공식 동작 기준](routing-architecture/index.md#capacity)에 정리했으며 이번 Azure 실습에서는
배포하거나 검증하지 않았습니다. 발표 당시 변경 사항은
[2026-11-24 Azure Daily Update](../../../azure-daily-update/2026-11-24/index.md#model-router)를
참고하세요.

## 공식 참고 자료

* [Model router 개요](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router)
* [Model router API별 호출 형식](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-apis)
* [워크로드에서 model router 평가](https://learn.microsoft.com/azure/foundry/openai/how-to/evaluate-model-router)
