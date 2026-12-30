---
edition: ai
decision: publish-candidate
title: "muse-inference, Glimmer 실행 파일의 한도에 맞춰 문맥 길이 기본값 자동 조정"
date: 2026-12-31
subject: "muse-inference df73495의 Muse Glimmer 1.5 문맥 길이 자동 조정"
summary: "Meta는 Glimmer 서버가 첫 요청을 받기 전에 종료되는 문제를 줄이기 위해 서버 시작 전에 실행 파일의 문맥 한도를 확인하도록 했습니다. 기본값이 이 한도를 넘으면 한도까지 낮추고, 운영자가 직접 지정한 값은 그대로 서버에 전달합니다."
evidence_ceiling: E2
reproducibility: R1
conflicts: ["없음"]
---

PC에서 예전에 내려받은 모델 파일로 Glimmer 1.5를 실행하면 서버가 첫 질문을 받기도 전에 종료될 수 있었습니다. Meta는 12월 30일 로컬 추론 도구인 muse-inference에 이 문제를 줄이기 위한 코드를 병합했습니다. 이제 muse-inference는 서버를 시작하기 전에 문맥 길이 기본값이 파일에 기록된 한도를 넘는지 확인합니다. 기본값이 한도보다 크면 그 한도까지 낮춰 서버에 전달합니다.

사내 문서 검색 앱에서 긴 규정집을 읽고 답하도록 모델에 요청할 때는 질문과 함께 규정집을 얼마나 보낼지 정해야 합니다. 이때 기준이 되는 문맥 길이는 모델이 한 번에 다룰 수 있는 텍스트의 양을 뜻합니다. 텍스트의 양은 모델이 글을 나눠 처리하는 단위인 토큰으로 셉니다. 같은 모델을 쓰더라도 PC마다 설치된 파일이 다르면 서버가 실제로 적용하는 한도도 달라질 수 있습니다.

## 새 기본값이 예전 파일의 문맥 한도를 넘었습니다

개발팀이 공개한 오류 기록을 보면 서버는 한 대화에 최대 1,048,560토큰을 쓰도록 설정돼 있었습니다. 당시 NVIDIA GPU용으로 배포한 Glimmer 1.5 파일 두 개는 876,544토큰까지만 지원했습니다. 두 파일은 `cuda-nvfp4-text`와 `cuda-nvfp4-text-vision`입니다.

muse-inference가 참조하는 모델별 기본값 목록은 새 파일에 맞춰 바뀌었지만, 사용자 PC에는 예전 파일이 남아 있었습니다. 배포처에 새 파일이 아직 올라오지 않았다면 다시 내려받아도 같은 문제가 생깁니다. 추론을 담당하는 프로세스는 시작할 때 설정값이 파일의 한도를 넘는지 검사하기 때문에 질문을 보내기도 전에 서버가 종료될 수 있었습니다.

## 다운로드할 때는 파일 내용을 비교하고 실행할 때는 문맥 한도를 읽습니다

기존에는 `pull`로 모델을 내려받을 때 필요한 파일이 PC에 모두 있으면 그대로 썼습니다. 12월 30일 변경 이후에는 PC에 있는 파일과 Hugging Face Hub에 있는 파일의 SHA-256 해시를 하나씩 비교해 내용이 같은지 확인합니다. 저장소가 바뀌었더라도 내용이 같은 파일은 다시 받지 않습니다.

네트워크가 끊겨 최신 파일을 확인할 수 없을 때는 이미 내려받은 파일이 온전하면 그대로 씁니다. 따라서 파일을 갱신할 필요가 있는지 확인한 뒤에도 실제로 실행할 파일이 지원하는 문맥 길이를 따로 확인해야 합니다.

`.pte` 파일에는 모델을 실행하는 프로그램과 함께 문맥 한도도 기록할 수 있습니다. muse-inference는 가중치를 열어 보지 않고 프로그램에서 `get_max_context_len`의 반환값을 찾아 문맥 길이 기본값과 비교합니다. 파일의 한도가 더 낮으면 기본값을 낮추고 변경 전후의 값을 함께 알립니다.

파일에 한도가 기록돼 있지 않거나 그 값을 읽을 수 없으면 기본값을 유지합니다. `.ptn` 형식에는 이번 변경을 적용하지 않습니다.

## 운영자가 직접 지정한 문맥 길이는 한도를 넘어도 그대로 전달합니다

개발팀은 자동 테스트에서 같은 파일을 쓰고 문맥 길이를 설정하는 방법만 바꿨습니다. 실제 서버 대신 전달받은 설정을 기록하는 모의 함수로 결과를 확인했습니다.

기본값을 쓰면 muse-inference는 서버에 876,544를 전달합니다. 반면 명령행의 `--context` 옵션이나 설정 파일에 1,048,560을 직접 지정하면 그 값을 그대로 전달합니다. 이 경우에는 여전히 서버가 시작되지 않을 수 있습니다.

개발팀은 변경안을 최종 병합하기 전에 RTX 5090에서 텍스트용 파일로 서버를 시작할 때 오류가 발생하는 것을 확인했습니다. 코드를 수정한 뒤에는 두 파일 모두 문맥 길이를 876,544토큰으로 설정해 서버를 구동했다고 밝혔습니다. 다만 실제로 입력한 긴 질문은 약 6,500토큰이어서 문맥 길이가 최대치에 이르렀을 때의 동작까지 시험한 것은 아닙니다. 편집국은 공개 코드를 검토했으며 GPU에서 서버를 구동하지 않았습니다.

여러 PC에 문서 검색 앱을 배포한다면 각 PC의 서버 시작 로그에 표시된 문맥 길이와 앱의 입력 한도를 비교할 필요가 있습니다. 서버가 정상적으로 시작돼도 앱이 서버 한도보다 큰 기본값에 맞춰 문서를 보내면 질문과 답변에 쓸 토큰이 부족해질 수 있습니다. 특히 모든 PC에 같은 설정 파일을 배포하는 팀은 그 파일에 문맥 길이를 직접 지정했는지부터 확인해야 합니다.

## 이해상충과 취재 조건

편집국의 이해상충은 없습니다. Meta 개발팀이 공개한 변경 설명과 코드, 테스트를 검토했습니다. 기준은 12월 30일 병합한 소스이며 패키지 배포 여부는 확인하지 않았습니다.

## 근거 원장

| 주장 | 근거 | 범위 |
|---|---|---|
| C1 · muse-inference는 로컬 .pte 파일에서 읽은 문맥 한도가 기본값보다 낮으면 서버를 시작할 때 기본값을 그 한도까지 낮춥니다. | E2 · S1, S2, S3, S4 | 명시한 값과 `.ptn`은 제외합니다. |
| C2 · 두 CUDA 파일의 한도가 기본값보다 낮았고 텍스트용 파일에서 시작 오류가 발생했습니다. | E2 · S1, S5 | 개발팀의 오류 기록과 모의 테스트입니다. |
| C3 · 파일별 해시를 비교하고 오프라인에서는 완전한 기존 파일을 유지합니다. | E2 · S6, S7, S5 | 일반적인 Glimmer 다운로드에 해당합니다. |
| C4 · 명령행과 설정 파일에서 지정한 값은 유지합니다. | E2 · S1, S2, S5 | R1 · 서버에 전달할 설정까지 검토했습니다. |

## 출처

Meta의 muse-inference 커밋 `df73495d2514cdf4018cc5a8b1ee55b100ed4395`과 관련 변경안입니다.

- S1 · [변경안 #162와 CUDA 오류 기록](https://github.com/meta-models/muse-inference/pull/162)
- S2 · [cli.py의 서버 시작 설정](https://raw.githubusercontent.com/meta-models/muse-inference/df73495d2514cdf4018cc5a8b1ee55b100ed4395/python/src/muse_inference/cli.py)
- S3 · [_pte.py의 상수 판독](https://raw.githubusercontent.com/meta-models/muse-inference/df73495d2514cdf4018cc5a8b1ee55b100ed4395/python/src/muse_inference/_pte.py)
- S4 · [glimmer.py의 한도 검사](https://raw.githubusercontent.com/meta-models/muse-inference/df73495d2514cdf4018cc5a8b1ee55b100ed4395/python/src/muse_inference/glimmer.py)
- S5 · [test_download.py의 오프라인·재접속 테스트](https://raw.githubusercontent.com/meta-models/muse-inference/df73495d2514cdf4018cc5a8b1ee55b100ed4395/tests/test_download.py)
- S6 · [변경안 #163의 파일 갱신 방식](https://github.com/meta-models/muse-inference/pull/163)
- S7 · [download.py의 파일 비교](https://raw.githubusercontent.com/meta-models/muse-inference/df73495d2514cdf4018cc5a8b1ee55b100ed4395/python/src/muse_inference/download.py)
