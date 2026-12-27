---
edition: eda
decision: publish-candidate
title: "OpenROAD, 셀 소비전력을 직접 지정하면 전류를 중복 계산하던 오류 수정"
date: 2026-12-28
subject: "OpenROAD PDNSim set_pdnsim_inst_power 수정 #12984, 커밋 21157bb72fa1898f85c352c127d3c855df0a01cc"
summary: "OpenROAD는 이제 셀의 전류를 계산할 때 기존 전력 추정치를 설계자가 지정한 값으로 대체합니다. 수정 전에는 보고서의 총전력이 맞아도 전류를 과대평가할 수 있었습니다. 셀의 소비전력을 직접 지정한 설계라면 전압 강하를 다시 확인할 필요가 있습니다."
evidence_ceiling: E2
reproducibility: R2
conflicts: ["편집국의 관련 이해상충 없음", "OpenROAD 기여자가 수정 코드와 시험 결과를 함께 제공함"]
---

설계자가 회로의 기본 부품인 셀 하나의 소비전력을 0 W로 지정해도 OpenROAD는 그 셀에 전류가 흐른다고 계산할 수 있었습니다. OpenROAD 개발진은 12월 27일(UTC) 이 오류를 고친 코드를 병합했습니다. 이제는 설계자가 지정한 전력을 먼저 반영한 뒤 셀의 전류를 계산합니다.

## 보고서의 총전력은 맞는데 왜 전류는 더 크게 나왔을까

칩 안에서 전원을 공급하는 금속 배선에는 저항이 있습니다. 같은 배선이라도 전류가 많이 흐를수록 전압이 더 크게 떨어집니다. OpenROAD의 전원망 해석 도구인 PDNSim은 각 셀이 전원망에서 끌어 쓰는 전류를 계산해 배선의 전압 강하를 추정합니다.

PDNSim은 셀의 전기적 특성을 기록한 Liberty 형식의 파일을 읽고 소비전력을 추정합니다. 설계자는 특정 위치에 배치한 셀 하나의 소비전력을 `set_pdnsim_inst_power` 명령으로 직접 지정할 수 있습니다. 설명서에 따르면 PDNSim은 이때 추정치 대신 설계자가 지정한 값을 써야 합니다.

수정 전에는 PDNSim이 먼저 셀의 추정 소비전력을 공급 전압으로 나눠 전류를 구했습니다. 이 전류를 셀의 전원 연결점에 나눠 더한 뒤, 보고서에 쓸 전력은 설계자가 지정한 값으로 바꿨습니다. 그런데 각 연결점에 이미 더한 전류는 그대로 두고 설계자가 지정한 전력에 해당하는 전류를 또 더했습니다. 그래서 소비전력을 0 W로 지정해도 처음 계산한 전류가 남았습니다.

수정 후에는 PDNSim이 셀마다 계산에 쓸 전력을 먼저 정합니다. 설계자가 해당 분석 조건에 맞춰 지정한 값이 있으면 그 값을 씁니다. 없으면 모든 조건에 공통으로 지정한 값을 찾습니다. 둘 다 없으면 기존 추정치를 씁니다. 이렇게 셀마다 한 가지 값을 정해 총전력과 연결점별 전류를 모두 계산합니다.

## 버퍼 하나로 전류가 제대로 계산되는지 확인하는 법

개발진은 신호를 받아 다시 내보내는 버퍼 한 개를 전원선에 연결해 전류를 확인했습니다. 공개된 시험에서는 Nangate45 라이브러리의 표준 조건에서 버퍼에 1.1 V를 공급합니다. 그런 다음 전원망을 회로 시뮬레이션에 쓰는 SPICE 형식으로 저장하고, 이 파일에서 각 부하가 끌어 쓰는 전류를 찾아 모두 더합니다.

설계자가 지정한 소비전력 1.1 mW를 공급 전압 1.1 V로 나누면 전류는 1 mA입니다. 개발자는 이 조건에서 계산한 전류가 수정 전 1.057 mA에서 수정 후 1.000 mA로 바뀌었다고 보고했습니다. 소비전력을 0 W로 지정한 시험에서는 수정 전에 57.15 µA가 남았지만 수정 후에는 0 A가 나왔다고 밝혔습니다.

## 여러 셀을 쓴 예제에서는 총전력이 같아도 최대 전압 강하가 달라졌습니다

편집국은 최대공약수를 구하는 예제 설계 `gcd`의 수정 전후 기준 출력을 대조했습니다. 빠른 셀 모델을 쓰는 `min` 조건에서 두 셀에 각각 10 µW를 지정했을 때 총전력은 두 파일 모두 156 µW였습니다. 최대 전압 강하는 152 mV에서 151 mV로 바뀌었습니다.

배선은 그대로 두고 전원망 해석에 쓰는 전류를 바로잡아 생긴 차이입니다. 편집국은 공개 코드와 시험 입력, 기준 출력을 확인했습니다. 도구를 직접 실행하거나 실제 칩에서 전압을 측정하지는 않았습니다.

## 어떤 설계에서 전압 강하를 다시 계산해야 할까

먼저 분석 스크립트에서 앞서 설명한 명령으로 소비전력을 지정한 셀 가운데 Liberty 모델이 있는 셀을 찾습니다. 이런 셀이 있다면 배선과 전원 공급 위치, 분석 조건을 그대로 두고 수정 전후에 전압이 가장 크게 떨어지는 위치와 그곳의 전압 강하를 비교하는 편이 좋습니다.

기존 보고서에서 전압이 낮게 나왔다고 곧바로 전원선을 넓힐 필요는 없습니다. 전류를 바로잡은 뒤에도 전압 강하가 허용치를 넘는 구간이 어디인지 먼저 확인해야 합니다.

실제로 쓰는 빌드에 수정 커밋이 포함됐는지도 확인해야 합니다. 버퍼 한 개로 시험하면 지정한 전력에 맞는 전류가 나오는지 확인할 수 있습니다. 이 시험을 통과해도 실제 설계에 입력한 전력값이 적절한지는 별도로 검토해야 합니다.

## 이해상충과 취재 조건

편집국의 관련 이해상충 없음. OpenROAD 기여자가 수정 코드와 시험 결과를 함께 제공함. 공개 자료만 이용했습니다.

## 근거 원장

| 주장 | 근거 | 범위 |
|---|---|---|
| C1 전력을 먼저 대체해 전류 중복 계산을 없앴습니다. | E2 · 1–4, 6 | 셀별 전력을 지정한 정적 전원망 해석 |
| C2 버퍼 시험에서 지정 전력에 맞게 전류가 바뀌었습니다. | E2 · 1, 5, 6 | 개발자 보고와 시험의 기대값 |
| C3 총전력이 같아도 최대 전압 강하가 달라졌습니다. | E2 · 7–9 | gcd의 min 조건 기준 출력 |

## 출처

1. [수정 제안 #12984와 개발자 시험 결과](https://api.github.com/repos/The-OpenROAD-Project/OpenROAD/pulls/12984)
2. [PDNSim 전력 지정 명령 설명](https://raw.githubusercontent.com/The-OpenROAD-Project/OpenROAD/21157bb72fa1898f85c352c127d3c855df0a01cc/openroad/psm/README.md)
3. [수정 전 전류 계산 코드](https://raw.githubusercontent.com/The-OpenROAD-Project/OpenROAD/aad5f907386493326dedd085760a0046e173ba5d/openroad/psm/src/ir_solver.cpp)
4. [수정 후 전류 계산 코드](https://raw.githubusercontent.com/The-OpenROAD-Project/OpenROAD/21157bb72fa1898f85c352c127d3c855df0a01cc/openroad/psm/src/ir_solver.cpp)
5. [버퍼 한 개의 배치와 배선](https://raw.githubusercontent.com/The-OpenROAD-Project/OpenROAD/21157bb72fa1898f85c352c127d3c855df0a01cc/openroad/psm/test/inst_power_override.def)
6. [버퍼 전류 검사 스크립트](https://raw.githubusercontent.com/The-OpenROAD-Project/OpenROAD/21157bb72fa1898f85c352c127d3c855df0a01cc/openroad/psm/test/inst_power_override.tcl)
7. [gcd 설계의 전력 설정](https://raw.githubusercontent.com/The-OpenROAD-Project/OpenROAD/21157bb72fa1898f85c352c127d3c855df0a01cc/openroad/psm/test/corners_assign_power.tcl)
8. [수정 전 gcd 기준 출력](https://raw.githubusercontent.com/The-OpenROAD-Project/OpenROAD/aad5f907386493326dedd085760a0046e173ba5d/openroad/psm/test/corners_assign_power.ok)
9. [수정 후 gcd 기준 출력](https://raw.githubusercontent.com/The-OpenROAD-Project/OpenROAD/21157bb72fa1898f85c352c127d3c855df0a01cc/openroad/psm/test/corners_assign_power.ok)
