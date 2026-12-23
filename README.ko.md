# A-Mark binary teachers

[English](README.md) | 한국어

[HSHKD A-Mark](https://github.com/HSHKD-A-Mark/A-Mark)의 이진 교사 모델 5개의 학습 코드와 클립 출처 목록입니다.
교사 모델은 15초 클립에 지정된 소리 하나가 들어 있는지, 아니면 `others`인지를 판단합니다. A-Mark 학생 모델
(Mark3.2.0)은 교사 5개를 고정해 두고 그 점수를 정답이 있는 오디오와 없는 오디오 모두의 소프트 타깃으로 씁니다.

Su Jin Ahn, Young Min Jeon, Jea Pil Ko, Ji Su Park. HSHKD A-Mark: An Audio Classification Model with Hard-Soft
Hybrid Knowledge Distillation. CSA 2025, LNEE vol. 1583, Springer, 2026. https://doi.org/10.1007/978-981-95-7896-2_41

## 교사 모델

| 폴더 | 코드 이름 | 코드의 라벨 | 대상 소리 | 대상 파일 이름 |
|---|---|---|---|---|
| [B_T_1](B_T_1/) | mark2.5.0 | `thumping` | 어른과 아이의 발소리 | `apartment_thumping_N.wav` |
| [B_T_2](B_T_2/) | mark2.6.0 | `water` | 변기 물 내림과 샤워 | `water_toilet_N.wav`, `water_shower_N.wav` |
| [B_T_3](B_T_3/) | mark2.7.0 | `construction` | 드릴 | `construction_drill_N.wav` |
| [B_T_4](B_T_4/) | mark2.8.0 | `construction` | 망치질 | `construction_hammer_N.wav` |
| [B_T_5](B_T_5/) | mark2.9.0 | `daily_human` | 말소리 | `daily_human_talking_N.wav` |

각 폴더의 코드는 원래 이름(`mark2.5.0`부터 `mark2.9.0`까지)을 그대로 쓰고 이 이름을 `--mark_version`으로
넘깁니다. 다섯 폴더의 코드는 이 기본값만 다르고 나머지는 같습니다. `generate_dataset_index.py`는 파일 이름에서
라벨을 정합니다. 이름에 들어 있는 라벨 단어, `others`, `unlabeled` 중 가장 긴 것이 라벨이 됩니다. 그래서 다른
교사의 대상 클립은 라벨 단어가 하나도 들어가지 않도록 `others_cross_<tag>_N.wav`로 이름을 붙였습니다.

## 데이터

이 저장소에는 오디오가 없습니다. 클립 대부분은 AI Hub에서 왔고 AI Hub 이용 약관은 재배포를 허용하지 않아서
폴더마다 클립 목록을 둡니다.

- `B_T_<n>/data/provenance_v2.csv`: 재학습에 쓴 v2 데이터입니다. 교사마다 클립이 250개이고 대상 50개와
  `others` 200개입니다. `others`는 다섯 교사가 함께 쓰는 배경 클립 100개(절반은 FSD50K의 실내 생활 소리, 절반은
  AI Hub의 실외 소리인 교통 소음과 확성기)와, 나머지 교사 4개의 대상 클립을 25개씩 모은 것입니다. 행마다 출처,
  원본 파일이나 ID, 15초를 자른 시작 시각, 라이선스, SHA-256이 있습니다.
- `B_T_<n>/data/provenance_v1.csv`: CSA 2025 논문에 보고한 가중치를 학습한 데이터입니다. 1,250개 중 890개를
  AI Hub 71296 데이터셋과 바이트 단위로 맞췄고 나머지는 `unknown`으로 표시했습니다.

v2는 A-Mark의 규모와 파일 이름을 유지하면서 녹음 단위로 분리해 다시 모았습니다. 녹음 하나는 교사 데이터, 학생의
정답 데이터, 학생의 정답 없는 데이터, 학생의 시험 데이터 중 한 곳에만 들어갑니다. 규칙과 스크립트는
[A-Mark/reproducibility/v2_data](https://github.com/HSHKD-A-Mark/A-Mark/tree/main/reproducibility/v2_data)에
있습니다.

## 학습

`teacher_train.py`는 실행한 폴더에 가중치를 쓰므로, 각 단계를 교사 폴더 안에서 실행합니다.

```bash
cd B_T_1
python fix_audio_length_to_240000.py --mark_version mark2.5.0   # writes data_wav/ (16 kHz, 15 s) from data/
python generate_dataset_index.py --mark_version mark2.5.0
python teacher_train.py --mark_version mark2.5.0 --seed 42      # best_teacher_{encoder,classifier}_mark2.5.0.pth
```

A-Mark 학생 모델에는 교사마다 `best_teacher_*` 파일 두 개만 있으면 됩니다. `run_all.py`는 이진 증류 학생 모델을
추가로 학습하고 평가하는데, 이 모델은 A-Mark 학생이 쓰지 않습니다.

`teacher_train.py`는 클립마다 16 kHz로 맞추고 최대값으로 정규화한 뒤 1초 조각으로 자르고 앞의 5개 조각을
씁니다(64밴드 로그 멜, hop 160). 학습은 Adam(학습률 1e-4), 배치 크기 8, 최대 80에폭이고 검증 손실이 10에폭
동안 낮아지지 않으면 멈추며 검증 손실이 가장 낮을 때의 가중치를 저장합니다. 첫 커밋은 2에폭 동안 나아지지
않으면 멈췄습니다. 다시 모은 v2 데이터에서 교사들이 4에폭에서 7에폭 사이에 멈춰서, 인내를 10으로 늘렸습니다.
`student_train_distillation.py`가 쓰는 값입니다.

검증 데이터는 학습 데이터와 같은 묶음에서 나옵니다. `teacher_train.py`는 클립이 아니라 1초 조각을 실행의 시드로
무작위로 80 대 20으로 나누기 때문에, 대부분의 클립은 조각이 양쪽에 모두 들어갑니다(시드 42에서는 250개 중
169개). 그래서 검증 손실은 실제보다 낮게 나옵니다. 검증 손실은 학습을 멈추고 저장할 가중치를 고르는 데 씁니다.
A-Mark 결과는 학생의 시험 데이터에서 나오고 시험 데이터는 어떤 교사 데이터와도 녹음을 공유하지 않습니다.

## 결과

교사 모델은 A-Mark 학생을 통해 평가합니다. 학생의 v2 결과(시드 42, 1, 2, 3, 4로 다섯 번 실행한 평균 ± 표준편차)는
[A-Mark README](https://github.com/HSHKD-A-Mark/A-Mark/blob/main/README.ko.md#v2-재학습-결과)에 있습니다. 실행마다
교사 5개를 그 실행의 시드로 처음부터 학습했습니다. 학습한 에폭 수는 다음과 같습니다(인내 10의 조기 종료, 최대
80에폭).

| 시드 | B_T_1 | B_T_2 | B_T_3 | B_T_4 | B_T_5 |
|---|---|---|---|---|---|
| 42 | 76 | 80 | 77 | 47 | 36 |
| 1 | 31 | 78 | 80 | 57 | 31 |
| 2 | 80 | 60 | 48 | 43 | 34 |
| 3 | 60 | 59 | 36 | 52 | 32 |
| 4 | 67 | 30 | 73 | 80 | 32 |

## 가중치

교사 가중치는 학생 가중치와 함께 [A-Mark Release v1.0.0](https://github.com/HSHKD-A-Mark/A-Mark/releases/tag/v1.0.0)에
있습니다. 논문 가중치 압축 파일 하나와 v2 실행마다 압축 파일 하나가 있고 `SHA256SUMS.txt`가 함께 있습니다.
v2 실행마다 각 교사의 SHA-256은 A-Mark 결과 파일(`results/v2/amark_v2_seed<n>.json`)에도 있습니다.

## 라이선스

PolyForm Noncommercial License 1.0.0을 따릅니다. 전문은 [LICENSE](LICENSE)에 있습니다.
