# Data of "Effect of column stirrup spacing on drift capacity of reinforced concrete frames"

This repository contains the data generated for the article

> A. Pala, M. Tan, M.T. Göğüş, Effect of column stirrup spacing on drift capacity of reinforced concrete frames.

The frames are regular planar reinforced concrete frames analyzed in OpenSeesPy. The strain limits and the
earthquake levels follow the Turkish Building Earthquake Code (TBEC). Symbols, definitions and methods are given in the
article and in `Online_Resource_1.pdf`.

## Contents

| Path | Content |
|---|---|
| `data/population_frames.csv` | The 29,200 frames, one row per frame: 34 model inputs, modal properties, yield point, maximum base shear and the drift ratios at the strain limits and at the shear capacity. Column `set` separates the training (20,432) and test (8,768) frames. |
| `data/population_cv_predictions.csv` | Cross-validated predictions of ridge regression, random forest and CatBoost for the training frames. |
| `data/test_predictions.csv` | CatBoost predictions for the test frames. |
| `data/test_curves_analyzed.csv`, `data/test_curves_predicted.csv` | Pushover curves of the test frames at 160 roof drift ratios. |
| `data/new_frames_inputs.csv` | Properties of the 200 new frames. |
| `data/new_frames_results.csv` | Results of the 200 new frames at five spacings, of 50 frames at every 10 mm and of 50 frames with two and four stirrup legs. |
| `data/new_frames_curves.csv` | Pushover curves of the 200 new frames at five spacings. |
| `data/new_frames_predictions.csv` | CatBoost predictions for the 200 new frames, stored before the frames were analyzed. |
| `data/paired_frames.csv` | The 3,000 frames analyzed with a narrow and a wide spacing, and 1,500 of them with forces proportional to the story masses. |
| `data/response_history_results.csv` | The 2,640 response-history analyses of 40 frames. |
| `data/response_history_example.csv` | Roof displacement and base shear histories of the example frame. |
| `data/sdof_results.csv` | Equivalent single-degree-of-freedom analyses of the 29,200 frames for four combinations of earthquake level and site class, with the decisions obtained from predicted capacities. |
| `data/ground_motion_records.csv`, `data/design_spectra.csv` | List of the records and design-spectrum parameters. |
| `data/column_test_pairs_model.csv` | Computed and measured drift ratios of the column pairs. |
| `figure_data/` | Plotted values that are not direct extracts of the files in `data/`. |
| `models/` | The 14 trained CatBoost models, compressed with gzip. |
| `data_dictionary.csv` | Description and unit of every column. |
| `Online_Resource_1.pdf` | Supplementary information of the article. |
| `LICENSE` | License terms. The data and the trained models are licensed under CC BY 4.0. |

All files are linked by `frame_id`.

## Figures

| Figure | Source |
|---|---|
| 2b | `data/population_frames.csv` |
| 3e | `data/new_frames_curves.csv`, frame `V5_20261225_00014` |
| 4 | `figure_data/Figure_4a.csv`, `figure_data/Figure_4b_model.csv` |
| 7 | `data/new_frames_curves.csv`, `data/new_frames_results.csv` |
| 8 | `data/new_frames_results.csv` (a, c), `figure_data/Figure_8d_14a.csv` (d), `figure_data/Figure_8e.csv` (e) |
| 9 | `data/response_history_example.csv`, `data/response_history_results.csv` |
| 10, 11d | `data/response_history_results.csv` |
| 11a, b, c | `data/new_frames_results.csv` |
| 12 | `data/population_cv_predictions.csv` (a to d), `figure_data/Figure_12e.csv` (e) |
| 13 | `figure_data/Figure_13a.csv` (a), `figure_data/Figure_13b.csv` (b) |
| 14 | `figure_data/Figure_8d_14a.csv` (a), `figure_data/Figure_14bc.csv` (b, c) |
| 15 | `data/sdof_results.csv` |
| S1 | `data/new_frames_results.csv`, `data/new_frames_predictions.csv` |

## Conventions

- Drift ratios are roof displacements divided by the total height of the frame.
- A limit that was not reached before the first bar fracture or the end of the analysis is censored:
  `censored_<event>` is 1 and `drift_<event>` is the last observed drift ratio. This value is a lower bound and not a
  drift capacity.
- LS and CP denote the Life Safety and Collapse Prevention limits, and IO denotes Immediate Occupancy. The endings `_b`
  and `_c` stand for beams and columns.
- Outcomes are `reached`, `not_reached` or `open`. An outcome is open if the analysis did not determine it.
- Empty cells mean "not defined".

## Trained models

The models were trained on the training frames only. Each model takes the 34 inputs in the order below, in the units of
`data/population_frames.csv`, and returns the natural logarithm of its target.

| Model file | Target | Unit | Training frames |
|---|---|---|---|
| `T1.cbm.gz` | first-mode period | s | 20,432 |
| `Vy.cbm.gz` | yield base shear of the idealized curve | kN | 12,213 |
| `drift_y.cbm.gz` | yield roof drift ratio of the idealized curve | - | 12,213 |
| `Vmax.cbm.gz` | peak base shear | kN | 12,213 |
| `drift_IO_b.cbm.gz` | roof drift ratio at the beam IO event | - | 20,260 |
| `drift_LS_b.cbm.gz` | roof drift ratio at the beam LS event | - | 19,805 |
| `drift_CP_b.cbm.gz` | roof drift ratio at the beam CP event | - | 19,505 |
| `drift_IO_c.cbm.gz` | roof drift ratio at the column IO event | - | 18,566 |
| `drift_LS_c.cbm.gz` | roof drift ratio at the column LS event | - | 17,015 |
| `drift_CP_c.cbm.gz` | roof drift ratio at the column CP event | - | 15,861 |
| `VVr_at_LS_b.cbm.gz` | beam shear ratio V/Vr at the beam LS event | - | 19,805 |
| `Gamma1.cbm.gz` | first-mode participation factor (mode normalized at the roof) | - | 20,432 |
| `mass_participation.cbm.gz` | effective mass ratio of the first mode | - | 20,432 |
| `curve.cbm.gz` | base shear at a given roof drift ratio | kN | 20,432 |

The models for the drift ratios at the limits were trained on the frames that reached the limit. The models of `Vy`,
`drift_y` and `Vmax` were trained on the frames whose curve passed a peak. `curve.cbm.gz` takes 35 inputs, the 34 inputs
followed by the roof drift ratio.

| Input | Column | Unit |
|---|---|---|
| 1 | `n_stories` | - |
| 2 | `n_bays` | - |
| 3 | `span_mean_m` | m |
| 4 | `span_max_m` | m |
| 5 | `span_min_m` | m |
| 6 | `story_height_first_m` | m |
| 7 | `story_height_typical_m` | m |
| 8 | `column_width_m` | m |
| 9 | `beam_width_m` | m |
| 10 | `beam_depth_m` | m |
| 11 | `cover_m` | m |
| 12 | `fck_kPa` | kPa |
| 13 | `fyk_MPa` | MPa |
| 14 | `fsu_MPa` | MPa |
| 15 | `eps_sy` | - |
| 16 | `steel_hardening_ratio` | - |
| 17 | `beam_dead_load_kN_m` | kN/m |
| 18 | `beam_live_load_kN_m` | kN/m |
| 19 | `frame_width_m` | m |
| 20 | `column_gravity_force_kN` | kN |
| 21 | `axial_load_ratio` | - |
| 22 | `column_long_ratio` | - |
| 23 | `column_bar_diameter_m` | m |
| 24 | `column_bars_per_face` | - |
| 25 | `beam_top_ratio` | - |
| 26 | `beam_bottom_ratio` | - |
| 27 | `beam_bar_diameter_m` | m |
| 28 | `beam_top_bars` | - |
| 29 | `beam_bottom_bars` | - |
| 30 | `column_stirrup_diameter_m` | m |
| 31 | `column_stirrup_spacing_m` | m |
| 32 | `column_stirrup_legs` | - |
| 33 | `beam_stirrup_diameter_m` | m |
| 34 | `beam_stirrup_spacing_m` | m |

Example (Python with `catboost`, `numpy` and `pandas`):

```python
import gzip
import numpy as np, pandas as pd
from catboost import CatBoostRegressor

frames = pd.read_csv('data/population_frames.csv')
X = frames[frames.set == 'test'].iloc[:, 2:36].to_numpy(float)       # the 34 inputs, in order

def load(name):
    return CatBoostRegressor().load_model(blob=gzip.open(f'models/{name}.cbm.gz').read())

drift_LS_c = np.exp(load('drift_LS_c').predict(X))                   # roof drift ratio at the first column LS limit
```

The models are valid within the ranges of the inputs in Table 1 of the article and for its modeling assumptions. They
do not replace a nonlinear analysis in design.

## Not included

- Ground-motion records. They are available from the NGA-West2 database under the record numbers in
  `data/ground_motion_records.csv`.
- Test data of other authors. The column tests are available from the PEER structural performance database. The curve of
  the two-story frame test is given in the source cited in the article.
- The analysis scripts, the pushover curves of the training frames and the remaining response histories. They are
  available from the corresponding author on request.
