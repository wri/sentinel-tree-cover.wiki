# September 2020

## September 17

- GRU_FILTERS: 32
- Learning rate from 1e-4 to 2e-2
- Alpha 0.5, smooth 0.03, drop block 0.90
- Reconstruct FPA module to mirror https://github.com/JaveyWang/Pyramid-Attention-Networks-pytorch
- Remove SSE block from gates section of ConvGRU
- Train and test on global 2019 dataset
- **On <75% CC: 0.852 F1, 0.644 Dice, 0.53 Distance @66 epochs<**

## Sept 22
- FINAL_LR = 5e-3
- FINAL_ALPHA = 0.8
- ALPHA_INCREASE = 0.015
- Adding weight to the 0, 100 cases with boundary loss performs **worse**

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

## Sept 28
- 5e-5 to 5e-3 is the best learning rate, good after 100 epochs on all data
- Boundary loss of 0.33 is too little (in combo with 1.5 BCE weight)
- Effective number of samples on all data should be ~1.1, 1.5 is definitely too high (too bright of predictions)
- Reducing the weight of 1 loss pixels in boundary loss to 0.33 - 0.66 is too dramatic (no distinction between borders..) - retesting with 0.66 - 0.8. 

## Sept 29
- Redoing just the LAC models at 1.0 BCE, 0.5 alpha, fixed boundary loss....
- Will also redo the global model...
- It also generally seems that the locally weighted boundary loss is worse than the original, region sums, weighting

## November 10
- Keep drop block at 0.9
- Swap FPA for a conventional 16 - 8 - 4 - 8 - 16 UNet
- Mask BCE seems to be better than combining BCE and boundary loss
- **12 time steps &#8593;** compared to 24
- 1.67 BCE loss is the best BCE loss for the global data
- Hyper parameters to tune: zone out (0.0, 0.1, 0.2, 0.3), depth (1, 2, 3), width (32, 64, 128), label smoothing (0, 0.025, 0.05, 0.10), bce masking (0, 0.25, 0.33, 0.5, 0.75, 1), lambda (100, 200, 400, 800), time steps (12, 24) = 7000 models, so do 10% = 700


## December 22
- **Layer norm &#8593;**
- **Zoneout + Layer norm &#8593;** 
- **Zoneout of 0.2 &#8593;** compared to 0.1, 0.5
- **Dropblock size 4** &#8593; size 3 
- **Input size 24 &#8593;** than 16
- Current model is a UNET with 24 - 12 - 6 - 4 - 8 - 16 - 14
- **Conv relu BN &#8593;** than Conv BN relu
- SSE Block in GRU makes training unstable, but +1 percent accuracy
- **BCE + Boundary &#8593;** no boundary
- Alpha above 0.5 is worse
- **Upsample, ConvBlock, Concat, ConvBlock** is better than Up, Concat, Conv Conv
- **5e-5 Adam** is best
- 5e-5 to 1e-4 SGDM is best for finetuning

Future tuning needs:
- Zoneout (0.15, 0.2, 0.25)
- Final alpha (0.1, 0.2, 0.3, 0.4, 0.5)
- Label smoothing vs no label smoothing (0., 0.03, 0.05, 0.10)
- Lambda for Whittaker smoother (0, 50, 100, 200, 400, 800)

## December 28
- **Batch size 32 &#8593;** batch size 20, more stable training
- **Dropblock at 0.95** or 0.975 is best (?)
- **No DropBlock in decoder**
- **Swish activation &#8593;** than relu
- **Group norm in convGRU &#8593;** than layer norm
- **Group norm in first 2 encoder blocks&#8593;** than batch renorm everywhere

## December 30
- **Adabound 1e-3 to 1e-1 &#8593;, reduce LR by 5 at 50 epochs** than Adam 5e-5
- Retrying GN-everywhere, vanilla GRU in early January