<h1 align="center">🍎 Fruit Spoilage Detection</h1>

<p align="center">Point a webcam at a fruit and the app says fresh or rotten. A custom CNN with a Tkinter app, built as a Computer Engineering minor project.</p>

<p align="center">
  <img src="https://img.shields.io/badge/model-Keras%20CNN-ff6f00" alt="CNN">
  <img src="https://img.shields.io/badge/app-Tkinter%20%2B%20OpenCV-3776ab" alt="Tkinter">
  <img src="https://img.shields.io/badge/accuracy-97.8%25-brightgreen" alt="Accuracy">
  <img src="https://img.shields.io/badge/classes-8-blue" alt="Classes">
</p>

<table>
  <tr>
    <td width="50%"><img src="https://github.com/Alpha107/Fruit-Spoilage-Detection-System/assets/115240879/cc46f849-b6e2-4774-abf5-ea7d40764251" alt="Prediction 1"></td>
    <td width="50%"><img src="https://github.com/Alpha107/Fruit-Spoilage-Detection-System/assets/115240879/94d16144-d25b-4899-afc0-f7f2c2322574" alt="Prediction 2"></td>
  </tr>
</table>

## Results

| Accuracy | Precision | Recall |
|---|---|---|
| **97.82 %** | 96.17 % | 96.00 % |

Classes: fresh and rotten **apple, banana, orange, grape**. The data is a team-collected set plus [Kaggle Fruits](https://www.kaggle.com/datasets/moltean/fruits).

## How it works

```mermaid
flowchart LR
    I["Fruit images"] --> P1["K-means colour"]
    I --> P2["Greyscale"]
    I --> P3["Sobel edges"]
    I --> P4["Noise"]
    I --> P5["Gamma shading"]
    P1 & P2 & P3 & P4 & P5 --> G["Custom combined generator"]
    G --> C["CNN · Adam · 15 epochs · batch 60"]
    C --> A["Tkinter app<br/>load · capture · process"]
```

**The key trick:** Keras's `ImageDataGenerator` accepts only one preprocessing function, so the team wrote a combined generator that feeds all five variants into the same training run.

<table>
  <tr>
    <td width="50%"><img src="https://github.com/Alpha107/Fruit-Spoilage-Detection-System/assets/115240879/0ff11f5c-a608-42cd-8f88-ea415e531eed" alt="Block diagram"><br><sub><b>System block diagram</b></sub></td>
    <td width="50%"><img src="https://github.com/Alpha107/Fruit-Spoilage-Detection-System/assets/115240879/682fb560-3cdc-46c9-9ea1-dcf1f48da1c9" alt="Model"><br><sub><b>Model architecture</b></sub></td>
  </tr>
</table>

<details>
<summary><b>Training curves and flowchart</b></summary>
<br>
<img src="https://github.com/Alpha107/Fruit-Spoilage-Detection-System/assets/115240879/5c69f469-f2e4-4699-9bff-232f3587f21f" width="640" alt="Performance 1"><br>
<img src="https://github.com/Alpha107/Fruit-Spoilage-Detection-System/assets/115240879/60f161cc-0520-428a-a386-603fd6e5524f" width="640" alt="Performance 2"><br>
<img src="https://github.com/Alpha107/Fruit-Spoilage-Detection-System/assets/115240879/883f5c91-3577-484a-8a1f-14b43ac61065" width="640" alt="Performance 3"><br>
<img src="https://github.com/Alpha107/Fruit-Spoilage-Detection-System/assets/115240879/421a6115-5ebc-4df0-8002-9b9bc5bdf5d0" width="480" alt="Flowchart">
</details>

## Files

| File | Contents |
|---|---|
| [`Final-Code-for-Minor-Project.ipynb`](Final-Code-for-Minor-Project.ipynb) | Preprocessing, combined generator, training and evaluation |
| [`Gui_for_Minor_project.ipynb`](Gui_for_Minor_project.ipynb) | Tkinter + OpenCV app; runs two models and compares them |
| [`Project Report.md`](Project%20Report.md) | Aims, scope, block diagram and conclusion |

```bash
pip install tensorflow opencv-python pillow numpy scikit-learn seaborn tabulate
jupyter notebook Gui_for_Minor_project.ipynb
```

## Status & known issues

| Issue | Effect |
|---|---|
| No model weights in the repo (`.h5` / `.keras`) | The app can't run without retraining |
| Dataset not committed (`dataset/training_set`, `test_set`) | Training can't be reproduced as cloned |
| The training notebook's classes are **strawberry**, but the app's are **grape** | The notebook and the app are from different model versions |
| Input size varies: trained at 40×40, a later cell evaluates at 35×35, the app feeds 224×224 | Sizes must match the model actually loaded |
| The old README's F1 of 98 % can't follow from P 96.17 % and R 96.00 % (that gives ≈ 96.1 %) | F1 dropped until it's re-measured |
| The app opens `VideoCapture(2)` | Change it to `0` for a laptop's built-in camera |
| Surface-only vision | Internal rot can't be seen; the report suggests gas and IR sensors |

## Roadmap

- [ ] Commit the final model and one `classes.json`, used by both notebook and app
- [ ] Single input size end to end; re-measure F1
- [ ] Real-time video mode and more fruit types

<sub>Team: Aavash Adhikari · Abashesh Ranabhat · Krisham Rai · Sumnima Giri</sub>
