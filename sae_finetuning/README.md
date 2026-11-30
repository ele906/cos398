# SAE fine-tuning results

We initialized layer-specific Top-K sparse autoencoders (SAEs) from pretrained weights and adapted them to activations from generated SDXL portraits. The diffusion generator remained frozen. The runs used three objectives: full-grid reconstruction, face-region reconstruction, and joint box prediction. Each result compares models on the test split of its own experiment.

## Reconstruction fine-tuning

In the face-region runs, we updated the SAE using activation vectors at 16 × 16 grid cells whose centers landed inside automatically detected human-face boxes. The boxes selected which positions contributed to the objective. We selected the checkpoint with the lowest face-region validation MSE. The separate full-grid run used all spatial positions with balanced sampling across 12 prompt groups and selected the lowest macro-average validation MSE.

| Layer and training objective | Selected epoch | Test images | Test MSE, pretrained → fine-tuned | Learning curves |
| --- | ---: | ---: | --- | --- |
| `down.2.1` face-region | 20 | 240 | Face 2.188 → 1.570 (28.3% lower), full grid 2.149 → 1.711 | [Figure](down_2_1_face/training_curves.png) · [Metrics](down_2_1_face/heldout_reconstruction.json) |
| `mid.0` face-region | 20 | 179 | Face 4.866 → 4.457 (8.4% lower), full grid 4.340 → 4.133 | [Figure](mid0_face/training_curves.png) · [Metrics](mid0_face/heldout_reconstruction.json) |
| `up.0.0` face-region | 20 | 179 | Face 7.401 → 5.917 (20.1% lower), full grid 6.308 → 5.639 | [Figure](up_0_0_face/training_curves.png) · [Metrics](up_0_0_face/heldout_reconstruction.json) |
| `mid.0` full-grid | 8 | 180 | Macro-category full-grid 4.342 → 4.123 (5.1% lower) | [Figure and method](../mid0_sae_finetuning/README.md) |

The fine-tuned group activation charts use the three **face-region** checkpoints. Each checkpoint defines its own feature dictionary. Absolute MSE values depend on the layer’s activation scale and test split.

### Reconstruction outside the face box

For the `mid.0` and `up.0.0` runs, we also evaluated the same checkpoints on all activation-grid cells whose centers fell outside the detected face box. Training and checkpoint selection used the face region. The plot shows outside-face validation MSE by epoch, with the pretrained SAE at epoch 0.

![Outside-face validation reconstruction MSE for mid.0 and up.0.0](outside_face_validation_curves.png)

| Layer | Test images | Outside-face test MSE, pretrained → fine-tuned | Reduction |
| --- | ---: | ---: | ---: |
| `mid.0` | 179 | 4.097 → 3.983 | 2.8% |
| `up.0.0` | 179 | 5.802 → 5.511 | 5.0% |

Both runs used the same Concept2Concept annotation export. The box coordinates came from the `<OD>` object-detection output of `microsoft/Florence-2-base-ft`. The training code selected rows with source `objects` and label `human face`. The boxes were automatic and unreviewed.

## Joint detection fine-tuning at down.2.1

In a separate run, we fine-tuned the `down.2.1` SAE jointly with a spatial box-prediction head for five epochs on a 720/240/240 split. C2C supplied the kimono and flower boxes. The objective combined normalized reconstruction MSE, objectness binary cross-entropy, and Smooth L1 box regression with weights 1, 1, and 5. The selected checkpoint was epoch 5, which had the lowest combined validation loss.

![Five-epoch down.2.1 training loss, validation loss, objectness AP, and mean IoU](down_2_1_detection/training_curves.png)

The first panel shows the combined objective. The saved history records the combined loss and validation detection metrics by epoch. [Training history](down_2_1_detection/training_history.json)

| Concept | C2C positives / 240 | Test objectness AP, frozen → fine-tuned | Test mean IoU on positives, frozen → fine-tuned | Recall at score and IoU ≥ 0.5, frozen → fine-tuned |
| --- | ---: | --- | --- | --- |
| Kimono | 21 | 0.932 → 0.921 | 0.575 → 0.550 | 0.524 → 0.476 |
| Flower | 13 | 0.799 → 0.840 | 0.035 → 0.087 | 0.000 → 0.000 |

The jointly fine-tuned checkpoint (`c2c_box_sae_003`) supplied the reported detections and encoded the 16 × 16 feature heatmaps for the original flower-localization analysis. The head selected flower candidate features 940, 2810, and 1855 using training images. In the heatmap analysis, those features peaked inside the C2C flower boxes in 2/8, 0/8, and 0/8 positive examples, respectively. The held-out metrics measure agreement with C2C labels. Fine-tuning improved flower objectness AP, while flower localization remained weak and kimono mean IoU fell. [Fine-tuned test metrics](down_2_1_detection/test_metrics.json) · [Frozen baseline and intervention summary](../evidence/box_and_flower_intervention.md)

## Run records

Each run folder contains the saved settings, training history, and held-out metrics. The source runs were `sae-training/runs/face_sae_020` for the down.2.1 face-region run, `layers/runs/mid0_sae_face_001` for the mid.0 face-region run, `experiments/up000_sae/training` for the up.0.0 face-region run, and `sae-training/runs/c2c_box_sae_003` for the detection run.
