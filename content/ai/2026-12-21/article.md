---
edition: ai
decision: publish-candidate
title: "Claude MCP 커넥터, 외부 도구가 만든 차트를 모델에 직접 전달하는 기능 베타 공개"
date: 2026-12-21
subject: "Claude Messages API의 MCP 이미지 베타(mcp-client-2026-11-21)와 Python SDK 2.23.0"
summary: "앱이 외부 도구에서 차트를 받아 모델에 다시 보낼 필요가 없어졌습니다. 차트가 빠져도 API는 응답을 이어 가므로 차트가 필요한 앱은 도구 호출 결과에 이미지가 있는지 확인해야 합니다."
evidence_ceiling: E2
reproducibility: R1
conflicts: ["없음"]
---

Claude의 MCP 커넥터가 외부 도구에서 받은 이미지를 모델에 직접 전달할 수 있게 됐습니다. Anthropic은 12월 18일 이 기능을 베타로 공개했습니다. 기존 커넥터는 도구가 보낸 이미지를 모델에 전달하지 않았습니다. 이제는 앱이 차트를 따로 받아 모델에 다시 보내지 않아도 되고, API 응답으로 같은 차트를 받을 수도 있습니다.

예를 들어 주문 현황을 조회하는 도구가 ‘시간대별 주문량’이라는 제목과 함께 막대그래프를 보낸다고 가정해 보겠습니다. 제목만으로는 어느 시간대에 주문이 몰렸는지 알 수 없습니다. 그래프까지 받은 모델은 가로축에 표시된 시간과 막대 높이를 함께 보고 답할 수 있습니다.

이 기능은 Claude의 메시지 API로 원격 도구를 직접 호출하는 앱에서 쓸 수 있습니다. MCP(Model Context Protocol)는 AI 애플리케이션과 외부 도구가 요청과 결과를 주고받는 규약입니다.

## Claude에 분기별 매출 차트를 요청하려면

공식 문서에는 `claude-opus-5-5`에 분기별 매출 차트를 요청하는 예가 나옵니다. 개발자는 외부에서 HTTP로 접속할 수 있는 서버를 `mcp_servers`에 등록하고 `tools`에서 사용할 도구 모음을 지정합니다. 커넥터는 로컬에서 표준 입출력으로만 통신하는 서버에 직접 연결할 수 없습니다.

요청의 `anthropic-beta` 헤더에는 MCP용 값으로 `mcp-client-2026-11-21`만 지정합니다. 이전 MCP 헤더를 그대로 두고 새 값을 추가하면 API가 HTTP 400 오류를 반환합니다.

도구가 차트를 보내면 API는 도구 호출 결과를 나타내는 `mcp_tool_result` 블록에 설명과 이미지를 함께 담습니다. 문서 예시에서 이 블록의 `content`에는 매출 차트라는 설명이 먼저 나옵니다. 두 번째 항목은 PNG 파일을 Base64로 인코딩한 문자열입니다. 앱이 첫 번째 항목만 읽으면 모델이 받은 차트를 사용자에게 보여 줄 수 없습니다.

## 앱은 API 응답에서 차트를 어떻게 찾을까

API 응답은 서버가 제공하는 도구 목록으로 시작할 수도 있습니다. 앱은 먼저 `type`이 `mcp_tool_result`인 블록을 찾은 뒤 그 안의 `content`를 읽어야 합니다.

Python SDK 2.22.0에서 이 값은 문자열이거나 텍스트 블록 목록이었습니다. 2.23.0에서도 문자열을 받을 수 있지만, 목록에는 텍스트와 이미지가 함께 들어갈 수 있습니다. 앱이 설명과 차트를 각각 알맞은 형식으로 보여 주려면 목록의 각 항목에서 `type`이 `text`인지 `image`인지 확인해야 합니다.

차트에 관해 추가로 질문할 때는 앞서 받은 답변을 그대로 보내고 같은 MCP 헤더를 유지합니다. 이미지가 포함된 도구 호출 결과를 다른 MCP 헤더로 다시 보내면 HTTP 400 오류가 납니다. 다시 보낸 이미지도 새 요청의 이미지 한도에 포함됩니다.

## 차트가 빠져도 API는 응답을 이어 갑니다

도구가 오류를 보고하면 API는 이미지를 생략합니다. Claude 4.7 이하 또는 Claude Mythos Preview를 쓸 때도 마찬가지입니다. Azure에서 호스팅하는 Microsoft Foundry 배포에서도 이미지를 생략합니다.

이미지가 너무 크거나 개수가 많을 때, 또는 조직에서 데이터 보존 기간을 0으로 설정했을 때도 이미지가 빠질 수 있습니다.

API는 생략한 이미지 대신 모델과 앱에 안내 문구를 보냅니다. 이 문구는 바뀔 수 있으므로 주문량 그래프를 토대로 보고서를 만드는 앱이라면 특정 문구를 검색하기보다 해당 도구 호출 결과에 이미지가 있는지 직접 확인하는 편이 낫습니다. 이미지가 없으면 앱이 원본 수치를 다시 요청하도록 설계할 수 있습니다.

## 이미지 속 정보를 가리려면 도구에서 먼저 처리해야 합니다

커넥터를 쓰면 앱이 응답을 검사하기 전에 모델이 이미지를 받습니다. 따라서 대시보드에 표시된 고객 이름을 가려야 한다면 도구가 화면을 캡처해 반환하기 전에 이름을 숨겨야 합니다. 모델이 이미지 속 문구를 지시로 받아들일 수도 있어 Anthropic은 신뢰할 수 있는 서버만 연결하라고 안내합니다.

## 이해상충과 취재 조건

이해상충은 없습니다. Anthropic의 공개 문서와 Python SDK 코드를 대조했습니다. 실제 서버에 연결해 한국어 차트의 판독 정확도나 이미지 생략 빈도를 측정하지 않았습니다. 재현성은 R1입니다.

## 근거 원장

- C1 · E2 · S1, S2, S3, S5, S6 — Claude의 MCP 커넥터는 외부 도구가 만든 차트를 모델에 직접 전달하고 같은 이미지를 API 응답에 담을 수 있습니다.
- C2 · E1 · S1 — Anthropic은 12월 18일 MCP 도구의 이미지 반환 기능을 베타로 공개했습니다.
- C3 · E2 · S3, S4, S5, S6 — Python SDK는 도구 결과를 문자열이나 목록으로 받으며, 2.23.0부터 목록에 텍스트와 이미지가 함께 올 수 있습니다.
- C4 · E2 · S2, S6 — 이미지를 생략하면 API는 그 자리에 텍스트를 넣고 응답을 이어 갑니다.
- C5 · E1 · S2, S3 — 이미지가 든 결과를 다음 요청에 다시 보낼 때도 같은 MCP 베타 헤더가 필요합니다.
- C6 · E1 · S2 — 이미지 속 정보를 먼저 가려야 한다면 도구가 이미지를 반환하기 전에 처리해야 합니다.

## 출처

- S1 · P1 · [Claude Platform 변경 기록 · 2026-12-18](https://platform.claude.com/docs/en/release-notes/overview)
- S2 · P1 · [MCP 커넥터 가이드 · mcp-client-2026-11-21](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector)
- S3 · P1 · [Python SDK v2.23.0 릴리스 노트](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.23.0)
- S4 · P2 · [Python SDK v2.22.0 · 결과 블록](https://raw.githubusercontent.com/anthropics/anthropic-sdk-python/v2.22.0/src/anthropic/types/beta/beta_mcp_tool_result_block.py)
- S5 · P2 · [Python SDK v2.23.0 · 결과 블록](https://raw.githubusercontent.com/anthropics/anthropic-sdk-python/v2.23.0/src/anthropic/types/beta/beta_mcp_tool_result_block.py)
- S6 · P2 · [Python SDK v2.23.0 · 목록 항목의 타입](https://raw.githubusercontent.com/anthropics/anthropic-sdk-python/v2.23.0/src/anthropic/types/beta/beta_mcp_tool_result_content.py)
