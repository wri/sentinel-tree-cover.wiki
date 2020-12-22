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

## Sept 23
- 2e-5 to 2e-3 underfits @250 epochs
- 6e-5 to 6e-3 seems better
- Swap boundary loss for *per-image* lovasz softmax, use mask to utilize BCE for samples <5% tree cover
- Reduce loss importance of BCE at boundaries to reduce overfitting
- Increase drop block to 0.75

## Sept 25
- per-image lovasz softmax and BCE alone do not produce good segmentation maps
- it seems that boundary loss is required to produce good segmentation maps
- 6e-5 to 6e-3 finishes training at 125 epochs
- increase alpha from 0 to 0.5, with the importance of BL (as opposed to LVS), increasing over time, and BCE decreasing
- the boundary loss cannot be edited because `tf.py_func` is not able to be serialized
- He normal is better than he uniform
- Sometimes the network needs to be re-initialized, because it can start with a really bad initialization. Check predictions on a test set after the first epoch. If they are near-uniform, reinitialize the network.
- Testing out a simple network choice -- **6e-5 to 6e-3, BCE + boundary loss, 1.2 weight, 0.4 alpha, 200 epochs**

## Sept 28
- 5e-5 to 5e-3 is the best learning rate, good after 100 epochs on all data
- Boundary loss of 0.33 is too little (in combo with 1.5 BCE weight)
- Effective number of samples on all data should be ~1.1, 1.5 is definitely too high (too bright of predictions)
- Reducing the weight of 1 loss pixels in boundary loss to 0.33 - 0.66 is too dramatic (no distinction between borders..) - retesting with 0.66 - 0.8. 
- Fine tuning with-out boundary loss results in too bright of predictions
- **models from sept 22 to sept 29 had foreground only samples with positive boundary loss**

## Sept 29
- Redoing just the LAC models at 1.0 BCE, 0.5 alpha, fixed boundary loss....
- Will also redo the global model...
- It also generally seems that the locally weighted boundary loss is worse than the original, region sums, weighting

## October 2
- ZONE_OUT_PROB = 0.20
- INITIAL_LR = 6e-5
- FINAL_LR = 6e-3
- FINAL_ALPHA = 0.33
- LABEL_SMOOTHING = 0.03
- MAX_DROPBLOCK = 0.80
- BCE_WEIGHT: 1.75
- 100 epochs BCE, 100 epochs Lovasz

## November 10
- Keep drop block at 0.9
- Swap FPA for a conventional 16 - 8 - 4 - 8 - 16 UNet
- Mask BCE seems to be better than combining BCE and boundary loss
- 12 time steps seems to be just as good as 24
- 1.67 BCE loss is the best BCE loss for the global data
- Hyper parameters to tune: zone out (0.0, 0.1, 0.2, 0.3), depth (1, 2, 3), width (32, 64, 128), label smoothing (0, 0.025, 0.05, 0.10), bce masking (0, 0.25, 0.33, 0.5, 0.75, 1), lambda (100, 200, 400, 800), time steps (12, 24) = 7000 models, so do 10% = 700


## December 22
- Layer norm performs better than no layer norm in ConvGRU
- Zoneout + Layer norm performs better than just Layer norm
- Zoneout of 0.2 is better than 0.5
- Dropblock size 4 performs better than drop block size 3
- Input image size of 24 performs better than input image size of 16
- Current model is a UNET with 24 - 12 - 6 - 4 - 8 - 16 - 14
- Conv relu BN is better than Conv BN relu
- No SSE block in GRU gives a smoother learning curve, unclear about effect on overall performance


Future tuning needs:
- Zoneout (0, 0.1, 0.2, 0.3)
- SSE vs no SSE (2)
- BCE vs boundary + BCE (2)
- Final alpha (0.1, 0.2, 0.3, 0.4, 0.5)
- Label smoothing vs no label smoothing (0., 0.03, 0.05, 0.10)
- Lambda for Whittaker smoother (0, 50, 100, 200, 400, 800)