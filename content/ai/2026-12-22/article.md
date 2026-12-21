---
edition: ai
decision: publish-candidate
title: "Claude 5.6 출시, JSON 형식을 지키지 못하면 종료 사유로 알린다"
date: 2026-12-22
subject: "Claude Opus 5.6·Sonnet 5.6의 구조화 출력과 Python SDK v2.24.0"
summary: "Claude Opus 5.6과 Sonnet 5.6은 응답이 끝내 지정한 형식에 맞지 않으면 별도의 종료 사유를 보낼 수 있습니다. 앱은 JSON을 읽거나 도구를 실행하기 전에 종료 사유를 확인해 미완성 응답을 걸러낼 수 있습니다."
evidence_ceiling: E2
reproducibility: R1
conflicts: ["없음"]
---

앤트로픽이 12월 21일 공개한 Claude Opus 5.6과 Sonnet 5.6은 지정한 JSON 형식을 지키지 못하면 그 사실을 종료 사유로 알릴 수 있습니다. 고객 문의에서 주문 번호와 반품 사유를 뽑아 반품을 접수하는 앱을 예로 들어 보겠습니다. 앱이 JSON을 읽기 전에 종료 사유를 확인하면 API 요청이 성공했다는 이유만으로 빈 응답을 접수 단계에 넘기는 일을 막을 수 있습니다.

## 요청이 성공해도 JSON이 비어 있을 수 있습니다

앱은 모델에 고객 문의를 보내면서 주문 번호는 문자열로 쓰고 반품 사유는 정해진 목록에서 고르도록 지정할 수 있습니다. 이렇게 응답에 들어갈 항목과 각 값의 형식을 정한 규칙이 JSON 스키마입니다. API에 스키마를 함께 보내 그 형식에 맞춰 답을 받는 기능을 구조화 출력이라고 합니다.

앤트로픽에 따르면 Claude 5.5까지는 모델이 답을 생성하는 동안 문법 규칙으로 출력 형식을 제한했습니다. 새 모델 두 종에서는 응답이 끝내 스키마에 맞지 않으면 API가 종료 사유를 나타내는 `stop_reason`에 `schema_enforcement_failed`를 담아 보낼 수 있습니다.

이때 Claude Messages API를 직접 호출한 앱은 HTTP 상태 코드 200을 받습니다. JSON은 중간에 끊기거나 아예 없을 수 있습니다. Amazon Bedrock에서는 일반 요청에 HTTP 400 오류를 반환하고, 스트리밍 중에는 오류를 보내면서 전송을 끝냅니다.

Python SDK 2.24.0의 종료 사유 목록에는 2.23.0에 없던 이 값이 추가됐습니다. 응답을 조금씩 받아 처리하는 앱은 마지막에 오는 `message_delta` 이벤트에서 종료 사유를 확인할 수 있습니다.

Python SDK의 `client.messages.parse()`로 중간에 끊긴 JSON을 바로 읽으면 예외 메시지에 종료 사유가 나오지 않습니다. 앤트로픽의 예시처럼 `client.messages.create()`로 먼저 응답을 받으면 종료 사유가 `end_turn`인지 확인한 뒤 JSON을 읽을 수 있습니다. 이 값은 모델이 답변을 정상적으로 마쳤다는 뜻입니다.

## 도구 호출을 받아도 종료 사유를 확인한 뒤 실행해야 합니다

반품 앱이 주문을 조회한 뒤 수거를 예약한다고 가정해 보겠습니다. 개발자는 모델이 두 작업을 요청할 때 각 도구에 어떤 형식으로 입력값을 넘겨야 하는지 스키마로 정할 수 있습니다. `strict` 옵션으로 모델이 이 규칙을 지키도록 설정할 수 있습니다.

두 번째 작업인 수거 예약의 입력값이 스키마에 맞지 않으면 API는 수거 예약 호출과 그 뒤에 이어지는 호출을 모두 응답에서 뺍니다. 앞서 요청한 주문 조회는 응답에 남을 수 있습니다. 앱이 받은 호출 수만으로는 모델이 처음부터 주문 조회만 요청했는지, 수거 예약까지 요청했는지 구별하기 어렵습니다.

따라서 앱은 종료 사유가 `tool_use`일 때만 도구를 실행해야 합니다. `schema_enforcement_failed`를 받으면 앞서 받은 호출도 실행하지 않고 해당 응답을 대화 기록에서 제외합니다. 이 경우 SDK는 자동으로 재시도하지 않습니다. 앱이 같은 요청을 다시 보내면 서버에서 이미 실행한 도구가 또 실행될 수 있습니다.

## 주문 번호가 없는 문의도 시험해야 합니다

같은 요청이 거듭 실패한다면 문의 원문과 스키마를 함께 살펴볼 필요가 있습니다. 고객이 “어제 받은 신발을 반품하고 싶어요”라고만 썼는데도 앱이 주문 번호를 반드시 문자열로 채우도록 요구하면 모델이 번호를 지어낼 수 있습니다.

주문 번호를 필수 항목으로 두면서도 값이 없음을 뜻하는 `null`을 허용할 수 있습니다. 그러면 앱은 `null`을 받았을 때 고객에게 주문 번호를 다시 물을 수 있습니다.

한글 문의로 반품 접수 기능을 시험할 때는 주문 번호가 빠진 사례와 번호가 명시된 사례를 짝지어 볼 수 있습니다. 응답이 지정한 형식을 지켰는지, 모델이 원문의 주문 번호를 정확히 옮겼는지 따로 집계해야 두 종류의 오류를 구별할 수 있습니다.

## 이해상충과 취재 조건

공개할 이해상충은 없습니다. 앤트로픽의 공개 문서와 Python SDK 코드를 대조했습니다. 실제 API를 호출하지 않아 한국어 문의에서의 실패 빈도와 재시도 성공률은 측정하지 않았습니다. 재현성은 R1입니다.

## 근거 원장

- C1 · E2 · Claude Opus 5.6과 Sonnet 5.6은 출력이 지정한 형식에 끝내 맞지 않으면 별도의 종료 사유를 보낼 수 있습니다. (출처 1, 2, 3, 6)
- C2 · E2 · 직접 호출에서는 HTTP 200이어도 JSON이 없거나 중간에 끊길 수 있습니다. (출처 3, 2)
- C3 · E2 · 형식이 맞지 않은 도구 호출보다 앞선 호출은 응답에 남을 수 있습니다. (출처 2, 3)
- C4 · E2 · Python SDK v2.24.0은 StopReason에 schema_enforcement_failed를 추가했습니다. (출처 4, 5, 6, 3)
- C5 · E2 · 원문에 값이 없을 때는 필수 항목에 null을 허용하는 방법이 있습니다. (출처 2, 3)

## 출처

1. [Claude 플랫폼 2026-12-21 변경 기록](https://platform.claude.com/docs/en/release-notes/overview)
2. [Claude 5.5 이후 모델의 구조화 출력](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/later-models)
3. [스키마에 맞는 출력을 얻지 못했을 때의 처리 방법](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches)
4. [Python SDK v2.24.0 변경 기록 · 2cadad6](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.24.0)
5. [Python SDK v2.23.0의 StopReason](https://raw.githubusercontent.com/anthropics/anthropic-sdk-python/v2.23.0/src/anthropic/types/stop_reason.py)
6. [Python SDK v2.24.0의 StopReason](https://raw.githubusercontent.com/anthropics/anthropic-sdk-python/v2.24.0/src/anthropic/types/stop_reason.py)
