---
edition: ai
decision: publish-candidate
title: "Gemini Helium 출시, 기본 설정에선 PDF를 페이지 이미지로만 읽습니다"
date: 2026-12-19
subject: "Gemini Helium (gemini-helium)의 PDF 기본 입력과 Interactions API의 문서 처리 옵션"
summary: "Gemini Helium은 별도로 요청할 때만 PDF에 저장된 텍스트를 추출합니다. 표의 배치와 원문 문자열이 모두 필요하면 페이지 이미지와 추출한 텍스트를 함께 보낼 수 있습니다."
evidence_ceiling: E2
reproducibility: R1
conflicts: ["없음"]
---

구글이 12월 18일 공개한 Gemini Helium은 별도 설정이 없으면 PDF의 각 페이지를 이미지로 변환해 그 안의 글자와 표를 읽습니다. 기존 Gemini 4는 이때 파일에서 추출한 텍스트도 함께 받았습니다.

거래명세서에서 품목 코드와 납품 수량을 뽑을 때는 페이지 이미지와 추출한 텍스트의 쓰임이 다릅니다. 어떤 수량이 어느 품목과 같은 행에 있는지 찾으려면 표의 배치를 봐야 합니다. 품목 코드를 한 글자씩 대조할 때는 PDF에 저장된 문자열도 도움이 됩니다.

Gemini 4 Hydrogen에서 후속 모델인 Helium으로 옮길 때 기존 요청에서 모델 이름만 바꾸면 추출한 텍스트가 입력에서 빠질 수 있습니다. 따라서 페이지 이미지만으로 충분한지, 파일에 저장된 문자열도 필요한지 먼저 살펴야 합니다.

## 페이지 이미지와 PDF에 저장된 텍스트는 어떻게 다를까

PDF 뷰어에서 거래명세서를 열면 단가와 수량이 서로 다른 열에 보입니다. 페이지를 이미지로 변환하면 각 열의 위치와 구분선, 비고란에 찍힌 도장까지 그대로 담깁니다. Helium의 기본 해상도는 288 DPI로, 1인치당 288개의 점으로 페이지를 그립니다.

뷰어에서 품목 코드를 마우스로 선택해 복사할 수 있다면 PDF에 해당 코드가 문자 데이터로도 저장돼 있을 수 있습니다. 이때는 숫자 0과 알파벳 O의 모양이 비슷해도 파일에서 문자열을 추출해 어느 글자인지 대조할 수 있습니다. 스캔 이미지만 있고 문자 데이터가 없는 PDF에서는 따로 추출할 문자열이 없습니다.

## 페이지 이미지와 텍스트를 함께 보내는 방법

구글의 Interactions API에서는 문서마다 모델에 보낼 내용을 선택할 수 있습니다. Python SDK 3.12.0에서는 문서의 `processing` 유형을 `static`으로 설정합니다. 그런 다음 그 안의 `page_options`에서 `content_layers` 값을 지정합니다. 구글이 공개한 요청 예시와 SDK 코드에서 확인한 방식입니다.

| 모델에 보낼 내용 | `content_layers` 값 |
| --- | --- |
| 표의 배치와 글자가 보이는 페이지 이미지 | `["page_image"]` |
| 페이지 이미지와 파일에서 추출한 문자열 | `["page_image", "page_text"]` |
| 파일에서 추출한 문자열만 | `["page_text"]` |

`page_text`만 지정하면 모델은 기본 설정에서 받던 페이지 이미지 없이 텍스트만 받습니다. 품목 코드와 같은 행에 있는 수량을 찾을 때 표의 배치와 원문 문자열을 모두 참고하려면 두 값을 함께 지정해야 합니다.

긴 보고서에서 거래명세서가 실린 쪽을 안다면 해당 범위만 보낼 수도 있습니다. 첫 쪽을 1로 세므로 `start_page`에 3을, `end_page`에 7을 넣으면 양 끝을 포함해 3쪽부터 7쪽까지 처리합니다. 구글은 선택한 범위에서 모델에 보낸 내용에만 요금을 부과합니다.

## 품목 코드를 정확히 읽어도 다른 행의 수량을 붙일 수 있습니다

한국어 거래명세서로 새 설정을 시험할 때는 두 가지를 따로 집계하는 편이 좋습니다. 품목 코드가 원본과 한 글자도 다르지 않은지, 각 코드에 해당하는 납품 수량을 제대로 찾았는지 살핍니다.

먼저 원본을 보고 품목 코드와 수량을 짝지어 정답을 마련합니다. 문서는 문자 데이터가 있는 것과 스캔 이미지만 있는 것으로 나눕니다. 각 문서에 같은 질문을 던져 페이지 이미지만 보냈을 때와 추출한 텍스트도 함께 보냈을 때의 결과를 비교합니다.

기존 Gemini 4의 기본 설정에서는 페이지 이미지와 함께 보낸 텍스트에 추가 요금이 없었습니다. Helium에서는 텍스트 추출을 명시적으로 요청하면 추출한 텍스트에도 모델이 읽는 단위인 토큰 수에 따라 요금이 붙습니다. 어떤 문서에서 추가 비용을 들일 만큼 오류가 줄어드는지 판단하려면 실제 처리 결과와 청구 내역을 함께 살펴야 합니다.

## 이해상충과 취재 조건

편집국의 이해상충은 없습니다. 구글이 공개한 문서와 Python SDK 3.12.0 코드를 검토했습니다. 계정이나 크레딧을 제공받지 않았으며 API를 직접 호출하지 않았습니다. 재현성은 R1입니다. 한국어 문서의 인식 정확도와 실제 청구액은 측정하지 않았습니다.

## 근거 원장

- C1 (E2, S2·S3·S4·S5) Gemini Helium은 기본으로 PDF 각 쪽을 이미지로만 읽습니다. 개발자는 필요에 따라 문서에 저장된 텍스트를 이미지와 함께 보내거나 텍스트만 보낼 수 있습니다. 서버 내부 구현과 한국어 인식 정확도는 확인하지 않았습니다.
- C2 (E1, S1·S6·S7·S8) 구글은 12월 18일 Gemini 4 Hydrogen의 후속 모델 Gemini Helium을 공개했습니다. 한국은 Gemini API 지원 지역에 포함됩니다. 계정별 이용 한도는 확인하지 않았습니다.
- C3 (E2, S2·S3) 처리 옵션을 생략하면 기존 Gemini 4는 페이지 이미지와 내장 텍스트를 함께 받았지만 Helium은 288 DPI로 그린 페이지만 받습니다. PDF에 내장 텍스트가 있는 경우의 차이입니다.
- C4 (E2, S3·S4·S5) Interactions API에서 쪽 범위와 입력 형식을 지정할 수 있습니다. 추출한 텍스트를 명시적으로 요청하면 해당 토큰에 요금이 붙습니다. 실제 청구액과 처리 시간은 측정하지 않았습니다.

## 출처

- S1 [Gemini API 변경 기록](https://ai.google.dev/gemini-api/docs/changelog) (P1)
- S2 [Gemini Helium 이전 안내](https://ai.google.dev/gemini-api/docs/whats-new-gemini-helium) (P1)
- S3 [문서 처리와 과금 기준](https://ai.google.dev/gemini-api/docs/document-processing) (P1)
- S4 [Python SDK의 쪽별 입력 설정](https://raw.githubusercontent.com/googleapis/python-genai/fbf8b6b61fd370863164474307e48c71bcbc0962/google/genai/_gaos/types/interactions/pageprocessingoptions.py) (P2, v3.12.0)
- S5 [Python SDK의 정적 문서 처리 설정](https://raw.githubusercontent.com/googleapis/python-genai/fbf8b6b61fd370863164474307e48c71bcbc0962/google/genai/_gaos/types/interactions/documentstaticmediaprocessing.py) (P2, v3.12.0)
- S6 [Python SDK의 모델 목록](https://raw.githubusercontent.com/googleapis/python-genai/fbf8b6b61fd370863164474307e48c71bcbc0962/google/genai/_gaos/types/interactions/model.py) (P2, v3.12.0)
- S7 [Gemini API 지원 지역](https://ai.google.dev/gemini-api/docs/available-regions) (P1)
- S8 [Google DeepMind의 Helium 발표](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) (P1)
