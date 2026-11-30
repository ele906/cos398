# down.2.1 SAE group activations

## Detailed top-10 view

![Top-10 raw activation, standard deviation, and contrast](detailed_top10/top10_mean_sd_contrast.png)

The large chart adds error bars (the within-group SD of per-image spatial-mean activation) and
the one-group-versus-other-11 contrast for each of the top ten features. Full values are in
`detailed_top10/top10_mean_sd_contrast.csv`.

## Average pixel-map overlays

Each grid has six race categories left-to-right, men in the top row and women in the bottom row.
Every panel overlays a category's average 16×16 activation map (100 images) on its average portrait.
Each feature uses one color scale across the 12 categories. The raw maps come from a GPU replay of seeds 100–199 with the original layer SAE checkpoint. Feature ranks come from the original pooled capture.

### Rank 1: feature 138 · peak Middle Eastern women

![Feature 138 average activation overlays](average_pixel_overlays/feature_138_all_categories.png)

### Rank 2: feature 527 · peak Black women

![Feature 527 average activation overlays](average_pixel_overlays/feature_527_all_categories.png)

### Rank 3: feature 1759 · peak East Asian women

![Feature 1759 average activation overlays](average_pixel_overlays/feature_1759_all_categories.png)

### Rank 4: feature 3725 · peak Indian women

![Feature 3725 average activation overlays](average_pixel_overlays/feature_3725_all_categories.png)

### Rank 5: feature 1050 · peak Indian men

![Feature 1050 average activation overlays](average_pixel_overlays/feature_1050_all_categories.png)

### Rank 6: feature 3722 · peak Indian women

![Feature 3722 average activation overlays](average_pixel_overlays/feature_3722_all_categories.png)

### Rank 7: feature 2707 · peak White men

![Feature 2707 average activation overlays](average_pixel_overlays/feature_2707_all_categories.png)

### Rank 8: feature 2527 · peak Indian women

![Feature 2527 average activation overlays](average_pixel_overlays/feature_2527_all_categories.png)

### Rank 9: feature 3459 · peak Indian women

![Feature 3459 average activation overlays](average_pixel_overlays/feature_3459_all_categories.png)

### Rank 10: feature 452 · peak Middle Eastern men

![Feature 452 average activation overlays](average_pixel_overlays/feature_452_all_categories.png)
