# B_T_3: `construction` (drilling)

English | [한국어](README.ko.md)

This folder holds the binary teacher `mark2.7.0`, which decides whether a clip contains drilling or `others`. Its target
files are named `construction_drill_N.wav`. The [repository README](../README.md) describes the data, the label rule and the training
steps.

```bash
python fix_audio_length_to_240000.py --mark_version mark2.7.0
python generate_dataset_index.py --mark_version mark2.7.0
python teacher_train.py --mark_version mark2.7.0 --seed 42
```

`data/provenance_v2.csv` lists the 250 v2 clips, 50 of the target sound and 200 `others`, and `data/provenance_v1.csv`
lists the 250 v1 clips behind the paper weights.
