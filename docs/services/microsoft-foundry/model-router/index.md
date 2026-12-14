---
title: "Microsoft Foundry model router: Responses API와 자동 모델 선택"
description: 한 이름으로 호출한 Microsoft Foundry model router가 응답 모델을 고르는 흐름과 Azure 실측 결과를 소개하고, Auto·배포형 라우터·AI Gateway의 선택 기준을 설명합니다.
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
  - title: Quotas and limits for model router
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-quotas
  - title: Use model router with AI Gateway
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-ai-gateway
  - title: Evaluate model router for your workload
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/evaluate-model-router
---

# Microsoft Foundry model router: Responses API와 자동 모델 선택

## 핵심 흐름: 단일 호출 이름과 실제 응답 모델 { #message }

Microsoft Foundry model router를 쓰면 앱에 개별 모델 이름을 선택하는 로직을 넣지
않아도 됩니다. 앱은 라우터 이름으로 요청하고, 라우터는 요청에 맞는 모델을 고르며,
응답에는 실제로 처리한 모델이 표시됩니다.

1. 앱이 Responses API에 `model: "auto"` 또는 라우터 배포 이름을 보냅니다.
2. 라우터가 요청을 처리할 수 있는 후보를 골라 순위를 매기고 사용할 용량을 찾습니다.
3. 앱이 응답의 `model`에서 실제로 호출된 모델을 확인합니다.

[![Model router의 요청 처리: 적격 모델을 찾고 Balanced·Quality·Cost 기준으로 순위를 매긴 뒤, 선택한 모델의 PTU·종량제·라우터 관리 용량을 순서대로 확인](images/model-router-request-flow.png)](images/model-router-request-flow.png)

*출처: Microsoft Learn, [How model router works](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-how-it-works).
그림의 모델명은 설명용 예이며 아래 Azure 실측과는 구분합니다.*

2026-12-14 East US 2에서 Microsoft Entra ID로 이 흐름을 확인했습니다. 먼저 배포가
0개인 리소스에서 `auto`를 호출한 뒤, 같은 프롬프트를 Global Standard 라우터 배포에
보냈습니다. Responses 요청 4건은 모두 HTTP 200과 `completed`를 반환했습니다.

| 같은 요청의 입력 | `auto`에서 응답한 모델 | 배포형에서 응답한 모델 |
|---|---|---|
| HTTP 404의 의미를 한 문장으로 설명 | `gpt-6-luna` | `gpt-6-luna` |
| 캐시 적중률이 바뀌었을 때 평균 지연 계산 | `gpt-5.4-nano` | `gpt-5.4-nano` |

두 경로에서 같은 입력에는 같은 모델이, 다른 입력에는 다른 모델이 관측됐습니다.
이 결과만으로 다음 호출의 모델을 예측하거나 두 경로의 품질·속도·비용을 비교할 수는
없습니다. 토큰 수와 요청 한도, Claude가 없는 구독에서의 응답은
[실습 관측값](responses-smoke-test/index.md#observations)에 따로 기록했습니다.

## 읽기 순서: 서비스 개요·라우팅 구조·Azure 실습 { #reading-order }

| 순서 | 문서 | 확인할 내용 |
|---|---|---|
| 1 | 서비스 개요 | 앱이 호출한 이름과 실제 응답 모델의 차이, 호출 방식 선택 |
| 2 | [라우팅 구조와 제어 범위](routing-architecture/index.md) | API 형식별 후보, 모드, 내 배포 용량, gateway 정책과 백엔드 선택 |
| 3 | [Responses API 실습](responses-smoke-test/index.md) | Entra ID로 두 경로를 호출하고 HTTP 상태·모델·한도 헤더를 확인하는 15분 내외의 유료 실습 |

## 호출 방식 선택: Auto·배포형 라우터·AI Gateway { #entry-points }

Responses와 Chat Completions는 앱이 쓰는 **API 형식**입니다. `auto`와 배포 이름은
Foundry에 보낼 **호출 대상**이고, AI Gateway alias는 Foundry에 직접 호출하지 않을 때
앱이 사용할 **별도 진입점**입니다. 세 경로 모두 앱은 한 이름으로 호출하지만, 운영자가
관리하는 후보 집합과 한도가 다릅니다.

| 필요한 것 | 시작 지점 | 확인할 조건 |
|---|---|---|
| 배포 없이 라우팅 응답 확인 | Foundry `auto` | Public Preview, Global Standard, 구독의 미할당 쿼터에 따른 요청 한도 |
| 전용 요청 한도와 라우터별 후보·정책 | model router 배포 이름 | 배포 쿼터, 허용 모델 집합, 처리 위치에 맞는 배포 유형 |
| 앱이 고정 alias를 쓰면서 중앙에서 정책과 백엔드를 관리 | AI Gateway alias | 자동 모델 선택은 Public Preview이며, 백엔드가 공유하는 API 형식만 사용 |

Claude를 배포할 수 없는 구독이라면 Messages API를 적용 범위에서 빼고, 허용 모델로
Responses 또는 Chat Completions를 평가합니다. 이번 실습에서도 두 API는 Claude 없이
성공했습니다. 반면 Messages의 HTTP 400은 성공 검증이 아니라 Claude 전제조건이
빠졌을 때의 결과입니다.

## 운영 전 검증: 단일 모델 기준선과 전환 조건 { #workload-evaluation }

운영 전에는 대표 요청을 현재 단일 모델과 배포형 라우터에 같은 조건으로 보내고,
품질·P50/P95 지연·요청당 추정 비용을 함께 비교합니다. 대표 요청을 업무별로 나눠
평가하면 전체 평균이 좋아져도 특정 요청 유형의 품질이 떨어지는 경우를 찾기 쉽습니다.

| 전환 판단 기준 | 확인 방법 |
|---|---|
| 요청 유형별 품질 | 같은 프롬프트·출력 제한·평가 기준으로 비교하고 중요한 유형에 따로 통과 기준을 둡니다. |
| 지연·비용 | 응답에 기록된 모델 분포와 P50/P95, 추정 비용을 같이 봅니다. 두 프롬프트로 측정한 실습 수치를 비용 절감 근거로 쓰지 않습니다. |
| 정책·데이터 처리 범위 | 승인된 모델과 구독에서 쓸 수 있는 리전·배포 유형의 교집합을 확인합니다. 특정 업무가 항상 같은 모델을 요구하면 그 업무는 직접 배포를 유지하는 방법도 비교합니다. |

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
