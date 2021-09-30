## Background
The trees in mosaic landscapes data maps tree extent at the ten-meter scale and enables accurate monitoring of trees in urban areas, agricultural lands, and in open canopy and dry forest ecosystems. Each pixel demarcates the presence of one or more trees with canopy diameters of larger than 3 meters. This dataset provides complementary monitoring data for mosaic and non-forested ecosystems when utilized with the [Hansen et al. (2013)](https://science.sciencemag.org/content/342/6160/850) data.

***

## Data Extent
Data is processed and available for regions that have mosaic or heterogeneous tree distribution. Specifically, the processing extent is defined as regions (6 x 6 km tiles) where a minimum amount of the land cover is not (homogenous) forest, barren ice, shrubland, or grassland based on the [ESA 2015 CCI land cover product](http://maps.elie.ucl.ac.be/CCI/viewer/download.php). This includes the following land cover classes in the ESA product, with the minimum threshold for inclusion: 
* Cropland rainfed: 5%
* Cropland irrigated: 5%
* Mosaic cropland: 35%
* Mosaic natural vegetation: 35%
* Mosaic tree and shrub: 35%
* Mosaic herbaceous cover: 35%
* Sparse vegetation: 35%
* Urban: 5%
* Any combination of the above: 35%

Small holes in the data extent are filled to encourage wall-to-wall mapping, and the total processing area in Latin America and Africa is 1,400 million hectares.

Note that only homogenous grasslands, shrublands, and forests are excluded from the land cover classes. Steppe grasslands with no trees are excluded, but savannah grasslands with scattered tree cover are typically included. Similarly, the interior of contiguous forests (such as the Amazon and Congo) is excluded, but mosaic forests and the edges of large forests are typically included in the processing extent.  

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/readme/process_area.gif?raw=true)

**Fig 1.** Processing extent calculations.

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/highquality/processing_area.png?raw=true)

**Fig 2.** processing extent

Data is available for all geographic regions with at least 3 cloud-free images (<25% cloud cover for a 400 hectare window) for the processing year. If cloud-free imagery for the processing year was not available, the closest available year was used. Some (<0.1%) of tiles are missing due to corrupted or missing satellite data. Data is released by country in WGS 84 (EPSG: 4326) for the 2020 calendar year as an 8-bit TIF file with a no-data flag value of 255. 

***

## Methodology
We utilize the Sentinel-2 and Sentinel-1 optical and radar satellite data with a time-series convolutional neural network to perform image segmentation on monthly composite images. A full description of the methodology can be found in [Brandt and Stolle (2020)](https://www.tandfonline.com/doi/abs/10.1080/01431161.2020.1841324) with the following modifications to further improve performance detecting small and scattered trees: 
* Training the model on more than 14,000 2-hectare photo-interpreted plots
* Applying terrain flattening to the Sentinel-1 data 
* Improving cloud shadow detection 
* Altering the neural architecture, including the use of group normalization, swish activations, a wider field of view, and improved hyperparameter tuning 
* Including sharpness aware minimization (SAM) and stochastic weight averaging (SWA)
* Adjusting the input remote sensing indices based on hyperparameter tuning 

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/highquality/train_plots_new.png?raw=true)

**Fig 3.** Locations of 14,250 2-hectare training plots. 


***

## Validation and Analysis
The accuracy of tree cover extent, defined by the detection of tree cover within a 10m x 10m pixel, was assessed for 1,500 140m x 140m photo-interpreted plots distributed across the processing extent (**Update Figure 4x**). The plots were randomly stratified by biome and land cover. Accuracy was assessed against human-annotated high-resolution imagery. Bootstrap resampling was utilized to develop 80%, 90% and 95% confidence intervals.

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/highquality/test_plots_new.png?raw=true)
**Fig 4.** Locations of 1,350 testing plots in red. Data extent is visualized in blue. 

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/readme/lulc.png?raw=true)
![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/readme/subregion.png?raw=true)

**Fig 5** producer, user's accuracy by subregion / land cover

We also measure the ability to translate the tree extent data to tree cover data. Due to the relatively small size of Sentinel-2 pixels, it was not feasible to consistently generate training or validation data of cover at a per-pixel scale when labeling high-resolution imagery due to differences in view angles, phenology, and orthorectification, among other inconsistencies. For labelling tree cover, we utilize [Bastin et al. (2017)’s](https://science.sciencemag.org/content/356/6338/635) definition, reported as the percentage of pixels in a given window size wherein a tree canopy intersects the centroid of the pixel. To transform predicted tree extent to tree cover, we average the prediction probabilities within a window as empirically this method was the most stable across tree cover distributions.  

We report the average and 90th percentile of tree cover error for different window sizes in Figure 6.

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/readme/treecover_errors.png?raw=true)

**Fig 6.** Tree cover error distribution by window size.

***

## Definitions
We define a tree as any woody vegetation with a canopy diameter of at least 3m that has the potential to reach at least 5 meters of height. Trees with less than a 3m canopy diameter are included in this definition, if their density relates to at least a 20% tree cover of a 10m x 10m area (e.g. early forest growth). Herbaceous vegetation such as sugar, bananas, and cacti are excluded from the definition, as are short woody crops such as tea and coffee. Tree-based plantations such as cocoa, eucalyptus and avocado are considered trees. Height is determined by the presence of a shadow in high-resolution imagery, by interpreting field photography, and/or by considering external land cover and ecoregion data. 

In areas with mixed shrubs and trees, inclusion is determined by considering high-resolution time series satellite imagery, Google StreetView, and/or proximal field photographs. In these cases, where shrubs can be differentiated from trees in high-resolution satellite imagery or photography, shrubs are excluded. Otherwise, we err on the side of inclusion (e.g., ambiguous shrubs/trees that meet the height and canopy diameter requirements and are not classified as shrubland land cover are classified as trees).  

For reference, [Hansen et al. 2013](https://science.sciencemag.org/content/342/6160/850) define a tree as any vegetation over 5 meters height, [Bastin et al. 2017](https://science.sciencemag.org/content/356/6338/635#:~:text=The%20extent%20of%20forest%20area,covering%20more%20than%20200%2C000%20plots.) define a tree with a 3-meter diameter threshold and the presence of a shadow, and [Martin Brandt et al. 2020](https://www.researchgate.net/publication/344669864_An_unexpectedly_large_count_of_trees_in_the_West_African_Sahara_and_Sahel) define a tree with a 1-meter diameter threshold and the presence of a shadow. 

***

## Limitations

This is the first version of an ambitious project to utilize monthly optical / radar mosaics at a multi-continental scale. Some issues with the imagery selection process were discovered during the data production process that may cause mispredictions or visual artifacts in the data. The issue stems from inconsistent imagery selection between neighboring tiles, which in areas with high saturation, imagery angles, or steep topography may lead to the identification of different seasonal patterns, and thus tree distributions, between tiles. This issue has been fixed for future data generation and will be retroactively applied in version 1.1 of the data in the future. This issue mostly affects the following areas:

* Mali near the border with southern Mauritania
* Sudan near the borders with CAR and South Sudan
* Parts of Southern / coastal Kenya and Somalia
* Small sections of central Chad
* Some very small areas in Zambia

Another data quality issue sometimes arises at the boundary between Sentinel orbits, since imagery angle has a large impact on the brightness of tree canopies. There may be some missing data, or increased error rates, in these areas, especially when they intersect geographies where remote sensing indices of the canopy structure is very important (e.g. distinguishing closed-canopy shrubs from closed-canopy forests).
