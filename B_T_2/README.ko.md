# B_T_2: `water`(변기 물 내림과 샤워)

[English](README.md) | 한국어

이 폴더에는 이진 교사 `mark2.6.0`이 있으며, 이 교사는 클립에 변기 물 내림이나 샤워 소리가 들어 있는지 `others`인지 판단한다. 대상 파일의
이름은 `water_toilet_N.wav`와 `water_shower_N.wav` 형식이다. 데이터, 라벨 규칙, 학습 단계는 [저장소 README](../README.ko.md)에 있다.

```bash
python fix_audio_length_to_240000.py --mark_version mark2.6.0
python generate_dataset_index.py --mark_version mark2.6.0
python teacher_train.py --mark_version mark2.6.0 --seed 42
```

`data/provenance_v2.csv`는 v2 클립 250개(대상 소리 50개와 `others` 200개)의 목록이고, `data/provenance_v1.csv`는 논문
가중치를 학습한 v1 클립 250개의 목록이다.
