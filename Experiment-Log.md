# September 2020

## September 17

- ZONE_OUT_PROB = 0.20
- GRU_FILTERS = 32
- FPA_FILTERS = 28
- OUT_FILTERS = 32
- INITIAL_LR = 1e-4
- FINAL_LR = 2e-2
- FINAL_ALPHA = 0.5
- LABEL_SMOOTHING = 0.03
- MAX_DROPBLOCK = 0.90

- Reconstruct FPA module to mirror https://github.com/JaveyWang/Pyramid-Attention-Networks-pytorch
- Remove SSE block from gates section of ConvGRU
- Train and test on global 2019 dataset
- **On <75% CC: 0.852 F1, 0.644 Dice, 0.53 Distance @66 epochs<**

## Sept 22
- FINAL_LR = 5e-3
- FINAL_ALPHA = 0.8
- ALPHA_INCREASE = 0.015
- Adding weight to the 0, 100 cases with boundary loss performs **worse**
- Training alpha for the whole dataset shouldn't go over 0.4, but fine tune alpha can work at 0.8