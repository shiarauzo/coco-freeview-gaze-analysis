# COCO-FreeView Gaze Analysis

This project explores human free viewing gaze trajectories in COCO-FreeView photographs. Ten people looked at natural scenes with no search task. The notebooks compare center bias, COCO object masks, Spectral Residual saliency and a V1 style Gabor model across fixation order and eccentricity. They also measure saccade amplitude, direction, fixation duration, return fixations and how well people predict each other.

The results are consistent with V1SH and CPD. They are not proof of those accounts.

## Pipeline

Six executed notebooks read the public COCO-FreeView fixations and the COCO 2017 object annotations.

```mermaid
flowchart LR
    FV["COCO-FreeView Fixations"]
    AN["COCO 2017 Annotations"]
    N1["01_explore_coco_freeview.ipynb"]
    N2["02_coco_objects_alignment.ipynb"]
    N3["03_saliency_vs_objects_auc.ipynb"]
    N4["04_gaze_trajectories_saccades.ipynb"]
    N5["05_v1_gabor_saliency.ipynb"]
    N6["06_human_ceiling_intersubject.ipynb"]
    FV --> N1
    AN --> N1
    N1 --> N2
    N2 --> N3
    N3 --> N4
    N3 --> N5
    N5 --> N6
```

| Notebook | File | What it does |
| --- | --- | --- |
| 1 | `01_explore_coco_freeview.ipynb` | Counts trials, images, subjects and fixations. Maps center bias and how eccentricity grows with fixation order. |
| 2 | `02_coco_objects_alignment.ipynb` | Puts fixations back on the original COCO photos and tests how often they land on object masks. |
| 3 | `03_saliency_vs_objects_auc.ipynb` | Scores center bias, Spectral Residual saliency and object maps with AUC-Judd and shuffled AUC. |
| 4 | `04_gaze_trajectories_saccades.ipynb` | Gaze trajectories, saccades, durations and return fixations. |
| 5 | `05_v1_gabor_saliency.ipynb` | V1 style Gabor and iso orientation suppression ablation on the same 250 images. |
| 6 | `06_human_ceiling_intersubject.ipynb` | Leave one subject out human ceiling and share of explainable gaze for each map. |

## Dataset and exploration

Notebook 1 reads the full COCO-FreeView gaze file.

| Quantity | Value |
| --- | --- |
| Trials | 43,048 |
| Unique images | 4,317 (3,714 train and 603 val) |
| Subjects | 10 |
| Total fixations | 665,005 |
| Fixations excluding initial fixation 0 | 621,957 |
| Share of fixations >= 1 in the central 1/9th of the 1680x1050 screen | 39.43% |
| Mean distance from center at fixation 1 | 228.06 px |
| Mean distance from center at fixation 8 | 330.15 px |

Gaze density peaks at screen center. Mean distance from center grows from 228.06 px at fixation 1 to 330.15 px at fixation 8.

![Fixation density on the 1680x1050 screen for fixations 1 and later](figures/01_fixation_heatmap.png)

## Object alignment

Notebook 2 maps every fixation back onto the original COCO photograph and tests whether it lands inside a COCO segmentation mask. These numbers use all 4,317 images.

| Quantity | Value |
| --- | --- |
| Fixations >= 1 inside the real image area | 99.923% |
| Fixations >= 1 in padding | 0.077% |
| Inside exact COCO segmentation masks | 50.42% |
| Area baseline | 32.90% (1.53x) |
| Center matched shuffled baseline | 40.33% (1.25x) |
| `person` annotations | 0% |

People look at objects more often than a uniform area baseline (1.53x) and more often than a shuffled baseline that keeps the center bias (1.25x). There are zero `person` annotations in this image set.

Top fixated categories by mask:

| Category | Share of mask fixations |
| --- | --- |
| `dining table` | 10.56% |
| `tv` | 7.64% |
| `bowl` | 6.51% |
| `laptop` | 6.41% |
| `pizza` | 5.41% |

![Share of fixations on COCO objects versus chance plus top categories by mask](figures/05_object_fixations_and_categories.png)

## Saliency versus objects versus center bias

Notebook 3 scores three maps as predictors of fixations on 250 sampled images (35,749 valid fixations >= 1). Values are the mean and 95% CI over images.

| Map | AUC-Judd | sAUC | Central sAUC | Peripheral sAUC |
| --- | --- | --- | --- | --- |
| Center bias | 0.769 [0.761, 0.776] | 0.502 [0.492, 0.511] | 0.497 | 0.504 |
| Saliency (Spectral Residual) | 0.696 [0.685, 0.707] | 0.636 [0.625, 0.647] | 0.589 | 0.657 (+0.069 [0.054, 0.084]) |
| Objects (blurred mask) | 0.653 [0.641, 0.666] | 0.569 [0.557, 0.581] | 0.570 | 0.574 (+0.004 [-0.013, +0.021]) |
| Objects (raw mask) | 0.583 [0.573, 0.593] | 0.547 [0.539, 0.555] |  |  |
| Saliency + Center | 0.793 [0.786, 0.799] | 0.565 [0.556, 0.575] |  |  |
| Objects + Center | 0.753 [0.744, 0.762] | 0.556 [0.546, 0.566] |  |  |

Early (fixations 1 to 3) versus Late (fixations 4 to 15) matched sAUC:

| Map | Early sAUC | Late sAUC | Difference |
| --- | --- | --- | --- |
| Saliency | 0.653 | 0.632 | +0.020 |
| Objects | 0.586 | 0.566 | +0.020 |

Center bias wins AUC-Judd because people look at the middle of the screen. After a shuffle that removes that bias, Spectral Residual saliency is the strongest map. Its peripheral sAUC is higher than its central sAUC. The object map does not show that split. That pattern is consistent with CPD. The extra value of bottom-up saliency beyond objects is consistent with V1SH.

![Example photographs with Spectral Residual saliency, object masks and center bias](figures/07_saliency_example_maps.png)

![AUC-Judd and sAUC for each map, including early versus late and central versus peripheral splits](figures/08_auc_comparison.png)

## Gaze trajectories, saccades, durations and return fixations

Notebook 4 measures how the eyes move between fixations. These numbers use all 43,048 trials, 4,317 images and 10 subjects. The last fixation of each trial is left out of the duration analyses.

| Quantity | Value |
| --- | --- |
| Initial saccade 0 to 1 mean amplitude | 224.3 px |
| Later saccades k >= 1 mean amplitude | 264.1 px (median 212.4 px) |
| Peripheral start (>= 250 px) versus central start (< 250 px) | 293.4 versus 217.6 px (+75.7 px, 10 of 10 subjects) |
| Horizontal / vertical / diagonal share | 44.6% / 15.8% / 39.6% (chance 25% / 25% / 50%, 10 of 10 subjects above chance) |
| Initial saccade left versus right | 24.5% versus 15.6% |
| Turning angle | U shaped: 30.1% forward (< 45 deg) and 31.4% reversal (> 135 deg) |
| Mean fixation duration | 254.4 ms |
| Duration on exact COCO object masks versus background | 258.9 versus 249.8 ms (+8.8 ms order adjusted, 10 of 10 subjects) |
| Object minus background in center / periphery | +12.2 ms / +7.1 ms |
| Central versus peripheral duration | Not robust (4 of 10 subjects positive, subject mean -4.0 ms) |
| Duration versus next saccade amplitude | Weakly positive Spearman rho 0.072 outgoing (no ambient/focal negative correlation) |
| Return within 60 px | 25.86% versus 15.22% random direction baseline (10 of 10 subjects) |
| Return within 100 px | 40.73% versus 27.95% random direction baseline (10 of 10 subjects) |
| Duration before reversal (> 135 deg) versus other saccades | 285.3 versus 245.8 ms (+37.8 ms order and amplitude adjusted, 10 of 10 subjects) |

The first jump is shorter than later ones. Later saccades that start in the periphery are longer than those that start near the center, in all 10 subjects. Directions are more horizontal than chance and the first saccade goes left more than right. Consecutive saccades tend to go forward or reverse rather than turn sideways. Fixations on objects last a little longer than fixations on background, in all 10 subjects and in both the center and the periphery. A central versus peripheral difference in duration does not hold across subjects. Duration and the next jump size are weakly positively related so this dataset does not show the classic ambient versus focal split. Viewers return to earlier places more often than a random direction baseline so there is no spatial sign that returns are suppressed. The fixation right before a reversal is longer, which matches the classic IOR timing result. That delay is also consistent with a second look at something unclear so it is not proof of inhibition of return.

![Saccade amplitude by order, saccade direction, turning angle and amplitude by starting zone](figures/09_saccade_amplitude_and_direction.png)

![Fixation duration by order, objects and zone, duration versus amplitude and return rates versus baselines](figures/10_duration_and_ior.png)

## V1 style Gabor saliency

Notebook 5 builds a simple V1 style saliency model with Gabor filters and iso orientation suppression. It uses the same 250 sampled images (35,749 valid fixations >= 1) as Notebook 3 and reproduces all Notebook 3 baselines exactly. Values are the mean and 95% CI over the 250 images.

| Map | Matched sAUC | Central | Peripheral | Diff |
| --- | --- | --- | --- | --- |
| Center bias | 0.502 [0.492, 0.511] | 0.497 | 0.504 | +0.007 |
| Objects (blurred) | 0.569 [0.558, 0.581] | 0.570 | 0.574 | +0.004 |
| Gabor Raw (z scored, max readout, no suppression) | 0.614 [0.603, 0.625] | 0.577 | 0.632 | +0.055 |
| V1 Orientation (Gabor with local iso orientation suppression, max readout) | 0.603 [0.592, 0.614] | 0.566 | 0.621 | +0.055 |
| V1 Orientation + Color (opponent R minus G and B minus Y channels, max readout) | 0.615 [0.603, 0.626] | 0.573 | 0.637 | +0.064 |
| Spectral Residual | 0.636 [0.625, 0.647] | 0.589 | 0.657 | +0.069 |

Simple feedforward iso orientation suppression with a max readout lowered matched sAUC by 0.011 (95% CI -0.014 to -0.008). It was better on only 28% of images. The same drop appeared across surround and eps variants. Adding opponent color channels improved matched sAUC by +0.012 ([+0.008, +0.016], 60% of images). Changing the readout from max to sum with suppression reached 0.628 ([0.617, 0.638], +0.013 above Gabor Raw). All low level maps predict peripheral fixations better than central fixations (+0.055 to +0.069), consistent with CPD, while objects and center bias do not. Testing a recurrent V1 model (Li 2002) on natural scenes and pop out stimuli is the natural next step.

![Example photographs with Gabor Raw, V1 Orientation, V1 Orientation + Color and Spectral Residual maps](figures/11_v1_gabor_example_maps.png)

![Matched sAUC for V1 style maps versus Spectral Residual, objects and center bias](figures/12_v1_vs_spectral_sauc.png)

## Human ceiling and share of explainable gaze

Notebook 6 asks how well people predict each other on the same 250 images as Notebooks 3 and 5 (35,749 valid fixations >= 1). For each held out subject the other 9 subjects' fixations are blurred into a Gaussian map and scored with matched sAUC. The best bandwidth is 0.03 of the longer image side. Chance is 0.50. The table reports sAUC and % of the human ceiling above chance (0.50) overall, in the center and in the periphery.

| Map | sAUC | Overall | Central | Peripheral |
| --- | --- | --- | --- | --- |
| Center (Gaussian) | 0.502 | 1% | -1% | 1% |
| Objects (COCO masks) | 0.569 | 29% | 36% | 26% |
| V1 Orientation (max) | 0.603 | 43% | 34% | 43% |
| Gabor Raw | 0.614 | 48% | 40% | 47% |
| V1 Orientation + Color (max) | 0.615 | 48% | 38% | 49% |
| V1 Orientation (sum) | 0.628 | 53% | 42% | 54% |
| Spectral Residual | 0.636 | 57% | 46% | 56% |
| Human ceiling (9 subjects predicting the 10th, sigma = 0.03 * max side) | 0.740 [0.732, 0.748] | 100% |  |  |

On all 4,317 images the same leave one subject out measure is 0.742 [0.739, 0.744]. Early fixations (1 to 3) reach 0.787 and late fixations (4 to 15) reach 0.731. Central fixations reach 0.693 and peripheral fixations reach 0.781. A rough asymptotic 1/k estimate with more subjects is about 0.754 so the 9 subject value is a lower bound.

Low level maps explain roughly 50 to 57% of the 9 subject ceiling. Spectral Residual reaches 57% and V1 Orientation (sum) reaches 53%. A large part of what people share is still open.

Objects and bottom up saliency split the other way in the center versus the periphery. Objects reach 36% of the central ceiling and 26% of the peripheral one. Spectral Residual reaches 46% in the center and 56% in the periphery.

People agree more on early fixations (0.787 versus 0.731) and on simpler scenes. Photos with more COCO objects have lower agreement (rank correlation -0.28).

![Matched sAUC ladder of each map against the human ceiling with bandwidth and subject count checks](figures/13_human_ceiling_and_models.png)

![Per subject leave one out sAUC, per photo agreement and high versus low agreement examples](figures/14_intersubject_variability.png)

Other figures in `figures/` cover eccentricity by order, trial and duration stats, the alignment check and object rate by fixation order.

## How to reproduce

1. Create a Python environment and install the packages in `requirements.txt`.
2. Download the COCO-FreeView fixation file from the [COCO-FreeView page](https://sites.google.com/view/cocosearch/coco-freeview) and place `COCOFreeView_fixations_trainval.json` in `data/`.
3. Download the COCO 2017 annotations and place `instances_train2017.json` and `instances_val2017.json` in `data/annotations/`.
4. Run the notebooks in order from the repository root so the relative paths to `data/` and `figures/` stay valid.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

The notebooks in this repository already contain their outputs. The `data/` folder is not committed.

COCO-FreeView is from Chen et al. (2022) CVPRW. The photographs and object masks are from COCO 2017.

## Limitations and next steps

Notebooks 3, 5 and 6 use a 250 image sample rather than the full 4,317 images. Notebook 6 does repeat the overall human ceiling on all 4,317 images and the sample matches. The object maps are binary COCO masks without background labels. The V1 model in Notebook 5 is a simple feedforward Gabor bank with local iso orientation suppression, not the recurrent V1 circuit of Li (2002). Testing that recurrent model on natural scenes and pop out stimuli is the natural next step.

The human ceiling with 9 other subjects is a lower bound (rough 1/k fit about 0.754). Percent of ceiling is a ratio so it is less stable when the ceiling is low.

Notebook 4 reports saccade size in screen pixels because the dataset does not give degrees of visual angle. Longer fixations before reversals match a classic IOR timing result but they are not proof of inhibition of return.
