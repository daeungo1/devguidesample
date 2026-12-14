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
  - title: "Quickstart: Get started with model router"
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router
  - title: Call model router with Responses, Chat Completions, or Messages
    url: https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-apis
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

* PowerShell 7, Azure CLI 및 `az login`으로 선택한 실습 구독이 필요합니다.
* model router를 지원하는 리전에 실습 전용 Foundry 리소스를 준비합니다. 아래 예시는
  `rg-example-model-router`와 East US 2를 사용합니다. 배포를 만들 권한과 해당
  리소스 범위의 **Foundry User** 권한을 준비합니다.
* `auto`를 사용할 수 있어야 하고, 배포형 테스트에 Global Standard 쿼터 10단위
  (10,000 TPM·10 RPM)가 필요합니다. 짧은 합성 프롬프트만 보내고 각 응답의
  출력은 512토큰으로 제한합니다. 호출에는 라우팅과 모델 사용 요금이 발생합니다.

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
function Invoke-RouterCheck([string]$Model, [string]$Prompt) {
    $body = @{
        model = $Model; input = $Prompt; store = $false; max_output_tokens = 512
    } | ConvertTo-Json -Compress
    $raw = Invoke-WebRequest -Method Post -Uri "$endpoint/openai/v1/responses" `
      -Headers $headers -ContentType 'application/json' -Body $body -TimeoutSec 60
    $result = $raw.Content | ConvertFrom-Json
    $text = $result.output.content | Where-Object { $_.type -eq 'output_text' -and $_.text }
    if ($raw.StatusCode -ne 200 -or $result.status -ne 'completed' `
        -or -not $result.model -or -not $text) {
        throw "Unexpected Responses result: HTTP $($raw.StatusCode), status $($result.status)."
    }
    [pscustomobject]@{
        Requested = $Model
        Selected = $result.model
        Http = $raw.StatusCode
        Status = $result.status
        InputTokens = $result.usage.input_tokens
        OutputTokens = $result.usage.output_tokens
        TPM = $raw.Headers['x-ratelimit-limit-tokens'] -join ','
        RPM = $raw.Headers['x-ratelimit-limit-requests'] -join ','
    }
}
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

az cognitiveservices account deployment show `
  --name $account --resource-group $group --deployment-name model-router `
  --query properties.provisioningState -o tsv
if ($LASTEXITCODE -ne 0) { throw 'Router deployment lookup failed.' }
```

`Succeeded`를 확인한 후 요청합니다.

```powershell
$prompts | ForEach-Object { Invoke-RouterCheck 'model-router' $_ }
```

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
