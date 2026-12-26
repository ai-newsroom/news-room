---
edition: ai
decision: publish-candidate
title: "DSpine2, 맥에서 Qwen4 지원… 다음 토큰 일곱 개를 한 번에 검토"
date: 2026-12-27
subject: "Apple Silicon용 DSpine2의 Qwen4-35B-A3B 지원 · Tencent/DSpine bf22f17"
summary: "보조 모델 DSpine2는 Qwen4가 이미 읽은 문맥을 바탕으로 다음 토큰 일곱 개를 제안합니다. 앞에서부터 여러 토큰이 연달아 Qwen4의 선택과 일치하면 Qwen4를 한 번만 실행해도 그만큼의 토큰을 확정할 수 있습니다."
evidence_ceiling: E2
reproducibility: R1
conflicts: ["없음"]
---

텐센트의 DSpine 프로젝트가 한국 시각 12월 27일 애플 실리콘 맥에서 Qwen4-35B-A3B와 보조 모델 DSpine2를 함께 쓸 수 있는 코드를 공개했습니다. 맥에서 Qwen4로 코드를 자동 완성할 때 여러 글자로 된 함수 이름을 한 번에 확정할 수 있게 됐습니다.

보통 Qwen4는 글을 작은 단위인 토큰으로 나눠 처리합니다. 토큰 하나를 고를 때마다 그 토큰을 입력에 추가한 뒤 다음 토큰을 계산합니다.

DSpine2가 다음에 올 토큰 일곱 개를 미리 제안하면 Qwen4는 일곱 자리를 한꺼번에 검토합니다. 각 자리에서는 그 앞까지 제안된 토큰을 문맥에 포함해 다음 토큰의 점수를 계산합니다. 처음부터 연달아 맞는 토큰이 많을수록 같은 길이의 답을 생성하는 데 필요한 Qwen4 실행 횟수가 줄어듭니다. 이런 방식을 추측 디코딩이라고 합니다.

## DSpine2는 파일 앞부분의 코드를 어떻게 참고할까

파일 첫머리에 선언한 함수를 한참 뒤에 다시 호출할 때는 최근 몇 줄만 보고 함수 이름을 정확히 맞히기 어렵습니다. 이때 DSpine2는 Qwen4가 입력을 읽으면서 남긴 두 가지 정보를 활용합니다.

하나는 Qwen4가 앞서 읽은 토큰을 나중에 다시 참조하려고 저장해 둔 기록입니다. Qwen4가 이 가운데 현재 위치와 관련 있는 기록을 고르면 DSpine2도 그 기록을 읽습니다. 다른 하나는 앞선 문맥을 요약한 값입니다. Qwen4는 토큰을 읽을 때마다 이 값을 갱신합니다. DSpine2는 이 두 정보를 함께 쓰므로 앞서 읽은 토큰을 참조하기 위한 저장 공간인 캐시를 따로 유지할 필요가 없습니다.

함수 이름이 어떻게 시작하느냐에 따라 뒤에 올 글자도 달라집니다. DSpine2는 일곱 자리를 한꺼번에 예측하면서도 앞자리의 후보가 뒷자리 예측에 영향을 주도록 합니다. 앞자리의 각 후보를 나타내는 수치에 해당 후보의 확률을 곱한 뒤 그 결과를 모두 더해 뒷자리로 전달합니다. 마지막에는 앞자리부터 차례로 후보의 점수를 다시 매깁니다.

## 세 번째 토큰이 틀리면 왜 네 번째부터 모두 버릴까

매번 점수가 가장 높은 토큰을 고르는 설정에서 DSpine2가 제안한 처음 두 토큰은 Qwen4의 선택과 일치하고 세 번째 토큰은 다르다고 가정하겠습니다. 처음 두 토큰은 그대로 쓰고 세 번째는 Qwen4가 고른 토큰으로 바꿉니다. 네 번째부터는 잘못 제안한 세 번째 토큰을 문맥에 넣어 계산했기 때문에 나머지 후보를 모두 버립니다.

일곱 개가 모두 맞으면 한 번에 여덟 개를 확정할 수 있습니다. Qwen4가 마지막 후보 다음에 올 토큰까지 계산해 두기 때문입니다. 반대로 첫 번째부터 틀리면 토큰 한 개만 확정하는 데도 보조 모델을 실행하는 시간이 추가로 듭니다.

## 맥에서 보조 모델을 쓰면 출력과 속도가 어떻게 달라질까

애플 실리콘에서 모델을 실행하는 MLX용 도구에는 두 방식을 비교하는 `--baseline` 옵션이 있습니다. 같은 입력을 주고 매번 점수가 가장 높은 토큰을 고르도록 온도를 0으로 설정합니다. 그러면 도구가 Qwen4만 쓸 때와 DSpine2를 함께 쓸 때 출력한 토큰이 서로 일치하는지 보여 줍니다. 두 방식으로 답을 생성할 때 초당 몇 개의 토큰을 출력했는지도 나란히 표시합니다.

한국어 주석이 섞인 코드를 자동 완성한다면 기존 함수를 반복해서 호출하는 구간과 새 로직을 작성하는 구간을 나눠 비교할 수 있습니다. 한 번에 더 많은 토큰을 확정하더라도 보조 모델이 후보를 만드는 데 시간이 오래 걸리면 생성 속도가 오히려 떨어질 수 있습니다. 긴 파일을 처음 읽는 데 걸리는 시간은 생성 속도와 따로 확인해야 합니다.

공개된 테스트에서는 모의 모델을 써서 제안이 모두 맞을 때와 모두 틀릴 때, 일부만 맞을 때의 출력을 비교합니다. 이 테스트만으로는 한국어 주석이 섞인 코드를 실제로 얼마나 빨리 자동 완성할 수 있는지 알 수 없습니다.

## 이해상충과 취재 조건

공개할 이해상충은 없습니다. 공개 문서와 코드, 모의 모델을 쓰는 테스트를 읽었습니다. 실제 맥에서 가중치를 불러와 실행하지 않았습니다. 재현성은 R1입니다.

## 근거 원장

- C1 · E2 · 맥에서 DSpine2가 Qwen4의 문맥 정보를 재사용해 다음 토큰 일곱 개를 제안하고, Qwen4가 한 번에 검토할 수 있습니다. (출처 1, 2, 3, 4, 5, 6)
- C2 · E2 · 보조 모델은 Qwen4가 골라 둔 과거 기록과 문맥을 요약한 상태를 읽고 앞자리 후보를 반영해 뒷자리의 점수를 조정합니다. (출처 2, 3, 4, 5)
- C3 · E2 · 매번 가장 높은 점수의 토큰을 고를 때는 처음 어긋난 자리에서 Qwen4의 선택을 쓰고 이후 후보를 버립니다. (출처 5, 6, 7)
- C4 · E2 · 공개 테스트는 모의 모델로 출력을 대조하며, 비교 옵션은 실제 입력에서 두 방식의 토큰 일치 여부와 생성 속도를 표시합니다. (출처 2, 6, 7, 8)

## 출처

1. [DSpine의 Qwen4용 MLX 지원 변경 내역](https://github.com/Tencent/DSpine/commit/bf22f17d1d86766fe5c5d696a2ce0aa94d68d7d5)
2. [Apple Silicon용 DSpine 사용 설명서](https://raw.githubusercontent.com/Tencent/DSpine/bf22f17d1d86766fe5c5d696a2ce0aa94d68d7d5/dspine_mlx/README.md)
3. [텐센트 Qwen4-35B-A3B-DSpine2-b8 모델 카드](https://huggingface.co/tencent/Qwen4-35B-A3B-DSpine2-b8/raw/8b1d19b17fe6ca9231eee11a6302c3782d5c97b7/README.md)
4. [보조 모델의 후보 계산](https://raw.githubusercontent.com/Tencent/DSpine/bf22f17d1d86766fe5c5d696a2ce0aa94d68d7d5/dspine_mlx/dspine_mlx/qwen4/drafter.py)
5. [Qwen4의 문맥 참조와 상태 갱신](https://raw.githubusercontent.com/Tencent/DSpine/bf22f17d1d86766fe5c5d696a2ce0aa94d68d7d5/dspine_mlx/dspine_mlx/qwen4/target.py)
6. [후보 검증과 출력 결정](https://raw.githubusercontent.com/Tencent/DSpine/bf22f17d1d86766fe5c5d696a2ce0aa94d68d7d5/dspine_mlx/dspine_mlx/qwen4/generate.py)
7. [출력 비교 테스트](https://raw.githubusercontent.com/Tencent/DSpine/bf22f17d1d86766fe5c5d696a2ce0aa94d68d7d5/tests/mlx/test_qwen4_generate.py)
8. [명령줄 도구의 비교 옵션](https://raw.githubusercontent.com/Tencent/DSpine/bf22f17d1d86766fe5c5d696a2ce0aa94d68d7d5/dspine_mlx/dspine_mlx/qwen4/cli.py)
