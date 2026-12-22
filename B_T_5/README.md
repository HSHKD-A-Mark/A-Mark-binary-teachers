# B_T_5: `daily_human` (speech)

Code name `mark2.9.0`. Binary teacher for speech against `others`. Target files are named `daily_human_talking_N.wav`; see the
[repository README](../README.md) for the data, the label rule and the training steps.

```bash
python fix_audio_length_to_240000.py --mark_version mark2.9.0
python generate_dataset_index.py --mark_version mark2.9.0
python teacher_train.py --mark_version mark2.9.0
```

- `data/provenance_v2.csv`: the 250 v2 clips (50 targets, 200 `others`).
- `data/provenance_v1.csv`: the 250 v1 clips behind the paper weights.
