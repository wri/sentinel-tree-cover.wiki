# Product Specifications

## Background
The Trees Outside of Forests (TOF) data maps tree extent at the ten-meter scale. Each pixel demarcates the presence of one or more trees with canopy diameters of larger than 3 meters or a minimum tree cover, which can range from 20-50% as specified by the user. The data enables accurate reporting of tree cover in urban areas, tree cover on agricultural lands, and tree cover in open canopy and dry forest ecosystems. 

In contrast to trees inside of closed-canopy forests, not much is known about the spatial extent and distribution of scattered trees at a global scale. Due to the cost of high-resolution satellite imagery, global monitoring systems rely on medium-resolution satellites to monitor land use and land use change. However, detecting and monitoring scattered trees with an open canopy using medium-resolution satellites is difficult because individual trees often cover a smaller footprint than the satellites’ resolution. Additionally, the variable background land uses and canopy shapes of trees cause a high variability in their spectral signatures, making them difficult to track. This creates a large data gap, where millions of hectares of trees are not accounted for in national or global tree cover statistics. 

The most extensively used global dataset for forest monitoring is that of [Hansen et al. (2013)](https://science.sciencemag.org/content/342/6160/850). The TOF dataset provides complementary monitoring data for mosaic and non-forested ecosystems.

***

## Data Extent
Data is processed and available for regions that have the potential to support trees outside of forests. We identify the potential extent of trees outside of forests as regions where at least 35% of the surrounding land cover is not forested, not barren or ice, not shrubland, and not grassland based on the ESA 2015 land cover product. This includes the following land cover classes in the ESA product: 
* Cropland rainfed
* Cropland irrigated
* Mosaic cropland
* Mosaic natural vegetation
* Mosaic tree and shrub
* Mosaic herbaceous cover
* Sparse tree
* Urban

Note that only homogenous grasslands, shrublands, and forests are excluded from the land cover classes. If more than 35% of a selected 6x6 km tile is classified as one of the above land cover categories, the entire 6x6 km pixel is considered a potential extent of trees outside of forests. This means that steppe grasslands with no trees are excluded, but savannah grasslands with scattered tree cover are typically included. Similarly, the interior of contiguous forests (such as the Amazon and Congo) is excluded, but mosaic forests and the edges of large forests are almost always included.  

Note that only homogenous grasslands, shrublands, and forests are excluded from the land cover classes. If more than 35% of a selected 6x6 km tile is classified as one of the above land cover categories, the entire 6x6 km pixel is considered a potential extent of trees outside of forests. This means that steppe grasslands with no trees are excluded, but savannah grasslands with scattered tree cover are typically included. Similarly, the interior of contiguous forests (such as the Amazon and Congo) is excluded, but mosaic forests and the edges of large forests are almost always included.  


Fig x. Data extent is visualized in blue. 

Data is available for all geographic regions with less than 99% average cloud cover for the processing year with less than 270 days of persistent cloud duration. If cloud-free 2020 imagery was not available, the closest available year was used. Sentinel-1 model used if no cloud-free imagery available for the last 6 months of the year. Some (<0.1%) of tiles are missing due to corrupted or missing satellite data. Data in those areas will be corrected or removed in the final data product. The data issues arise due to corrupted radar imagery, and not the model. Data is released in 10,000 sq. km tiles in WGS 84 (EPSG: 4326) for the 2020 calendar year as an 8-bit TIF file with a no-data flag value of 255. 

***

## Methodology
We utilize the Sentinel-2 and Sentinel-1 optical and radar satellite data with a time-series convolutional neural network to perform image segmentation on monthly composite images. A full description of the methodology can be found in [Brandt and Stolle (2020)](https://www.tandfonline.com/doi/abs/10.1080/01431161.2020.1841324) with the following modifications to further improve performance detecting small and scattered trees: 
* Training the model on 13,500 2-hectare photo-interpreted plots (Figure x) 
* Applying terrain flattening to the Sentinel-1 data 
* Improving cloud shadow detection 
* Altering the neural architecture, including the use of group normalization, swish activations, a wider field of view, and improved hyperparameter tuning 
* Adjusting the input remote sensing indices based on hyperparameter tuning 

Fig x. Locations of 13,500 2-hectare training plots. 

***

## Validation and Analysis
The accuracy of tree cover extent, defined by the detection of tree cover within a 10m x 10m pixel, was assessed for 1,000 140m x 140m photo-interpreted plots distributed across the processing extent (Figure x). The plots were randomly stratified by biome and land cover to ensure adequate coverage of each ecoregion within each country. Accuracy was assessed against human-annotated high-resolution imagery, a method which has been previously used to calculate accuracy assessments of wall-to-wall maps ([Hansen et al. 2013](https://science.sciencemag.org/content/342/6160/850), Zhang et al. 2019). The user’s accuracy is 98% and the producer’s accuracy is 96%.  

Fig x. Locations of 1,000 testing plots in red. Data extent is visualized in blue. 

Bootstrap sampling was applied to the dataset of 1000 testing plots to estimate the skill of the model on unseen data. From these samples, the mean precision and recall were calculated to measure performance, along with error margins at 80%, 90% and 95% confidence intervals. These performance metrics were gathered at the regional, subregional, ecoregional, country and biome scale. 

***

## Definitions
A tree is any woody vegetation with a canopy diameter of at least 3m that has the potential to reach at least 5 meters of height. Trees with less than a 3m canopy diameter are included in this definition, if their density relates to at least a 20% tree cover of a 10m x 10m area (e.g. early forest growth). Herbaceous vegetation such as sugar, bananas, and cacti are excluded from the definition, as are short woody crops such as tea and coffee. Tree-based plantations such as cocoa, eucalyptus and avocado are considered trees. Height is determined by the presence of a shadow in high-resolution imagery, by interpreting field photography, and/or by considering external land cover and ecoregion data. 

In areas with mixed shrubs and trees, inclusion is determined by considering high-resolution time series satellite imagery, Google StreetView, and/or proximal field photographs. In these cases, where shrubs can be differentiated from trees in high-resolution satellite imagery or photography, shrubs are excluded. Otherwise, we err on the side of inclusion (e.g., ambiguous shrubs/trees that meet the height and canopy diameter requirements and are not classified as shrubland land cover are classified as trees).  

For reference, [Hansen et al. 2013](https://science.sciencemag.org/content/342/6160/850) define a tree as any vegetation over 5 meters height, [Bastin et al. 2017](https://science.sciencemag.org/content/356/6338/635#:~:text=The%20extent%20of%20forest%20area,covering%20more%20than%20200%2C000%20plots.) define a tree with a 3-meter diameter threshold and the presence of a shadow, and [Martin Brandt et al. 2020](https://www.researchgate.net/publication/344669864_An_unexpectedly_large_count_of_trees_in_the_West_African_Sahara_and_Sahel) define a tree with a 1-meter diameter threshold and the presence of a shadow. 

Fig x. Examples of included and excluded vegetation

***

## Limitations
coming soon.

***

## Frequently Asked Questions
coming soon.