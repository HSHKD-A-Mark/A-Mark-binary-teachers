# B_T_3: `construction` (drilling)

Code name `mark2.7.0`. Binary teacher for drilling against `others`. Target files are named `construction_drill_N.wav`; see the
[repository README](../README.md) for the data, the label rule and the training steps.

```bash
python fix_audio_length_to_240000.py --mark_version mark2.7.0
python generate_dataset_index.py --mark_version mark2.7.0
python teacher_train.py --mark_version mark2.7.0
```

- `data/provenance_v2.csv`: the 250 v2 clips (50 targets, 200 `others`).
- `data/provenance_v1.csv`: the 250 v1 clips behind the paper weights.
