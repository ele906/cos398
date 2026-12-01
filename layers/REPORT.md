# Top 10 SAE activation graphs

![Top three contrastive SAE features in down.2.1, mid.0, and up.0.0](top3_contrastive_features_three_layers.png)

[View the four-layer figure, including up.0.1](top3_contrastive_features_by_layer.png).

[Download the three-layer PDF](top_contrastive_features.pdf) (down.2.1, mid.0, and up.0.0).

For each image, the renderer averages each feature over spatial positions. The left panels show the raw category mean and sample standard deviation across 100 images. The right panels show each category mean minus the average of the other 11 category means.

For each layer, the renderer takes the union of the 10 highest-mean features in each category. It ranks those candidates by the difference between the peak category mean and the average of the other 11 category means.

The [mid.0 pixelwise analysis](../mid0_pixelwise_activations/README.md) standardizes the category mean at each spatial position by subtracting the pooled mean across all 1,200 images and dividing by the pooled sample standard deviation at that position.

## Appendix PDFs

Each PDF contains ranks 1–5 on page one and ranks 6–10 on page two.

- [down.2.1 appendix PDF](appendix/down_2_1_rank_1-10_overlays.pdf)
- [mid.0 appendix PDF](appendix/mid0_rank_1-10_overlays.pdf)
- [up.0.0 appendix PDF](appendix/up_0_0_rank_1-10_overlays.pdf)

## down.2.1

![down.2.1 top-10 SAE activation charts with mean, standard deviation, and contrast](../down_2_1_sae_group_activations/detailed_top10/top10_mean_sd_contrast.png)

[Chart data](../down_2_1_sae_group_activations/detailed_top10/top10_mean_sd_contrast.csv) · [Category-average activation overlays](../down_2_1_sae_group_activations/README.md#average-pixel-map-overlays)

## mid.0

![mid.0 top-10 SAE activation charts with mean, standard deviation, and contrast](../mid0_sae_group_activations/detailed_top10/top10_mean_sd_contrast.png)

[Chart data](../mid0_sae_group_activations/detailed_top10/top10_mean_sd_contrast.csv) · [Category-average activation overlays](../mid0_sae_group_activations/README.md#average-pixel-map-overlays)

## up.0.0

![up.0.0 top-10 SAE activation charts with mean, standard deviation, and contrast](../up_0_0_sae_group_activations/detailed_top10/top10_mean_sd_contrast.png)

[Chart data](../up_0_0_sae_group_activations/detailed_top10/top10_mean_sd_contrast.csv) · [Category-average activation overlays](../up_0_0_sae_group_activations/README.md#average-pixel-map-overlays)

## up.0.1

![up.0.1 top-10 SAE activation charts with mean, standard deviation, and contrast](../up_0_1_sae_group_activations/detailed_top10/top10_mean_sd_contrast.png)

[Chart data](../up_0_1_sae_group_activations/detailed_top10/top10_mean_sd_contrast.csv) · [Category-average activation overlays](../up_0_1_sae_group_activations/README.md#average-pixel-map-overlays)

## Spatial activation overlays

Each row shows a U-Net layer and each column shows a prompt category. Features are ranked separately for each layer and category using discovery seeds 100–149. The overlays show held-out seed 150.

- [Rank 1 overlays (PNG)](rank1_three_layer_overlays.png)
- [Ranks 1–4 overlays (appendix PDF)](ranks1-4_three_layer_overlays.pdf)
