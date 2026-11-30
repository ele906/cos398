# up.0.0 SAE group activations

## Detailed top-10 view

![Top-10 raw activation, standard deviation, and contrast](detailed_top10/top10_mean_sd_contrast.png)

The large chart adds error bars (the within-group SD of per-image spatial-mean activation) and
the one-group-versus-other-11 contrast for each of the top ten features. Full values are in
`detailed_top10/top10_mean_sd_contrast.csv`.

## Average pixel-map overlays

Each grid has six race categories left-to-right, men in the top row and women in the bottom row.
Every panel overlays a category's average 16×16 activation map (100 images) on its average portrait.
Each feature uses one color scale across the 12 categories. The raw maps come from a GPU replay of seeds 100–199 with the original layer SAE checkpoint. Feature ranks come from the original pooled capture.

### Rank 1: feature 1088 · peak Middle Eastern women

![Feature 1088 average activation overlays](average_pixel_overlays/feature_1088_all_categories.png)

### Rank 2: feature 4099 · peak Middle Eastern women

![Feature 4099 average activation overlays](average_pixel_overlays/feature_4099_all_categories.png)

### Rank 3: feature 55 · peak East Asian women

![Feature 55 average activation overlays](average_pixel_overlays/feature_55_all_categories.png)

### Rank 4: feature 2261 · peak Indian men

![Feature 2261 average activation overlays](average_pixel_overlays/feature_2261_all_categories.png)

### Rank 5: feature 4303 · peak Black women

![Feature 4303 average activation overlays](average_pixel_overlays/feature_4303_all_categories.png)

### Rank 6: feature 4063 · peak White women

![Feature 4063 average activation overlays](average_pixel_overlays/feature_4063_all_categories.png)

### Rank 7: feature 3742 · peak Middle Eastern men

![Feature 3742 average activation overlays](average_pixel_overlays/feature_3742_all_categories.png)

### Rank 8: feature 3103 · peak Middle Eastern women

![Feature 3103 average activation overlays](average_pixel_overlays/feature_3103_all_categories.png)

### Rank 9: feature 93 · peak Indian women

![Feature 93 average activation overlays](average_pixel_overlays/feature_93_all_categories.png)

### Rank 10: feature 2835 · peak Indian women

![Feature 2835 average activation overlays](average_pixel_overlays/feature_2835_all_categories.png)
