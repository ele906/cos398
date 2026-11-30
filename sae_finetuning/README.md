# SAE fine-tuning

Each SAE was fine-tuned on grid cells inside automatic Concept2Concept face boxes from Florence-2 object detection. Held-out reconstruction MSE is reported separately for cells inside and outside the box. Each pair shows pretrained → fine-tuned MSE.

| Layer | Test images | Inside face box | Outside face box | Learning curves |
| --- | ---: | ---: | ---: | --- |
| `down.2.1` | 240 | 2.188 → 1.570 | 2.133 → 1.769 | [Graph](down_2_1_face/training_curves.png) |
| `mid.0` | 179 | 4.866 → 4.457 | 4.097 → 3.983 | [Graph](mid0_face/training_curves.png) |
| `up.0.0` | 179 | 7.401 → 5.917 | 5.802 → 5.511 | [Graph](up_0_0_face/training_curves.png) |
