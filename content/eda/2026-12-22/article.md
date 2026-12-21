---
edition: eda
decision: publish-candidate
title: "PIMeval-Area, 메모리 안에 같은 회로가 몇 개 들어가는지 따져 면적을 추정한다"
date: 2026-12-22
subject: "PIMeval-Area arXiv:2612.29893v1과 Fulcrum INT 설정 f8ddeb8e853b0474f8cb5924feea86326e2cd20c"
summary: "PIMeval-Area는 메모리에 연산 기능을 넣을 때 면적이 얼마나 늘어날지 추정합니다. Fulcrum 정수 연산 예제에서는 열마다 붙는 데이터 이동 회로를 모두 합치면 여러 열이 공유하는 연산기보다 트랜지스터가 더 많이 필요했습니다. 실제 면적은 회로를 어떻게 배치하고 배선하느냐에 따라 달라집니다."
evidence_ceiling: E2
reproducibility: R2
conflicts: ["편집국의 관련 이해상충 없음", "논문 저자가 직접 개발한 모델과 설정을 공개함"]
---

메모리 안에서 여러 열이 연산기 하나를 함께 쓰려면 열마다 데이터를 연산기까지 옮길 작은 회로가 필요합니다. 이 회로들을 모두 합치면 연산기보다 더 넓은 면적을 차지할 수 있습니다. 연구진은 12월 18일 arXiv에 제출한 논문에서 PIMeval-Area를 소개했습니다. 설계 초기에 데이터 이동 회로와 연산기의 면적을 비교할 수 있는 도구입니다.

## Fulcrum은 왜 연산기 하나에 데이터 이동 회로가 수천 개나 필요할까

메모리 안에서 데이터를 직접 처리하는 방식을 PIM이라고 합니다. D램에서는 데이터를 저장하는 메모리 셀을 행과 열로 배열합니다. 이렇게 배열한 셀을 작은 구역으로 묶은 것이 서브어레이입니다. 한 열에 있는 셀에서 데이터를 읽거나 셀에 데이터를 쓸 때 신호가 오가는 선을 비트선이라고 합니다.

연구진은 기존 논문을 토대로 Fulcrum 정수 연산 모델을 구성했습니다. 이 모델에서는 서브어레이마다 연산기를 한 개씩 두고, 비트선마다 ‘워커’라는 회로를 세 개씩 붙입니다. 워커는 데이터를 잠시 저장했다가 옆으로 옮깁니다. 이렇게 워커를 따라 데이터를 옮겨야 여러 열이 같은 연산기를 쓸 수 있습니다.

공개 설정에 따르면 비트선 하나에 붙는 워커 세 개에는 값을 저장하는 데 트랜지스터 36개가, 값을 옮기는 데 9개가 필요합니다. 연구진이 비교 기준으로 삼은 1,024행짜리 서브어레이에는 비트선이 8,192개 있습니다. 편집국이 저장과 이동에 필요한 트랜지스터 수를 더한 뒤 비트선 수를 곱해 보니 워커에만 트랜지스터 368,640개가 필요했습니다. 연구진은 여러 열이 공유하는 연산기 한 개에 필요한 트랜지스터를 25,228개로 추정했습니다.

이 설계에서 덧셈기의 트랜지스터를 한 개 줄이면 서브어레이 전체에서도 한 개만 줄어듭니다. 반면 워커에 쓰는 트랜지스터를 비트선당 한 개씩 줄이면 서브어레이 전체에서 8,192개가 줄어듭니다. 설계자가 데이터 이동 회로부터 살펴볼 만한 이유입니다.

## 트랜지스터 수로 회로 면적을 어떻게 추정할까

같은 회로를 추가해도 메모리의 행과 열이 몇 개냐에 따라 그 회로가 전체 면적에서 차지하는 비율이 달라집니다. 예를 들어 비트선 수를 그대로 두고 행만 늘리면 워커 수는 그대로지만 데이터를 저장하는 셀은 늘어납니다. PIMeval-Area는 논문마다 다른 메모리 구성을 똑같이 맞춘 뒤 각 설계에 필요한 회로를 다시 셉니다.

연구진은 회로에 따라 트랜지스터 수를 다르게 계산했습니다. 워커는 회로도를 보고 트랜지스터 수를 정했습니다. 덧셈기처럼 하드웨어 기술 언어로 작성한 회로는 합성 도구인 Yosys와 ABC를 써서 기본 논리 회로인 게이트의 조합으로 바꿨습니다. 합성할 때는 신호가 언제까지 도착해야 한다는 시간 제약을 두지 않았습니다. 그런 다음 게이트 종류별로 필요한 트랜지스터 수를 더했습니다.

PIMeval-Area는 회로 하나에 필요한 트랜지스터 수에 해당 회로의 개수를 곱해 전체 트랜지스터 수를 구합니다. 기본 모델에서는 트랜지스터 하나가 배선과 여유 공간을 포함해 메모리 셀 몇 개만큼의 면적을 차지한다고 볼지 정합니다. 이 값을 면적 계수라고 합니다.

회로가 놓이는 위치에 따라 면적 계수를 다르게 설정할 수도 있습니다. 예를 들어 비트선의 미약한 신호를 읽는 증폭기 옆에 놓인 회로에는 표준화된 논리 회로를 조합해 만든 연산기와 다른 계수를 적용할 수 있습니다. 따라서 워커와 공유 연산기의 트랜지스터 수만으로는 두 회로의 실제 면적 비율을 알 수 없습니다.

## 배치와 배선을 마친 뒤에도 워커가 더 넓은 면적을 차지할까

어느 회로부터 손볼지 판단하려면 먼저 비교할 설계들의 행 수와 비트선 수를 맞춥니다. 그런 다음 열마다 붙는 회로의 전체 면적과 여러 열이 공유하는 회로의 면적을 비교합니다. 두 회로의 면적 계수를 바꿔 가며 면적이 더 큰 쪽이 바뀌는지 확인합니다.

이 추정치만으로 칩의 최종 크기를 확정할 수는 없습니다. 연구진은 제어 회로와 추가 회로가 기존 D램 구조에 미치는 영향을 계산에서 뺐습니다. 편집국은 공개 코드와 설정을 대조하고 워커에 필요한 트랜지스터 수를 계산했지만 합성과 면적 추정 전 과정을 다시 실행하지는 않았습니다.

워커가 실제로 공유 연산기보다 더 넓은 면적을 차지하는지 확인하려면 같은 공정과 시간 제약을 적용해 회로를 배치하고 배선한 뒤 면적을 비교해야 합니다. 특히 비트선 사이의 좁은 공간에 워커와 연결선을 함께 넣을 수 있는지가 중요합니다.

## 이해상충과 취재 조건

편집국의 관련 이해상충은 없습니다. 논문 저자가 직접 개발한 모델과 설정을 공개했습니다. 공개 자료만 열람했습니다. 재현성은 R2로, 연구진이 Python 3.10.6과 Yosys 0.61+44에서 시험한 환경과 실행 절차를 공개했습니다.

## 근거 원장

| 번호 | 주장 | 근거 |
| --- | --- | --- |
| C1 | PIMeval-Area는 비트선마다 반복하는 회로와 서브어레이가 공유하는 회로의 개수를 따로 계산해 메모리에 연산 기능을 넣을 때 늘어나는 면적을 추정합니다. | E2 · [자료 1](https://arxiv.org/html/2612.29893v1), [자료 2](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/configs/pim/pim_Fulcrum_int.cfg), [자료 3](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/pimarea/pim_area_model.py), [자료 5](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/README.md) |
| C2 | Fulcrum INT의 워커에 필요한 트랜지스터는 서브어레이당 368,640개로, 저자가 추정한 공유 연산기의 25,228개보다 많습니다. | E2 · [자료 1](https://arxiv.org/html/2612.29893v1), [자료 2](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/configs/pim/pim_Fulcrum_int.cfg), [자료 3](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/pimarea/pim_area_model.py) |
| C3 | 연구진은 시간 제약 없이 덧셈기를 합성했고 회로 위치에 따라 면적 계수를 달리 설정할 수 있게 했습니다. | E2 · [자료 1](https://arxiv.org/html/2612.29893v1), [자료 4](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/rtl/fulcrum/fulcrum_int_add32/synth.ys), [자료 5](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/README.md) |
| C4 | 연구진은 2026년 12월 18일에 논문 첫 버전을 제출했습니다. | E1 · [자료 6](https://arxiv.org/abs/2612.29893v1) |

## 출처

- [자료 1 · PIMeval-Area 논문 Ⅲ절과 표 Ⅲ](https://arxiv.org/html/2612.29893v1)
- [자료 2 · Fulcrum INT 회로별 설정](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/configs/pim/pim_Fulcrum_int.cfg)
- [자료 3 · 면적 계산 코드](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/pimarea/pim_area_model.py)
- [자료 4 · 32비트 덧셈기 합성 스크립트](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/rtl/fulcrum/fulcrum_int_add32/synth.ys)
- [자료 5 · 실행 환경과 사용법](https://raw.githubusercontent.com/UVA-LavaLab/PIMeval-Area/f8ddeb8e853b0474f8cb5924feea86326e2cd20c/README.md)
- [자료 6 · 논문 제출 이력](https://arxiv.org/abs/2612.29893v1)
