# A-Mark binary teachers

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

The code inside each folder still uses its original name (`mark2.5.0` to `mark2.9.0`); pass it as `--mark_version`.
The five folders hold the same code apart from that default value. `generate_dataset_index.py` takes the label from
the file name: the longest of the label word, `others` and `unlabeled` that appears in the name wins. Clips of other
teachers' targets are therefore named `others_cross_<tag>_N.wav`, which contains none of the label words.

## Data

Audio is not in this repository. Most of it comes from AI Hub, whose terms do not allow redistribution, so each
folder lists its clips instead.

- `B_T_<n>/data/provenance_v2.csv`: the v2 data used for retraining. Each teacher has 250 clips: 50 targets and
  200 `others`. The `others` are 100 background clips shared by all five teachers (half indoor household sounds from
  FSD50K, half outdoor sounds from AI Hub: traffic and a loudspeaker) and 25 target clips from each of the other four
  teachers. Every row gives the source, the source file or ID, the start time of the 15-second cut, the licence and
  the SHA-256 of the clip.
- `B_T_<n>/data/provenance_v1.csv`: the data behind the weights reported in the CSA 2025 paper. 890 of the 1,250
  files were matched byte for byte to AI Hub dataset 71296. The rest could not be traced and are marked `unknown`.

v2 keeps the A-Mark scale and file names but was collected again with recording-level separation: no recording
appears in more than one of teacher data, student labeled data, student unlabeled data and student test data. The
rules and scripts are in [A-Mark/reproducibility/v2_data](https://github.com/HSHKD-A-Mark/A-Mark/tree/main/reproducibility/v2_data).

## Training

Run each step from inside the teacher's folder; `teacher_train.py` writes its weights to the working directory.

```bash
cd B_T_1
python fix_audio_length_to_240000.py --mark_version mark2.5.0   # data/ -> data_wav/, 16 kHz, 15 s
python generate_dataset_index.py --mark_version mark2.5.0
python teacher_train.py --mark_version mark2.5.0 --seed 42      # best_teacher_{encoder,classifier}_mark2.5.0.pth
```

The A-Mark student needs only the two `best_teacher_*` files from each teacher. `run_all.py` additionally trains a
binary distilled student and evaluates it, which the A-Mark student does not use.

What `teacher_train.py` does: each clip is resampled to 16 kHz, peak-normalised and cut into one-second segments;
the first five segments are kept (64-band log-mel, hop 160). Adam with learning rate 1e-4, batch size 8, at most 80
epochs, early stopping after ten epochs without a lower validation loss, and the weights with the lowest validation
loss are saved. The first commit stopped after two epochs; on the recollected v2 data the teachers then stopped after
4 to 7 epochs, so the patience was raised to ten, the value `student_train_distillation.py` uses.

The validation set comes from the same pool as the training set. `teacher_train.py` splits the one-second segments,
not the clips, 80/20 at random with the run's seed, so most clips have segments on both sides: 169 of 250 with
seed 42.
Validation loss is therefore optimistic. It is used only to stop training and to choose the saved weights. The
reported A-Mark results come from the student test set, which shares no recording with any teacher data.

## Results

The teachers are not scored on a test set of their own. Their effect is measured through the A-Mark student, whose
v2 results (five runs, seeds 42, 1, 2, 3 and 4, mean ± standard deviation) are in the
[A-Mark README](https://github.com/HSHKD-A-Mark/A-Mark#results-of-the-v2-retraining). In every run all five teachers
were trained from scratch with that run's seed. Epochs trained (early stopping with patience 10, at most 80):

| Seed | B_T_1 | B_T_2 | B_T_3 | B_T_4 | B_T_5 |
|---|---|---|---|---|---|
| 42 | 76 | 80 | 77 | 47 | 36 |
| 1 | 31 | 78 | 80 | 57 | 31 |
| 2 | 80 | 60 | 48 | 43 | 34 |
| 3 | 60 | 59 | 36 | 52 | 32 |
| 4 | 67 | 30 | 73 | 80 | 32 |

The SHA-256 of every teacher's weights in every run is recorded in the A-Mark result files
(`results/v2/amark_v2_seed<n>.json`). The weights themselves are not in this repository.

## License

PolyForm Noncommercial License 1.0.0. See [LICENSE](LICENSE).
