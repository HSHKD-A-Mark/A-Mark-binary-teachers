# A-Mark binary teachers

English | [한국어](README.ko.md)

This repository holds the training code and the clip lists of the five binary teachers of
[HSHKD A-Mark](https://github.com/HSHKD-A-Mark/A-Mark). Each teacher decides whether a 15-second clip contains its
target sound or `others`. The A-Mark student (Mark3.2.0) keeps the five teachers fixed and learns from their scores
on labeled and unlabeled audio.

Su Jin Ahn, Young Min Jeon, Jea Pil Ko, Ji Su Park. HSHKD A-Mark: An Audio Classification Model with Hard-Soft
Hybrid Knowledge Distillation. CSA 2025, LNEE vol. 1583, Springer, 2026. https://doi.org/10.1007/978-981-95-7896-2_41

## Teachers

| Folder | Code name | Label in code | Target sound | Target file names |
|---|---|---|---|---|
| [B_T_1](B_T_1/) | mark2.5.0 | `thumping` | footsteps of adults and children | `apartment_thumping_N.wav` |
| [B_T_2](B_T_2/) | mark2.6.0 | `water` | toilet flush and shower | `water_toilet_N.wav`, `water_shower_N.wav` |
| [B_T_3](B_T_3/) | mark2.7.0 | `construction` | drilling | `construction_drill_N.wav` |
| [B_T_4](B_T_4/) | mark2.8.0 | `construction` | hammering | `construction_hammer_N.wav` |
| [B_T_5](B_T_5/) | mark2.9.0 | `daily_human` | speech | `daily_human_talking_N.wav` |

The code in each folder takes the teacher's code name as `--mark_version`, and the five folders differ only in that
default value. `generate_dataset_index.py` takes the label from the file name, choosing the longest of the label
word, `others` and `unlabeled` that appears in the name. Clips of other teachers' targets are therefore named
`others_cross_<tag>_N.wav`, so that `others` is their only label word.

## Data

The repository contains no audio, because most clips come from AI Hub, whose terms do not allow redistribution. Each
folder lists its clips in two files.

`B_T_<n>/data/provenance_v2.csv` lists the v2 data used for the retraining. Each teacher has 250 clips, 50 of its
target sound and 200 `others`. The `others` are 100 background clips shared by the five teachers and 25 target clips
from each of the other four teachers. Half of the background clips are indoor household sounds from FSD50K and half
are outdoor sounds from AI Hub (traffic and a loudspeaker). Each row gives the source, the source file or ID, the
start time of the 15-second cut, the licence and the SHA-256 of the clip.

`B_T_<n>/data/provenance_v1.csv` lists the data behind the weights reported in the CSA 2025 paper. We matched 890 of
the 1,250 files byte for byte to AI Hub dataset 71296 and marked the rest `unknown`.

We collected v2 again at the scale and with the file names of A-Mark, and placed each recording in only one of the
teacher data, the student's labeled data, its unlabeled data and its test data.
[A-Mark/reproducibility/v2_data](https://github.com/HSHKD-A-Mark/A-Mark/tree/main/reproducibility/v2_data) describes
the rules and the scripts.

## Training

The commands below run inside the teacher's folder, because `teacher_train.py` writes its weights to the working
directory.

```bash
cd B_T_1
python fix_audio_length_to_240000.py --mark_version mark2.5.0   # writes data_wav/ (16 kHz, 15 s) from data/
python generate_dataset_index.py --mark_version mark2.5.0
python teacher_train.py --mark_version mark2.5.0 --seed 42      # best_teacher_{encoder,classifier}_mark2.5.0.pth
```

The A-Mark student needs the two `best_teacher_*` files from each teacher.

`teacher_train.py` resamples each clip to 16 kHz, peak-normalises it and cuts it into one-second segments, of which
it keeps the first five (64-band log-mel, hop 160). It splits the segments 80/20 at random with the run's seed and
uses the validation part to stop training and to choose the saved weights. Training uses Adam with learning rate
1e-4, batch size 8 and at most 80 epochs, stops after ten epochs without a lower validation loss and saves the
weights with the lowest validation loss. The first commit stopped after two epochs without improvement. On the
recollected v2 data the teachers then stopped after 4 to 7 epochs, so we raised the patience to ten, the value that
`student_train_distillation.py` uses.

## Results

The teachers are evaluated through the A-Mark student, whose v2 results over seeds 42, 1, 2, 3 and 4 are in the
[A-Mark README](https://github.com/HSHKD-A-Mark/A-Mark#results-of-the-v2-retraining). The table gives the number of
epochs each teacher trained in the v2 runs (early stopping with patience 10, at most 80 epochs).

| Seed | B_T_1 | B_T_2 | B_T_3 | B_T_4 | B_T_5 |
|---|---|---|---|---|---|
| 42 | 76 | 80 | 77 | 47 | 36 |
| 1 | 31 | 78 | 80 | 57 | 31 |
| 2 | 80 | 60 | 48 | 43 | 34 |
| 3 | 60 | 59 | 36 | 52 | 32 |
| 4 | 67 | 30 | 73 | 80 | 32 |

## Weights

The teacher weights are published with the student in
[A-Mark Release v1.0.0](https://github.com/HSHKD-A-Mark/A-Mark/releases/tag/v1.0.0), which holds one archive for the
paper weights, one archive for each v2 run and `SHA256SUMS.txt`. The A-Mark result files
(`results/v2/amark_v2_seed<n>.json`) record the SHA-256 of each teacher in each v2 run.

## License

The code is released under the PolyForm Noncommercial License 1.0.0 ([LICENSE](LICENSE)).
