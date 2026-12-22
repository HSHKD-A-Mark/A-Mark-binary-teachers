# B_T_4: `construction` (hammering)

Code name `mark2.8.0`. Binary teacher for hammering against `others`. Target files are named `construction_hammer_N.wav`; see the
[repository README](../README.md) for the data, the label rule and the training steps.

```bash
python fix_audio_length_to_240000.py --mark_version mark2.8.0
python generate_dataset_index.py --mark_version mark2.8.0
python teacher_train.py --mark_version mark2.8.0
```

- `data/provenance_v2.csv`: the 250 v2 clips (50 targets, 200 `others`).
- `data/provenance_v1.csv`: the 250 v1 clips behind the paper weights.
