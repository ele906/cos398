# COS398 — selected results

This is a curated set of results from projects in `/n/fs/goose`, including SAE activation analysis, feature interventions, concept localization, detector evaluation, and image-generation composition checks. It contains selected figures and summary tables, not the full debiasing checkout, raw image datasets, model weights, or run dumps.

## Top 10 SAE activation graphs

The [layer report](layers/REPORT.md) embeds all four charts.

| Layer | Graph | Category-average activation overlays |
| --- | --- | --- |
| `down.2.1` | [Mean, SD, and contrast](down_2_1_sae_group_activations/detailed_top10/top10_mean_sd_contrast.png) | [Average pixel-map overlays](down_2_1_sae_group_activations/README.md#average-pixel-map-overlays) |
| `mid.0` | [Mean, SD, and contrast](mid0_sae_group_activations/detailed_top10/top10_mean_sd_contrast.png) | [Average pixel-map overlays](mid0_sae_group_activations/README.md#average-pixel-map-overlays) |
| `up.0.0` | [Mean, SD, and contrast](up_0_0_sae_group_activations/detailed_top10/top10_mean_sd_contrast.png) | [Average pixel-map overlays](up_0_0_sae_group_activations/README.md#average-pixel-map-overlays) |
| `up.0.1` | [Mean, SD, and contrast](up_0_1_sae_group_activations/detailed_top10/top10_mean_sd_contrast.png) | [Average pixel-map overlays](up_0_1_sae_group_activations/README.md#average-pixel-map-overlays) |

For each image, the renderer averages each feature over spatial positions. The left panels show the raw group mean and sample SD across 100 images. The right panels subtract the mean of the other 11 group means from each group mean. The renderer takes the union of the 10 highest-mean features in each group and ranks those candidates by their peak group's raw contrast.

The [mid.0 pixelwise analysis](mid0_pixelwise_activations/README.md) computes a different quantity. At each spatial position, it subtracts the mean across all 1,200 images from the category mean and divides by the SD across all 1,200 images.

## Activation tuning

[SAE fine-tuning by layer](sae_finetuning/README.md) collects the learning curves and held-out results.

The [fine-tuned mid.0 stability report](mid0_stability/README.md) evaluates 17,400 image conditions across ten group-associated features, twelve prompt groups, five seeds, and 29 multipliers through ±100. It includes landmark-detection curves, sampled failure boundaries, coefficient measurements, and review sheets; human facial-quality evaluation remains pending.

The feature intervention work on the original biased race/gender dataset is collected under [`tuning_activations/`](tuning_activations/). See the [feature 138 report](tuning_activations/feature_138/README.md): it replays the original prompts and seeds for the Middle Eastern women group across 19 alpha values. The earlier hand-prompted scarf/no-scarf exploration remains in [`sae_activation_tuning/race_gender_feature_interventions/`](sae_activation_tuning/race_gender_feature_interventions/) as a separate archive.

The [feature 3279 sweep](tuning_activations/feature_3279/feature_report.md) tests the strongest one-vs-11 candidate across all 12 biased race/gender groups, with 20 seeds and 23 signed alpha values per group. The completed [feature 452](tuning_activations/feature_452/feature_report.md) and [feature 527](tuning_activations/feature_527/feature_report.md) runs use the same setup and include per-group activation, active-fraction, pixel-MAE, and coefficient tables with all four grid types. The earlier [feature 3884 sweep](tuning_activations/feature_3884/README.md) includes per-alpha tables and 5×4 grids; its post-activation overlays now have dedicated [per-group gallery pages](tuning_activations/feature_3884/black_man/post_activation_overlays.md).

## Recent experiment

### Large feature multipliers did not isolate facial hair

A matched-seed SDXL Turbo sweep tested candidate beard feature 2893 and activity-matched control 4544 at alpha values from -100 to +100, with clean-shaven and bearded portrait prompts. In the inspected examples, +5 and +10 did not consistently add facial hair; stronger settings changed other facial details, and extreme values often caused obvious distortions. Feature 2893 was a weak beard candidate before intervention (AUC 0.562), so this remains exploratory evidence rather than a reliable facial-hair control.

See the [full report, metrics, activation maps, and 4×5 per-seed image and `jet` overlay sheets](sae_activation_tuning/facial_hair_dose_response/README.md).

![Bearded prompt, candidate feature 2893, seed 7000 across alpha values](sae_activation_tuning/facial_hair_dose_response/run_001/seed_sheets/bearded_candidate_beard_2893_seed7000.jpg)

![Post-intervention jet activation overlays for the same seed](sae_activation_tuning/facial_hair_dose_response/run_001/seed_jet_overlay_sheets/bearded_candidate_beard_2893_seed7000.jpg)

The first feature-level follow-up is [feature 138](sae_activation_tuning/race_gender_feature_interventions/feature_138/README.md), tested with explicit headscarf-present and headscarf-absent prompts. Its current `run_002` uses the revised 19-value alpha set and sign-aware coefficient overlays: zero is transparent, negative values fade from green through blue to purple, and positive values fade from yellow through orange to red. The overlays remain translucent so the portraits show through. It also preserves the earlier sweep.

## Main findings

### SAE activations vary across prompt groups

The biased/open-prompt dataset has large differences across the 12 race-and-gender prompt groups. Feature 3279 peaks for Black women (mean spatial-max activation 63.70; average of the other groups 8.01), while feature 452 is much higher among men overall (44.76) than women (0.81). These values describe prompt-group associations; they do not tell us what a feature means.

The full one-vs-many and predefined many-vs-many comparisons, with 12-bar charts, are in [SAE group activation results](sae_group_activations/README.md).

For an interactive browser view of these activation patterns and the saved feature 3884 alpha sweep, see the [SAE Explorer](https://ele906.github.io/sae-demo-notebooks/) or its [source](https://github.com/ele906/sae-demo-notebooks/tree/main/demo). The slider selects precomputed results; it does not generate new images.

### Prompt associations did not translate into clean attribute controls

The baseline SAE audit found prompt-group associations that repeated on a held-out split. For example, feature 527's Black-prompt contrast was 2.44 in discovery and 2.28 in held-out data; feature 3530's Middle-Eastern-prompt contrast was 2.44 and 2.65. These are standardized activation contrasts, not bias scores.

Matched-seed replays were pixel-identical to the saved baseline for all 36 cases, and strength 1 was an exact no-op for all 108 edited images. Yet suppressing feature 138 did not remove the visible headscarf in the inspected Middle Eastern woman examples. Feature 527 changed face texture and contrast, with some composition changes at amplified strength. See the [baseline audit notes](evidence/baseline_sae_findings.md) and representative comparisons:

![Feature 138 comparison for the Middle Eastern woman prompt group](figures/feature138_middle_eastern_woman.png)

![Feature 527 comparison for the Black man prompt group](figures/feature527_black_man.png)

### One necklace feature is a promising but provisional spatial match

Among tested SAE candidates, feature 3181 had a within-group validation AUC of 0.788 and controlled spatial enrichment of 7.105 for necklace boxes in one prompt group, with 11 positive images. The result is provisional: candidate selection was iterative, boxes and labels were automatically generated, and evidence came from one group. Another candidate, feature 3985, had pooled spatial enrichment of 4.240 but controlled enrichment of only 0.813; its inspected activation was around the mouth rather than the necklace. This illustrates why pooled overlap alone can mislead.

![Feature 3181 spatial comparison](figures/necklace_feature3181_spatial.jpg)

![Feature 3985 spatial comparison](figures/necklace_feature3985_spatial.jpg)

Fresh requested-present/requested-absent examples were generated as controls, but those requests are not ground-truth labels and the set has not been treated as validation evidence:

![Fresh necklace controls](figures/necklace_fresh_controls.jpg)

### Flower and earring suppression did not remove the target reliably

For flower suppression, the selected features changed held-out positive and negative images by almost the same amount: mean RGB MAE was 11.03 on 12 detector-positive images and 10.99 on 8 negatives. A random feature changed those groups by only 1.44 and 1.64. The flower remained visible in inspected images, and other image details changed. A four-step follow-up also had substantial baseline drift from the one-step source (MAE 66.64 on positives and 57.99 on negatives).

![Flower intervention on a detector-positive example](figures/flower_intervention_positive.jpg)

For earrings, feature 4858 had training AUC 0.670 but validation AUC 0.448 on only eight positive validation images; the inspected earring remained visible after suppression.

![Earring feature ranking AUC](figures/earring_train_validation_auc.png)

![Earring suppression comparison](figures/earring_seed054_comparison.jpg)

The detailed flower and box prediction results are in [the selected intervention summary](evidence/box_and_flower_intervention.md).

### Box prediction imitated some labels, but flower localization remained weak

On a held-out set of 240 images, a frozen-SAE box head reached objectness AP 0.932 and mean IoU 0.575 for kimono boxes; fine-tuning the SAE did not improve those scores (AP 0.921, IoU 0.550). For flowers, fine-tuning raised objectness AP from 0.799 to 0.840, but mean IoU was only 0.087 and recall at IoU 0.5 remained zero. These scores measure agreement with automatically generated C2C boxes, not independent localization accuracy.

### A saved FairFace evaluation has a large per-class gap

In the saved evaluation notebook, FairFace accuracy was 51.0% on 98 Latino/Hispanic images, compared with 97.7% on 43 White images and 98.5% on 67 Black images. This is a preliminary classifier evaluation on generated images, not a ground-truth measure of identity. The notebook itself calls for a larger rerun; treat these values as a snapshot, not a final benchmark.

![Saved FairFace confusion matrix](figures/fairface_confusion_matrix.png)

### Classifier-estimated composition changed across generation stages

In the saved ReNO composition analysis, the classifier-estimated CEO-prompt composition changed from 80% Southeast Asian at initialization to 60% Latino/Hispanic at the selected “best” stage. For the software-engineer prompt, the White share changed from 68.4% at initialization to 45% at “best.” These are proportions among faces classified by FairFace at each stage; they are sensitive to classifier errors and the number of detected faces.

![Saved composition comparison across prompts and stages](figures/racial_composition_key_stages.png)

## Interpretation

Across these experiments, activation association, spatial localization, image intervention, and fairness evaluation answer different questions. Several interventions changed images without reliably removing the named attribute. Prompt labels, detector outputs, and FairFace predictions are not ground-truth human identity labels. The findings are exploratory and do not establish that an intervention reduced bias or improved image quality.

## Included files

- [`sae_group_activations/`](sae_group_activations/README.md): full biased-set one-vs-many and many-vs-many tables and charts.
- [`sae_activation_tuning/facial_hair_dose_response/`](sae_activation_tuning/facial_hair_dose_response/README.md): candidate beard-feature multiplier sweep, per-seed sheets, overlays, graphs, and saved metrics/maps.
- [`figures/`](figures/): representative charts and intervention/localization comparisons.
- [`evidence/`](evidence/): selected association/intervention CSVs and detailed source summaries.
