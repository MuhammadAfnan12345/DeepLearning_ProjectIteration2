Project Overview

Reproduces the frozen-backbone transfer learning approach on chest X-ray images for pneumonia detection.

Evaluates five backbones: ResNet50, ResNeXt50_32x4d, ResNet18, MobileNet_v2, and ShuffleNet v2.

Only the classifier head is trained in the frozen-backbone experiments.

Implements careful preprocessing, seed fixation, and epoch-level metric aggregation.

Highlights key diagnostic observations, including metric inversion issues and optimizer parameter wiring problems.


Datasets:

Pneumonia Dataset (KAGGLE)