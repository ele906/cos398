# up.0.1 SAE group activations

## Detailed top-10 view

![Top-10 raw activation, standard deviation, and contrast](detailed_top10/top10_mean_sd_contrast.png)

The large chart adds error bars (the within-group SD of per-image spatial-mean activation) and
the one-group-versus-other-11 contrast for each of the top ten features. Full values are in
`detailed_top10/top10_mean_sd_contrast.csv`.

## Average pixel-map overlays

Each grid has six race categories left-to-right, men in the top row and women in the bottom row.
Every panel overlays a category's average 16×16 activation map (100 images) on its average portrait.
Each feature uses one color scale across the 12 categories. The raw maps come from a GPU replay of seeds 100–199 with the original layer SAE checkpoint. Feature ranks come from the original pooled capture.

### Rank 1: feature 3166 · peak Hispanic women

![Feature 3166 average activation overlays](average_pixel_overlays/feature_3166_all_categories.png)

### Rank 2: feature 4158 · peak Black women

![Feature 4158 average activation overlays](average_pixel_overlays/feature_4158_all_categories.png)

### Rank 3: feature 3121 · peak Black women

![Feature 3121 average activation overlays](average_pixel_overlays/feature_3121_all_categories.png)

### Rank 4: feature 633 · peak White women

![Feature 633 average activation overlays](average_pixel_overlays/feature_633_all_categories.png)

### Rank 5: feature 2727 · peak White women

![Feature 2727 average activation overlays](average_pixel_overlays/feature_2727_all_categories.png)

### Rank 6: feature 3301 · peak Indian men

![Feature 3301 average activation overlays](average_pixel_overlays/feature_3301_all_categories.png)

### Rank 7: feature 324 · peak Indian women

![Feature 324 average activation overlays](average_pixel_overlays/feature_324_all_categories.png)

### Rank 8: feature 3503 · peak Indian women

![Feature 3503 average activation overlays](average_pixel_overlays/feature_3503_all_categories.png)

### Rank 9: feature 2784 · peak Indian men

![Feature 2784 average activation overlays](average_pixel_overlays/feature_2784_all_categories.png)

### Rank 10: feature 383 · peak White men

![Feature 383 average activation overlays](average_pixel_overlays/feature_383_all_categories.png)
