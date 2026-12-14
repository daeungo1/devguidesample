---
title: Auto와 배포형 model router의 Responses API 실습
description: 두 호출 경로를 Microsoft Entra ID로 테스트하고 선택된 모델과 요청 한도를 확인합니다.
document_type: lab
services: [microsoft-foundry]
technologies: [azure-cli, powershell, rest-api]
tags: [deploy, evaluate]
topic_order: 3
status: verified
verification_status: verified
sources_checked_at: 2026-12-14
last_verified: 2026-12-14
review_cycle_days: 90
estimated_time: 15m
cost: paid
cleanup_required: true
official_sources:
  - title: Create a project for Microsoft Foundry
    url: https://learn.microsoft.com/azure/foundry/how-to/create-projects
  - title: "Quickstart: Get started with model router"
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router
  - title: Call model router with Responses, Chat Completions, or Messages
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-apis
  - title: Monitor model router in Microsoft Foundry
    url: https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/monitor-model-router
  - title: Monitor model deployments in Microsoft Foundry Models
    url: https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/monitor-models
  - title: Supported models, regions, and versions for model router
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models
  - title: Quotas and limits for model router
    url: https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-quotas
  - title: Role-based access control for Microsoft Foundry
    url: https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry
---

# Auto와 배포형 model router의 Responses API 실습

## 실습 목표: 동일 요청의 두 라우팅 경로 { #scope }

비어 있는 실습용 Foundry 리소스에서 `auto`를 먼저 호출하고, 라우터를 배포한 뒤
동일한 두 프롬프트를 다시 보냅니다. HTTP 상태, Responses 완료 상태와 실제 모델을
비교합니다. Claude를 배포하지 않으며, Messages API는 재현 절차에 포함하지 않습니다.
후보·용량을 고르는 규칙은 [라우팅 구조와 제어 범위](../routing-architecture/index.md)에
있습니다.
[자동 선택 반복 검증](../routing-evaluation/index.md)에는 입력을 다섯 유형으로 늘려
기본 호출과 모드를 비교한 결과를 별도로 정리했습니다.

## 실습 아키텍처: Entra ID·Foundry 리소스·Responses API { #architecture }

두 단계 모두 같은 Foundry 리소스 엔드포인트와 같은 두 입력을 사용합니다. 달라지는
값은 호출 본문의 `model`입니다. 먼저 개별 모델 배포와 라우터 배포가 없는 상태에서
`auto`를 호출하고, 그다음 라우터만 배포해서 같은 요청을 보냅니다.

![Azure 실습의 두 단계. PowerShell이 Entra 토큰으로 동일한 Foundry 리소스의 Responses API를 호출하며, 첫 단계는 배포 없이 auto, 둘째 단계는 Global Standard 배포 이름을 사용합니다. 응답 상태·실제 모델·한도 헤더를 비교합니다.](../images/responses-smoke-test-flow.svg)

| 구성 요소 | 실습에서 맡는 역할 |
|---|---|
| Azure CLI와 PowerShell | Entra ID 토큰을 얻어 합성 프롬프트와 함께 REST 요청을 보냅니다. |
| 실습 전용 Foundry 리소스 | 같은 리소스에서 배포 없는 `auto` 호출과 배포형 호출을 받습니다. |
| Global Standard 라우터 배포 | 두 번째 호출의 `model` 이름과 10단위의 전용 한도를 제공합니다. |
| HTTP 응답 | 실제 `model`, 완료 상태, 비어 있지 않은 텍스트와 한도 헤더를 검증합니다. |

PTU, 개별 Claude 또는 OpenAI 모델 배포, AI Gateway는 이 실습 구성에 포함하지 않습니다.

## 준비 환경과 비용 { #prerequisites }

1. [지원 리전](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models#supported-regions)에서
   실습 전용 [Foundry 프로젝트와 리소스](https://learn.microsoft.com/azure/foundry/how-to/create-projects)를
   준비합니다. 아래 예시는 `rg-example-model-router`와 East US 2를 사용합니다.
2. Foundry 프로젝트의 **Home**에서 프로젝트 엔드포인트를 확인합니다.
   이 예제는 URL에서 `/api/projects/<project>`를 제외한 **리소스 엔드포인트**를
   사용합니다. `$account`에는 프로젝트 이름이 아니라 리소스 이름을 입력합니다.
3. PowerShell 7에서 Azure CLI에 `az login`으로 로그인하고 실습 구독을 선택합니다.
   호출할 계정에는 리소스 범위의 **Foundry User**가 필요합니다. 라우터 배포를 만들
   권한과 Global Standard 쿼터 10단위(10,000 TPM·10 RPM)도 별도로 준비합니다.

실습은 짧은 합성 프롬프트만 보내고 각 응답을 512토큰으로 제한합니다. 호출에는
라우팅과 모델 사용 요금이 발생합니다. 정책상 `auto`를 쓸 수 없으면 아래 함수
정의까지만 실행하고 `auto` 호출 명령을 건너뛴 뒤, 배포형 호출로 진행합니다.
예상 소요 시간에는 신규 Foundry 리소스 생성과 권한 반영 대기 시간이 포함되지 않습니다.

## 배포 전 Auto 호출 { #auto-call }

같은 PowerShell 세션에서 `$group`과 `$account`를 실습용 값으로 바꿉니다.
계정 이름으로 리소스 URL을 구성하고, Entra 토큰은 메모리에만 보관합니다.
모델 입력과 응답 본문을 로그로 남기지 않습니다.

```powershell
$group = 'rg-example-model-router'
$account = '<foundry-resource-name>'
$endpoint = "https://$account.services.ai.azure.com"
$token = az account get-access-token --resource https://ai.azure.com --query accessToken -o tsv
if ($LASTEXITCODE -ne 0 -or -not $token) { throw 'Foundry token unavailable.' }
$headers = @{ Authorization = "Bearer $token" }

$inventory = az cognitiveservices account deployment list `
  --name $account --resource-group $group -o json
if ($LASTEXITCODE -ne 0) { throw 'Deployment inventory lookup failed.' }
if (($inventory | ConvertFrom-Json -NoEnumerate).Count -ne 0) {
    throw 'Use an empty lab resource.'
}

$prompts = @(
  'Reply in one sentence: What does HTTP 404 mean?'
  'A read-through cache has a 90% hit rate. Hits take 5 ms, misses take 80 ms. Compute average latency, then estimate it if hit rate falls to 75%. Show the two calculations and one caveat in at most four lines.'
)
function Invoke-RouterCheck([string]$Model, [string]$Prompt, [switch]$RoutingDetails) {
    $requestHeaders = $headers
    $payload = @{
        model = $Model; input = $Prompt; store = $false; max_output_tokens = 512
    }
    if ($RoutingDetails) {
        $requestHeaders = $headers + @{ 'Foundry-Features' = 'ModelRouterControls=V1Preview' }
        $payload.routing_config = @{ session_affinity = @{ strategy = 'none' } }
    }
    $body = $payload | ConvertTo-Json -Depth 4 -Compress
    $raw = Invoke-WebRequest -Method Post -Uri "$endpoint/openai/v1/responses" `
      -Headers $requestHeaders -ContentType 'application/json' -Body $body -TimeoutSec 60
    $result = $raw.Content | ConvertFrom-Json
    $text = $result.output.content | Where-Object { $_.type -eq 'output_text' -and $_.text }
    if ($raw.StatusCode -ne 200 -or $result.status -ne 'completed' `
        -or -not $result.model -or -not $text) {
        throw "Unexpected Responses result: HTTP $($raw.StatusCode), status $($result.status)."
    }
    $summary = [ordered]@{
        Requested = $Model
        Selected = $result.model
        Http = $raw.StatusCode
        Status = $result.status
        InputTokens = $result.usage.input_tokens
        OutputTokens = $result.usage.output_tokens
        TPM = $raw.Headers['x-ratelimit-limit-tokens'] -join ','
        RPM = $raw.Headers['x-ratelimit-limit-requests'] -join ','
    }
    if ($RoutingDetails) {
        $router = $result.model_selection_details.model_router_details
        $summary['RoutingMode'] = $router.mode
        $summary['RoutingTrace'] = if ($null -ne $router.routing_trace) {
            @(foreach ($entry in $router.routing_trace) {
                [pscustomobject]@{
                    Attempts = @(foreach ($attempt in $entry.attempts) {
                        [pscustomobject]@{ Model = $attempt.model; Http = $attempt.result.status }
                    })
                }
            })
        }
    }
    [pscustomobject]$summary
}
```

`auto` 호출이 허용된 실습 구독에서는 다음 명령으로 배포 없는 경로를 확인합니다.

```powershell
$prompts | ForEach-Object { Invoke-RouterCheck 'auto' $_ }
```

## Global Standard 배포 후 재호출

라우터가 `Succeeded` 상태가 될 때까지 기다린 뒤, 경로나 프롬프트를 바꾸지 않고
배포 이름만 `model`로 보냅니다.

```powershell
az cognitiveservices account deployment create `
  --name $account --resource-group $group --deployment-name model-router `
  --model-format OpenAI --model-name model-router --model-version 2025-11-18 `
  --sku-name GlobalStandard --sku-capacity 10 `
  --query properties.provisioningState -o tsv
if ($LASTEXITCODE -ne 0) { throw 'Router deployment failed.' }

$state = az cognitiveservices account deployment show `
  --name $account --resource-group $group --deployment-name model-router `
  --query properties.provisioningState -o tsv
if ($LASTEXITCODE -ne 0) { throw 'Router deployment lookup failed.' }
if ($state -ne 'Succeeded') { throw "Router is not ready: $state. Check its state before calling." }
```

`Succeeded`를 확인한 후 요청합니다.

```powershell
$prompts | ForEach-Object { Invoke-RouterCheck 'model-router' $_ }
```

## 요청별 모델 로그: 최종 모델과 라우팅 시도 { #routing-log }

위 명령이 출력하는 `Requested`는 요청의 호출 이름이고 `Selected`는 응답의 실제
`model`입니다. 최종 모델만 확인하려면 프리뷰 헤더 없이 이 두 값을 비교하면 됩니다.

적용 모드와 시도 순서까지 보려면 같은 세션에서 한 건을 더 보냅니다. 아래 옵션은
프리뷰 헤더를 추가합니다. 헤더가 기본으로 켜는 `adaptive` 세션 고정을 이번
독립 요청에는 적용하지 않도록 `session_affinity.strategy`를 `none`으로 보냅니다.

```powershell
Invoke-RouterCheck 'model-router' $prompts[0] -RoutingDetails | ConvertTo-Json -Depth 6
```

`RoutingMode`와 `RoutingTrace`가 `null`이면 서비스가 해당 프리뷰 필드를 보고하지
않은 것입니다. 이 경우에도 `Selected`로 최종 모델을 확인할 수 있습니다.
`RoutingTrace`는 출력 항목별 시도 목록을 유지합니다. 한 목록에 여러 시도가 있을 때
각 `Model`과 `Http`를 순서대로 비교합니다. 예제는 프롬프트·응답 텍스트·인증
토큰은 기록하지 않으며, 사용량은 입력·출력 토큰 **개수**만 출력합니다.

[반복 검증](../routing-evaluation/index.md#results)에서 티켓 ID를 추출한 Balanced
요청은 `Selected: gpt-5.6-luna`, 실제 모드 `balanced`, 시도 `gpt-5.6-luna:200`
이었습니다. 이는 대체 호출 없이 해당 모델이 성공한 사례입니다. 배포 전체에서
어떤 모델이 자주 쓰였는지는 [Foundry Monitor와 Azure Monitor](../routing-architecture/index.md#observability)로
확인합니다.

## 모델 분포 확인: Foundry와 Azure Monitor { #monitor-check }

```powershell
$checks = @($prompts | ForEach-Object { Invoke-RouterCheck 'model-router' $_ })
$checks | Group-Object Selected | Select-Object Name, Count
```

위 명령은 배포형으로 요청 두 건을 더 보내고, **응답에서 읽은 모델**을 집계합니다.
이제 같은 배포와 시간 구간을 대시보드에서 조회합니다.

1. **Foundry 포털**에서 **Build → Models → 실습 라우터 배포 → Monitor**로 들어가
   **Requests by model**을 봅니다. 기본 호출과 프리뷰 진단 호출을 모두 보냈다면
   같은 배포의 기간 집계에는 두 종류가 함께 들어갈 수 있습니다.
2. **Azure 포털**에서 **Foundry 리소스 → Monitoring → Metrics**를 엽니다.
   **Model Requests**와 **Sum**을 선택하고 `ModelDeploymentName`을 `model-router`로
   필터링한 뒤, **Apply splitting**에서 `ModelName`을 선택합니다. 요청을 보낸 시각이
   조회 범위에 들어가는지 확인합니다.
3. 값이 아직 없으면 시간 범위·배포 이름·대상 리소스를 먼저 확인한 뒤 다시 조회합니다.
   대시보드의 구간에 다른 트래픽이 섞여 있으면 위 두 건의 앱 집계와 총건수는 일치하지
   않습니다. 요청 한 건의 최종 모델을 확인할 때는 **응답의 `model`**을 기준으로 합니다.

### Azure Monitor 대조 결과 { #metrics-observation }

2026-12-14 East US 2의 별도 실습 배포에서 프리뷰 헤더 없이 Responses 요청
5건을 보냈습니다. 모두 HTTP 200 및 `completed`였으며, 같은 구간의 Azure Monitor
`ModelRequests`를 라우터 배포 이름으로 필터링하고 `ModelName`으로 나눴을 때
세 모델의 건수가 응답 집계와 일치했습니다.

| 모델 | 응답 `model` 집계 | Azure Monitor `ModelRequests` 합계 |
|---|---:|---:|
| `gpt-5.4-nano` | 2 | 2 |
| `gpt-5.6-luna` | 2 | 2 |
| `gpt-6-luna` | 1 | 1 |
| 합계 | 5 | 5 |

메트릭은 Azure Monitor API로 조회했습니다. Foundry 포털의 화면 경로는 공식 문서로
확인했으며 이 계정에서 별도로 열어 비교하지 않았습니다. 위 수치는 격리된 배포의
성공 요청 5건에 대한 대조로, 실패·재시도가 있을 때 두 집계가 항상 같다는 뜻은
아닙니다.

원하는 모델 분포가 확인됐더라도 그것만으로 업무 정답률을 알 수는 없습니다.
전환 여부는 [정답·출력 계약·지연 기준](../routing-evaluation/index.md#adoption)으로
판정합니다.

## Azure 관측값과 결과 해석 { #observations }

두 Responses 경로에서 HTTP 200, `completed`, 비어 있지 않은 응답 텍스트와
실제 모델 이름을 확인하면 통과입니다. 두 프롬프트에 같은 모델이 선택되어도 실패는
아닙니다. 속도나 비용, 품질 비교를 위한 벤치마크로 해석하지 않습니다.

2026-12-14 East US 2 실습에서는 네 개의 Responses 요청이 모두 HTTP 200과
`completed`를 반환했습니다. 아래는 응답의 `usage`와
`x-ratelimit-limit-tokens`, `x-ratelimit-limit-requests`에서 얻은 값입니다.

| 호출 대상 | 입력 | 실제 `model` | 입력 / 출력 토큰 | TPM / RPM |
|---|---|---|---|---|
| `auto` | HTTP 404 설명 | `gpt-6-luna` | 18 / 33 | 28,000 / 28 |
| `auto` | 캐시 평균 지연 계산 | `gpt-5.4-nano` | 59 / 110 | 28,000 / 28 |
| `model-router` | HTTP 404 설명 | `gpt-6-luna` | 18 / 19 | 10,000 / 10 |
| `model-router` | 캐시 평균 지연 계산 | `gpt-5.4-nano` | 59 / 103 | 10,000 / 10 |

`auto`의 수치는 당시 구독에서 라우터에 배정하지 않은 쿼터에 따른 값입니다.
이 실습에서 `auto`의 헤더 한도가 더 높다고 해서 항상 배포형보다 한도가 높다는 뜻은
아닙니다. 출력 토큰 수도 한 번의 관측이며 모델 비용이나 품질 점수로 해석하지 않습니다.

실습 리소스의 모델 카탈로그에서도 응답에 나온 `gpt-6-luna`(`2026-09-22`)와
`gpt-5.4-nano`(`2026-03-17`)를 Global Standard 후보로 확인했습니다.
두 모델을 개별 배포한 것은 아니며, 별도 배포에 필요한 쿼터는 테스트하지 않았습니다.
배포 이름으로 보낸 [Chat Completions 요청](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-apis#use-the-chat-completions-api)도
HTTP 200과 응답 텍스트를 반환했고, 응답의 `model`은 `gpt-6-luna-2026-09-22`였습니다.

Claude 배포가 없는 같은 리소스에서 Messages를 호출한 결과, `auto`와
배포 이름 모두 HTTP 400 `invalid_request_error`를 반환했습니다. 응답은
Anthropic 모델을 포함한 라우터가 필요하다고 안내했습니다. 이 결과는
필수 조건이 빠졌을 때의 동작이며 Messages 성공 검증이 아닙니다.

## 호출 오류와 확인 순서 { #troubleshooting }

| 증상 | 확인 순서 |
|---|---|
| HTTP 401 또는 403 | `https://ai.azure.com` 대상 토큰인지, 호출자가 Foundry User 역할을 갖는지 확인합니다. |
| `auto` 한도 부족 | 응답의 rate-limit 헤더와 구독의 미할당 Global Standard model router 쿼터를 확인합니다. |
| Messages의 HTTP 400 | 같은 리소스에 지원 Claude 모델의 Global Standard 배포가 있는지 확인합니다. |

## 실습 자원 정리

실습에 사용한 `model-router` 배포만 삭제하면 배포에 할당한 쿼터가 반환됩니다.
실습 전용으로 만든 리소스도 더 이상 쓰지 않는다면 삭제하세요. 공유 리소스는 삭제하지
않습니다.

```powershell
az cognitiveservices account deployment delete `
  --name $account --resource-group $group --deployment-name model-router
if ($LASTEXITCODE -ne 0) { throw 'Router deployment cleanup failed.' }
$inventory = az cognitiveservices account deployment list `
  --name $account --resource-group $group -o json
if ($LASTEXITCODE -ne 0) { throw 'Router deployment cleanup verification failed.' }
if (($inventory | ConvertFrom-Json -NoEnumerate).Count -ne 0) {
    throw 'Expected no deployments in the lab resource.'
}
Remove-Variable token,headers
```

## 공식 참고 자료

* [Model router 빠른 시작](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router)
* [API별 엔드포인트와 인증](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-apis)
* [배포형 라우터와 Auto의 쿼터](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-quotas)
