# Multi-Mode LSTM Pedestrian Dead Reckoning

This repository accompanies **A Multi-Carrying-Mode End-to-End Deep Learning Framework for PDR** by Boseong Kim and Beomju Shin, published in *IEEE Sensors Journal* (2026). [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11773293) · [DOI](https://doi.org/10.1109/JSEN.2026.3748182)

A single LSTM model reconstructs a relative 2D walking trajectory from smartphone inertial measurements. It covers three carrying modes: looking at the screen, swinging the phone while walking, and holding it to the ear. The same model processes all three modes without a carrying-mode classifier.

## Final experiment files

`main` includes the datasets, model checkpoints, and Python implementation from the final `data_split` snapshot. For that experiment, start with **main_v3.ipynb** for training or **predictPath.ipynb** for inference. Both use the Tester 1 recordings by default. The dataset inspection notebook also lists recordings from Testers 2–4. [Training](notebooks/data_split/main_v3.ipynb) · [Inference](notebooks/data_split/predictPath.ipynb) · [Dataset inspection](notebooks/data_split/learningDataChecker.ipynb) · [Original snapshot](https://github.com/GitBoseong/multi-mode-lstm-pdr/tree/f17d572)

| Recording directory | CSV files |
| --- | ---: |
| [Tester 1](data/tester1/) | 180 |
| [Tester 2](data/tester2/) | 33 |
| [Tester 3](data/tester3/) | 30 |
| [Tester 4](data/tester4/) | 25 |
| [SC_AI-PDR_data](data/SC_AI-PDR_data/) | 20 |

For the published indoor evaluation, use the paper notebooks listed below. These use the preprocessing and trajectory code in `src/paper/` and the released LSTM checkpoint. The reported 18 cases refer to the indoor recordings selected by the paper prediction notebook. [Paper prediction notebook](notebooks/predict_trajectory.ipynb)

## Two phones for outdoor training

| Phone | Recorded signals | Role |
| --- | --- | --- |
| Reference smartphone, held in the looking position | 1 Hz GNSS (GPS) positions and 50 Hz inertial measurements | Generate walking-distance labels from GNSS positions and heading-change labels from the pitch-compensated gyroscope |
| Experimental smartphone, carried in the looking, swing, or calling position | 50 Hz three-axis accelerometer and three-axis gyroscope | Supply the model inputs |

For paired recordings, the preprocessing code matches the nearest timestamps within 10 ms. Consecutive GNSS positions are projected into UTM Zone 52N to compute one-second distances. PCHIP interpolation supports distance aggregation over each 4-second window. The pitch-compensated vertical gyroscope rate is integrated over the same window to obtain the heading change.

In the paper training set, swing and calling sessions use paired CSVs with the reference recording identified by the `_ref.csv` suffix. The training notebook uses a single recording per looking session for both inputs and labels. The paper preprocessing code evaluates the interpolated distance sequence at 10 Hz and obtains pitch from the logged orientation quaternion. [Training notebook](notebooks/train.ipynb) · [Preprocessing code](src/paper/data_processor.py)

## One phone for inference

The model takes a 4-second window of 200 samples. Each sample contains seven features: three acceleration axes, three gyroscope axes, and the acceleration magnitude. Two LSTM layers with 64 and 32 units feed two scalar outputs: walking distance in meters and heading change in radians.

Inference uses the accelerometer and gyroscope of one smartphone. Windows advance by 20 samples (0.4 s), and the predicted distance and heading change are scaled by `20 / 200` before integration into a 2D path relative to the starting position and heading.

## Run the notebooks

Use Python 3.8 and launch Jupyter from the repository root. Open the notebook you want under `notebooks/` and run its cells in order. The included model and scalers were saved with Keras 2.10.0 and scikit-learn 1.3.2, respectively.

```bash
git clone https://github.com/GitBoseong/multi-mode-lstm-pdr.git
cd multi-mode-lstm-pdr
python -m pip install tensorflow==2.10.0 scikit-learn==1.3.2 numpy==1.24.4 pandas scipy pyproj matplotlib joblib h5py pillow opencv-python==4.11.0.86 notebook
python -m notebook
```

The `data_split` directory also contains earlier experiments. In particular, `main_v2.ipynb` calls the historical `load_and_preprocess_all_in_one` API, and `figmaker.ipynb` expects an older checkpoint layout and scaler interface. [Experiment notebooks](notebooks/data_split/)

### Paper notebooks

| Notebook | What it does |
| --- | --- |
| [predict_trajectory.ipynb](notebooks/predict_trajectory.ipynb) | Runs the bundled LSTM on the indoor test recordings and saves trajectories under `results/predicted_trajectory/`. Keep the [model](saved_models/LSTM64_32_b512.h5) and its [scalers](saved_models/LSTM64_32_b512.joblib) together. |
| [train.ipynb](notebooks/train.ipynb) | Builds training windows and labels from the outdoor recordings, trains the LSTM, and saves a new model and scaler pair in `saved_models/`. To use the new model for inference, update `model_path` in the prediction notebook. |
| [conventional_pdr.ipynb](notebooks/conventional_pdr.ipynb) | Runs the conventional step-and-heading PDR baseline and writes trajectories under `results/conv/`. |
| [plot_floor_maps.ipynb](notebooks/plot_floor_maps.ipynb) | Overlays the reference, conventional PDR, and LSTM paths on the floor plan. |
| [compare_trajectories.ipynb](notebooks/compare_trajectories.ipynb) | Plots the saved trajectories in local metric coordinates. |
| [evaluate_trajectories.ipynb](notebooks/evaluate_trajectories.ipynb) | Computes final-position and cumulative-heading errors from the saved trajectories and writes the summary to `results/analysis/`. |

## Repository layout

| Directory | Contents |
| --- | --- |
| [`notebooks/`](notebooks/) | Paper workflows and the original experiments under [`data_split/`](notebooks/data_split/) |
| [`src/`](src/) | Final experiment code, shared model trainer, and paper-specific preprocessing and prediction under [`paper/`](src/paper/) |
| [`data/`](data/) | Recordings from four testers and the SC_AI-PDR dataset |
| [`saved_models/`](saved_models/) | LSTM checkpoint, fitted scalers, and additional checkpoint/scaler pairs |
| [`assets/floorplans/`](assets/floorplans/) | Floor plan image and its calibration file |
| [`results/`](results/) | Reference paths, LSTM predictions, conventional PDR outputs, and figures |

## Indoor evaluation

The paper evaluates 18 LSTM cases across two test routes (a loop walked in both directions and a corridor route), three carrying modes, and two devices (Galaxy S22 Ultra and Galaxy S20+). The indoor reference trajectories are based on floor plans and predefined turning points. Final-position error uses each route's predefined endpoint.

| Method | Mean final-position error | Mean heading error |
| --- | ---: | ---: |
| Conventional PDR | 6.12 m | 52.90° |
| Proposed LSTM | 4.57 m | 17.77° |

Swing was the most challenging mode. On the corridor route, its final-position error was 10.40 m on the Galaxy S22 Ultra and 16.32 m on the Galaxy S20+, versus 9.28 m for conventional PDR. The paper also reports distance-based metrics and compares the LSTM with MLP and 1D-CNN architectures. [Paper, Section IV](https://doi.org/10.1109/JSEN.2026.3748182)

## Citation

```bibtex
@article{kim2026multi,
  author  = {Kim, Boseong and Shin, Beomju},
  title   = {A Multi-Carrying-Mode End-to-End Deep Learning Framework for {PDR}},
  journal = {IEEE Sensors Journal},
  year    = {2026},
  doi     = {10.1109/JSEN.2026.3748182}
}
```
