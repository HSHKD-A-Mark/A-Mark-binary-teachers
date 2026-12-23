# A-Mark binary teachers

[English](README.md) | 한국어

이 저장소에는 [HSHKD A-Mark](https://github.com/HSHKD-A-Mark/A-Mark)의 이진 교사 다섯 개의 학습 코드와 클립 목록이 있다.
교사는 15초 클립에 자기 대상 소리가 들어 있는지, 아니면 `others`인지를 판단한다. A-Mark 학생 모델(Mark3.2.0)은 교사 다섯
개를 고정해 두고, 정답이 있는 오디오와 없는 오디오에서 교사 점수를 보고 배운다.

Su Jin Ahn, Young Min Jeon, Jea Pil Ko, Ji Su Park. HSHKD A-Mark: An Audio Classification Model with Hard-Soft
Hybrid Knowledge Distillation. CSA 2025, LNEE vol. 1583, Springer, 2026. https://doi.org/10.1007/978-981-95-7896-2_41

## 교사

| 폴더 | 코드 이름 | 코드의 라벨 | 대상 소리 | 대상 파일 이름 |
|---|---|---|---|---|
| [B_T_1](B_T_1/) | mark2.5.0 | `thumping` | 어른과 아이의 발소리 | `apartment_thumping_N.wav` |
| [B_T_2](B_T_2/) | mark2.6.0 | `water` | 변기 물 내림과 샤워 | `water_toilet_N.wav`, `water_shower_N.wav` |
| [B_T_3](B_T_3/) | mark2.7.0 | `construction` | 드릴 | `construction_drill_N.wav` |
| [B_T_4](B_T_4/) | mark2.8.0 | `construction` | 망치질 | `construction_hammer_N.wav` |
| [B_T_5](B_T_5/) | mark2.9.0 | `daily_human` | 말소리 | `daily_human_talking_N.wav` |

각 폴더의 코드는 교사의 코드 이름을 `--mark_version`으로 받으며, 다섯 폴더의 코드는 이 기본값만 다르다.
`generate_dataset_index.py`는 파일 이름에 들어 있는 라벨 단어, `others`, `unlabeled` 가운데 가장 긴 것을 라벨로 정한다.
그래서 다른 교사의 대상 클립은 `others`만 라벨 단어로 들어가도록 `others_cross_<tag>_N.wav`로 이름을 붙였다.

## 데이터

클립 대부분이 AI Hub에서 왔고 AI Hub 이용 약관은 재배포를 허용하지 않으므로 저장소에는 오디오가 없다. 폴더마다 클립 목록
파일 두 개를 둔다.

`B_T_<n>/data/provenance_v2.csv`는 재학습에 쓴 v2 데이터 목록이다. 교사마다 클립이 250개이며 자기 대상 소리 50개와
`others` 200개로 이루어진다. `others`는 다섯 교사가 함께 쓰는 배경 클립 100개와 나머지 교사 네 개의 대상 클립 25개씩이다.
배경 클립의 절반은 FSD50K의 실내 생활 소리이고 나머지 절반은 AI Hub의 실외 소리(교통 소음과 확성기)다. 행마다 출처, 출처
파일이나 ID, 15초를 잘라 낸 시작 시각, 라이선스, SHA-256을 적었다.

`B_T_<n>/data/provenance_v1.csv`는 CSA 2025 논문에 보고한 가중치를 학습한 데이터 목록이다. 파일 1,250개 가운데 890개를
AI Hub 데이터셋 71296의 파일과 바이트 단위로 맞췄고 나머지는 `unknown`으로 표시했다.

v2는 A-Mark의 규모와 파일 이름대로 다시 수집했고, 녹음 하나를 교사 데이터, 학생의 정답 데이터, 정답 없는 데이터, 시험
데이터 가운데 한 곳에만 넣었다. 규칙과 스크립트는
[A-Mark/reproducibility/v2_data](https://github.com/HSHKD-A-Mark/A-Mark/tree/main/reproducibility/v2_data)에 적었다.

## 학습

`teacher_train.py`는 실행한 폴더에 가중치를 쓰므로, 아래 명령은 교사 폴더 안에서 실행한다.

```bash
cd B_T_1
python fix_audio_length_to_240000.py --mark_version mark2.5.0   # writes data_wav/ (16 kHz, 15 s) from data/
python generate_dataset_index.py --mark_version mark2.5.0
python teacher_train.py --mark_version mark2.5.0 --seed 42      # best_teacher_{encoder,classifier}_mark2.5.0.pth
```

A-Mark 학생 모델에는 교사마다 `best_teacher_*` 파일 두 개가 필요하다.

`teacher_train.py`는 클립을 16 kHz로 맞추고 최댓값으로 정규화한 뒤 1초 조각으로 자르고, 앞의 조각 다섯 개를 쓴다(64밴드
로그 멜, hop 160). 조각은 실행의 시드로 무작위로 80 대 20으로 나누고, 20%의 검증 조각에서 잰 손실로 학습을 멈출 시점과
저장할 가중치를 고른다. 학습은 Adam(학습률 1e-4), 배치 크기 8, 최대 80에폭으로 하며, 검증 손실이 10에폭 동안 낮아지지 않으면
멈추고 검증 손실이 가장 낮았던 가중치를 저장한다. 첫 커밋은 2에폭 동안 나아지지 않으면 멈췄다. 그래서 다시 수집한 v2
데이터에서 교사가 4에폭에서 7에폭 사이에 멈췄고, 기다리는 에폭 수를 `student_train_distillation.py`가 쓰는 값인 10으로
늘렸다.

## 결과

교사는 A-Mark 학생을 통해 평가하며, 시드 42, 1, 2, 3, 4로 돌린 학생의 v2 결과는
[A-Mark README](https://github.com/HSHKD-A-Mark/A-Mark/blob/main/README.ko.md#v2-재학습-결과)에 있다. 아래 표는 v2 실행에서
교사마다 학습한 에폭 수다(인내 10의 조기 종료, 최대 80에폭).

| 시드 | B_T_1 | B_T_2 | B_T_3 | B_T_4 | B_T_5 |
|---|---|---|---|---|---|
| 42 | 76 | 80 | 77 | 47 | 36 |
| 1 | 31 | 78 | 80 | 57 | 31 |
| 2 | 80 | 60 | 48 | 43 | 34 |
| 3 | 60 | 59 | 36 | 52 | 32 |
| 4 | 67 | 30 | 73 | 80 | 32 |

## 가중치

교사 가중치는 학생 가중치와 함께 [A-Mark Release v1.0.0](https://github.com/HSHKD-A-Mark/A-Mark/releases/tag/v1.0.0)에
있다. 이 릴리스에는 논문 가중치 압축 파일 하나, v2 실행마다 압축 파일 하나, `SHA256SUMS.txt`가 있다. v2 실행마다 각 교사의
SHA-256은 A-Mark 결과 파일(`results/v2/amark_v2_seed<n>.json`)에 적혀 있다.

## 라이선스

코드는 PolyForm Noncommercial License 1.0.0으로 공개한다([LICENSE](LICENSE)).
