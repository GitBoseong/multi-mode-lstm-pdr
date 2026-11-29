# Multi-Mode LSTM Pedestrian Dead Reckoning

This repository accompanies **A Multi-Carrying-Mode End-to-End Deep Learning Framework for PDR** by Boseong Kim and Beomju Shin, published in *IEEE Sensors Journal* (2026). [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11773293) · [DOI](https://doi.org/10.1109/JSEN.2026.3748182)

A single LSTM model reconstructs a relative 2D walking trajectory from smartphone inertial measurements. It covers three carrying modes: looking at the screen, swinging the phone while walking, and holding it to the ear. The same model processes all three modes without a carrying-mode classifier.

## Two phones for outdoor training

| Phone | Recorded signals | Role |
| --- | --- | --- |
| Reference smartphone, held in the looking position | 1 Hz GNSS (GPS) positions and 50 Hz inertial measurements | Generate walking-distance labels from GNSS positions and heading-change labels from the pitch-compensated gyroscope |
| Experimental smartphone, carried in the looking, swing, or calling position | 50 Hz three-axis accelerometer and three-axis gyroscope | Supply the model inputs |

For paired recordings, the preprocessing code matches the nearest timestamps within 10 ms. Consecutive GNSS positions are projected into UTM Zone 52N to compute one-second distances. PCHIP interpolation supports distance aggregation over each 4-second window. The pitch-compensated vertical gyroscope rate is integrated over the same window to obtain the heading change.

In the released data, swing and calling sessions use paired CSVs with the reference recording identified by the `_ref.csv` suffix. The training notebook uses a single recording per looking session for both inputs and labels. The released preprocessing code evaluates the interpolated distance sequence at 10 Hz and obtains pitch from the logged orientation quaternion. [Training notebook](train.ipynb) · [Preprocessing code](src/data_processor.py)

## One phone for inference

The model takes a 4-second window of 200 samples. Each sample contains seven features: three acceleration axes, three gyroscope axes, and the acceleration magnitude. Two LSTM layers with 64 and 32 units feed two scalar outputs: walking distance in meters and heading change in radians.

Inference uses the accelerometer and gyroscope of one smartphone. Windows advance by 20 samples (0.4 s), and the predicted distance and heading change are scaled by `20 / 200` before integration into a 2D path relative to the starting position and heading.

## Run the notebooks

Use Python 3.8 and run Jupyter from the repository root. The included model and scalers were saved with Keras 2.10.0 and scikit-learn 1.3.2, respectively.

```bash
git clone https://github.com/GitBoseong/multi-mode-lstm-pdr.git
cd multi-mode-lstm-pdr
python -m pip install tensorflow==2.10.0 scikit-learn==1.3.2 numpy==1.24.4 pandas scipy pyproj matplotlib joblib h5py pillow opencv-python==4.11.0.86 notebook
python -m notebook
```

| Notebook | What it does |
| --- | --- |
| [predictPath.ipynb](predictPath.ipynb) | Runs the bundled LSTM on the indoor test recordings and saves trajectories under `results/predicted_trajectory/`. Keep the [model](saved_models/LSTM64_32_b512.h5) and its [scalers](saved_models/LSTM64_32_b512.joblib) together. |
| [train.ipynb](train.ipynb) | Builds training windows and labels from the outdoor recordings, trains the LSTM, and saves a new model and scaler pair. To use the new model for inference, update `model_path` in the prediction notebook. |
| [conv_PDR.ipynb](conv_PDR.ipynb) | Runs the conventional step-and-heading PDR baseline. |
| [make_fig.ipynb](make_fig.ipynb) | Plots the saved reference, conventional PDR, and LSTM trajectories. |
| [정량적분석.ipynb](%EC%A0%95%EB%9F%89%EC%A0%81%EB%B6%84%EC%84%9D.ipynb) | Computes final-position and cumulative-heading errors from the saved trajectories. |

The [recordings](data/tester1/) contain outdoor training sessions and indoor test sessions. The [results](results/) contain reference paths, saved predictions, and conventional PDR outputs.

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
