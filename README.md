# A-Mark binary teachers

English | [한국어](README.ko.md)

Training code and clip provenance for the five binary teachers of
[HSHKD A-Mark](https://github.com/HSHKD-A-Mark/A-Mark). Each teacher decides whether a 15-second clip contains
one named sound or `others`. The A-Mark student (Mark3.2.0) keeps the five teachers fixed and uses their scores as
soft targets on labeled and unlabeled audio.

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

The code inside each folder still uses its original name (`mark2.5.0` to `mark2.9.0`), which is passed as
`--mark_version`. The five folders hold the same code apart from that default value. `generate_dataset_index.py`
takes the label from the file name: the longest of the label word, `others` and `unlabeled` that appears in the name
wins. Clips of other teachers' targets are therefore named `others_cross_<tag>_N.wav`, which contains none of the
label words.

## Data

The repository contains no audio. Most clips come from AI Hub, whose terms do not allow redistribution, so each
folder lists its clips.

- `B_T_<n>/data/provenance_v2.csv`: the v2 data used for retraining. Each teacher has 250 clips: 50 targets and
  200 `others`. The `others` are 100 background clips shared by all five teachers (half indoor household sounds from
  FSD50K, half outdoor sounds from AI Hub: traffic and a loudspeaker) and 25 target clips from each of the other four
  teachers. Every row gives the source, the source file or ID, the start time of the 15-second cut, the licence and
  the SHA-256 of the clip.
- `B_T_<n>/data/provenance_v1.csv`: the data behind the weights reported in the CSA 2025 paper. We matched 890 of
  the 1,250 files byte for byte to AI Hub dataset 71296 and marked the rest `unknown`.

v2 keeps the A-Mark scale and file names and was collected again with recording-level separation: each recording
appears in only one of teacher data, student labeled data, student unlabeled data and student test data. The rules
and scripts are in [A-Mark/reproducibility/v2_data](https://github.com/HSHKD-A-Mark/A-Mark/tree/main/reproducibility/v2_data).

## Training

Each step runs from inside the teacher's folder, because `teacher_train.py` writes its weights to the working
directory.

```bash
cd B_T_1
python fix_audio_length_to_240000.py --mark_version mark2.5.0   # writes data_wav/ (16 kHz, 15 s) from data/
python generate_dataset_index.py --mark_version mark2.5.0
python teacher_train.py --mark_version mark2.5.0 --seed 42      # best_teacher_{encoder,classifier}_mark2.5.0.pth
```

The A-Mark student needs only the two `best_teacher_*` files from each teacher. `run_all.py` additionally trains a
binary distilled student and evaluates it, which the A-Mark student does not use.

`teacher_train.py` resamples each clip to 16 kHz, peak-normalises it and cuts it into one-second segments, of which
the first five are kept (64-band log-mel, hop 160). Training uses Adam with learning rate 1e-4, batch size 8 and at
most 80 epochs, stops after ten epochs without a lower validation loss and saves the weights with the lowest
validation loss. The first commit stopped after two epochs. On the recollected v2 data the teachers then stopped
after 4 to 7 epochs, so we raised the patience to ten, the value `student_train_distillation.py` uses.

The validation set comes from the same pool as the training set. `teacher_train.py` splits the one-second segments,
not the clips, 80/20 at random with the run's seed, so most clips have segments on both sides: 169 of 250 with
seed 42. Validation loss is therefore optimistic. It serves to stop training and to choose the saved weights. The
reported A-Mark results come from the student test set, which shares no recording with any teacher data.

## Results

The teachers are measured through the A-Mark student, whose v2 results (five runs, seeds 42, 1, 2, 3 and 4, mean ±
standard deviation) are in the [A-Mark README](https://github.com/HSHKD-A-Mark/A-Mark#results-of-the-v2-retraining).
In every run all five teachers were trained from scratch with that run's seed. Epochs trained (early stopping with
patience 10, at most 80):

| Seed | B_T_1 | B_T_2 | B_T_3 | B_T_4 | B_T_5 |
|---|---|---|---|---|---|
| 42 | 76 | 80 | 77 | 47 | 36 |
| 1 | 31 | 78 | 80 | 57 | 31 |
| 2 | 80 | 60 | 48 | 43 | 34 |
| 3 | 60 | 59 | 36 | 52 | 32 |
| 4 | 67 | 30 | 73 | 80 | 32 |

## Weights

The teacher weights are published with the student in
[A-Mark Release v1.0.0](https://github.com/HSHKD-A-Mark/A-Mark/releases/tag/v1.0.0): one archive for the paper
weights and one for each v2 run, with `SHA256SUMS.txt`. The SHA-256 of every teacher in every v2 run is also
recorded in the A-Mark result files (`results/v2/amark_v2_seed<n>.json`).

## License

PolyForm Noncommercial License 1.0.0. See [LICENSE](LICENSE).
