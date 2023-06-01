## Background

The extent of trees in agricultural land, urban areas, and open-canopy or fragmented forests is not yet well understood. These areas, referred to as _mosaic landscapes_, can support a wide variety of tree distributions, including sparse tree cover, scattered or clustered open canopy forests, and fragmented closed-canopy forests. These types of tree systems are very difficult to detect, let alone monitor, with medium resolution satellite imagery. However, they contribute greatly to carbon biomass stocks and landscape connectivity, provide fuel to nearly two-thirds of the world’s population in developing countries, and are the subject of sustainable land management agendas.

Here we present two novel datasets: 
* **Tree extent**: the continuous probability of the presence of one or more trees in each 10 meter pixel
* **Tree cover percent**: continuous data representing the proportion of 10 meter pixels containing one or more trees within grids of varying sizes between 30 x 30 and 100 x 100 meters

The data is derived from multi-temporal convolutional neural network models applied to Sentinel optical and radar satellite data with methods that build off those in [Brandt and Stolle (2020)](https://www.tandfonline.com/doi/abs/10.1080/01431161.2020.1841324). 

***

## Data Extent

The data maps tree extent and tree cover percent within non-deserted regions of the tropics, totaling 4.8 billion hectares.
![img](https://raw.githubusercontent.com/wri/sentinel-tree-cover/master/references/highquality/new_processing_area.png?raw=true)

**Figure 2.** TTC processing extent covering 4,800 million hectares across Latin America and Africa.

Data is available for all geographic regions with at least 1 cloud-free image for the processing year. If cloud-free imagery for the processing year was not available, the closest available year was used. Some (<0.1%) of tiles are missing due to corrupted or missing satellite data. Data is released by country in WGS 84 (EPSG: 4326) for the 2020 calendar year as an 8-bit TIF file with a no-data flag value of 255. 

***

## Methodology

We utilize the Sentinel-2 and Sentinel-1 optical and radar satellite data with a time-series convolutional neural network to perform image segmentation on monthly composite images. A full description of the methodology can be found in [Brandt and Stolle (2020)](https://www.tandfonline.com/doi/abs/10.1080/01431161.2020.1841324) with the following modifications to further improve performance for detecting small and scattered trees:   

**Data Preprocessing**
* Capping the maximum number of images per year at 12 to reduce data throughput requirements and replacement of monthly mosaics with biweekly mosaics to reduct noisiness in cloudy regions
* Improving Sentinel-2 image selection by instituting inter-quartile range (IQR) thresholds 
* Instituting saturation thresholds and azimuth/zenith thresholds to improve the quality of input images

**Data Processing**
* Training the model on more than 14,000 2-hectare photo-interpreted plots
* Applying terrain flattening to the Sentinel-1 data 
* Improving cloud shadow detection 
* Altering the neural architecture, including the use of group normalization, swish activations, a wider field of view, and improved hyperparameter tuning 
* Additional data augmentation and model regularization method, including sharpness aware minimization (SAM) and stochastic weight averaging (SWA)
* Adjusting the input remote sensing indices based on hyperparameter tuning 

Training and validation data were labeled by the authors on Collect Earth Online. A total of 18,000 sample plots sized 140 x 140 meters were labeled with sampling points positioned at 10 meter intervals for 196 samples per plot (**Figure 3**). Pixels were marked positive if their centroid intersected a tree as identified through photointerpretation of high-resolution satellite imagery. 

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/highquality/train_plots_new.png?raw=true)

**Figure 3.** Locations of 18,000 training sample plots. 

We define a tree according to the height and crown definition of woody vegetation. Woody plants taller than 5 m with a defined crown are considered trees, and woody plants lower than 3 m or without a defined crown are considered shrubs. For woody vegetation with ambiguous heights between 3 and 5 m that cannot be distinguished beetween a tall shrub and a short tree, we establish a minimum crown diameter of 5 meters to distinguish vegetation with a defined crown as a tree. Otherwise, we include all trees with at least a 3 meter crown diameter. As such, woody vegetation between 3 and 5 m height with a defined crown having a diameter of at least five meters are considered trees. 

Tall herbaceous vegetation such as sugarcane, bananas, and cacti, and short woody crops such as tea and coffee are excluded. This definition is different than in [Hansen et al. (2013)](https://science.sciencemag.org/content/342/6160/850) or [Hansen et al. (2003)](https://journals.ametsoc.org/view/journals/eint/7/10/1087-3562_2003_007_0001_gptcaa_2.0.co_2.xml), where all vegetation above 5 meters in height is included, regardless of whether it is woody. Tree-based plantations, such as eucalyptus and avocado are included. Height was determined by the presence of a shadow in high-resolution imagery, interpreting field photography, and/or by considering land cover and ecoregion data. In areas with mixed shrubs and trees, inclusion was determined by considering multitemporal satellite imagery, Google StreetView, and/or proximal field photographs as done in [Bastin et al. (2017)](https://science.sciencemag.org/content/356/6338/635). Shrubs were excluded where they could be differentiated from trees based on the available data.

We utilize Bastin et al. (2017)’s definition of tree cover, defined as the percentage of pixels in a given window size wherein a tree canopy intersects the centroid of the pixel. Tree extent (the per pixel sigmoidal model outputs) is translated to tree cover percent by averaging the per-pixel values within a spatial resolution from 30 to 100 meters. 

***

## Validation and Analysis
The accuracy of tree extent and cover was assessed for 264,600 individual pixels distributed in 1,350 140 x 140 meter photointerpreted plots (0.0002% of the processing area) stratified across the processing extent by ecoregion, such that at least one plot was in each ecoregion containing data within each country (**Figure 4**). 

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/highquality/test_plots_new.png?raw=true)
**Figure 4.** Locations of 1,350 140 x 140 meter testing sample plots totaling 264,600 pixels.

We derive statistics on tree cover for mosaic landscapes in Latin America and Africa at a continental, national, and administrative 1 scale. Tree cover statistics are binned in 10% increments and by land cover class, using the 22 globally consistent land cover categories identified in ESA’s CCI land cover product. All calculations are done utilizing [Rasterio version 1.1.5](https://pypi.org/project/rasterio/) and [GDAL version 2.2.4](https://gdal.org/download.html).  

The two main variables measured in the analysis are the average tree cover percentage (calculated as the mean of the per-pixel values within an area of interest) and the total hectares of tree cover falling within each 10% bin. Bootstrap resampling was utilized to develop 80%, 90% and 95% confidence intervals. Overall, we achieve 98.0% user’s accuracy and 98.2% producer’s accuracy, with consistently high accuracy in different land covers (**Figure 6**) and geographic subregions (**Figure 7**). The data also maps tree cover percent with error rates averaging between 3 and 18% and can adequately predict tree cover in open canopy and areas with sparse trees at hectare to sub-hectare scales ranging from 30 x 30 m to 0.5 ha, though in intermediate canopy cover bins the error distributions are wide (**Table 1**). 

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/readme/lulc.png?raw=true)
![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/readme/subregion.png?raw=true)

**Figure 6 and 7.** User and producer's accuracy for land cover classes with 80, 90, and 95% confidence intervals derived from 10,000 bootstrapping iterations per category. 

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/readme/treecover_errors.png?raw=true)

**Table 1.** Mean and 90th percentile of percent tree cover error at different geographic scales and tree cover percent bins based on 100,000 random samples with replacement of the test data for each entry.

***

## Limitations

Data for some regions are subject to change in the future to address the following limitations. Inconsistent imagery selection during the data production process may cause inaccurate predictions or visual artifacts in the data. Visual artifacts are artificial distortions in the image that degrade the performance of the image analysis. The issue, which can appear as a line or region of partially inconsistent pixel values in the image, stems from inconsistent imagery selection between neighboring tiles or issues with the underlying raw satellite imagery. 

During the production of this dataset, we have improved the image processing pipeline to remove artifacts where possible. However, due to the massive computational scale of this project, not all regions have been back-processed with the most recent image processing pipeline. We will attempt to mitigate artifacts by re-processing regions when possible.

We are aware of the following types of artifacts:

* Artifacts at the boundaries between Sentinel orbits, which takes place at 290 km longitudinal intervals.  Canopy shapes and brightness can be represented differently due to the different angles at which Sentinel satellites acquire images, resulting in high variability in a canopy’s spectral signature. This makes it much harder to use remote sensing vegetation indices to distinguish tree cover.
* Artifacts due to cloud cover. In some regions, tree cover predictions proximal to locations that had no cloud-free images in the Sentinel 2 archive are erroneous. This was fixed as of 04/20/2022 and affected regions will be re-processed in the future.
* Artifacts due to image normalization. When stitching multiple images together to make a wall to wall map, the available cloud-free image dates may be entirely different between two adjacent locations within 10 km of each other. In these situations, we normalize the band reflectances between the images. This is subject to error if there is a large underlying land use difference between the locations. In the future, data in these regions will be removed, because there is no feasible way to mitigate the artifacts.
* Artifacts due to outdated processing methods. When we detect an issue, or improve upon a process in the data production, we have attempted to back-process regions that are affected the most. However, some smaller areas have not been re-processed. In the future we will release a data quality flag layer to specify where these issues arise, though it affects less than 0.5% of the area. We will also continue to re-process affected areas when possible.
* Artifacts due to processing version used. During the data creation, we have sought to continually improve the methodology and results. While we attempt to re-process affected areas when an improvement is made, this is not always possible. In the future, we will both a) release a raster dataset specifying the model version used for each pixel and b) future data releases will all be harmonized, as we have hopefully concluded our processing pipeline updates.

***

## Frequently Asked Questions

### What differentiates this data from other global forest data products? 

The Tropical Tree Cover (TTC) data set maps tree cover across the tropics at a 10-meter resolution for the year 2020. This data set is based on imagery from Sentinel satellites, which increased the resolution of freely available remote sensing data to 10 meters when launched in 2015. Other global tree cover products rely on 30-meter Landsat satellite imagery, which is usually not granular enough to map open canopy forests or small disturbances in closed canopy forests. We utilize Sentinel-2 and Sentinel-1 optical and radar satellite data with a time-series convolutional neural network to perform image segmentation on monthly composite images. Our methodology, which builds on [Brandt and Stolle (2020)](https://www.tandfonline.com/doi/abs/10.1080/01431161.2020.1841324), improves performance for detecting tree cover in non-forested areas, especially in drylands, urban areas and on cropland, as well as our ability to monitor trees at small spatial (local) scales.


### Can this data detect tree cover gain or loss in my country? 

At present, the data is a single-year snapshot of tree cover for the year 2020. This year we will be working on change detection pilot projects, which will stem back to 2016/2017 and provide insights on tree cover gain and loss. Year-over-year change detection data could have important implications for global carbon models as sustainable land management agendas, especially for geographic regions that have typically been underserved by remote sensing-based monitoring models, such as drylands and other areas with small-scale agriculture. We will begin releasing annual harmonized change detection data in 2024.

### Can I use this data to count individual trees? 

This data product measures tree extent, the intersection of a 10m pixel centroid by one or more tree canopies. This means that individual trees are not explicitly mapped. In areas with scattered, open canopy ecosystems, it is often possible to count individual large trees. In areas with dense canopies, or trees spaced less than 10 meters apart, the data does not enable tree counting.

### What criteria do you use to define a tree? 

We define a tree according to both the height and degree of crown definition. If the woody vegetation is taller than 5m with a defined crown, it is considered a tree. If it is shorter than 3m or without a defined crown it is considered a shrub. If the woody vegetation falls between 3-5m with a defined crown of at least 5m it is considered a tree. This definition is different from Hansen et al. (2013) which considers all vegetation taller than 5m in height as trees. The data excludes monoculture tea, coffee, sugar, banana, and cacti from this definition. 

### Can I use this data to detect tree species? 

We defined a tree as woody vegetation that is either >5 m in height regardless of canopy diameter, or is between 3 and 5 m in height with a crown of at least a 5-m diameter. Tall herbaceous vegetation such as sugarcane, bananas, and cacti, and short woody crops such as tea and coffee were not considered trees for the purposes of generating labeled training and testing data. This definition is different from Hansen et al. (2013) which considers all vegetation taller than 5m in height as trees. 

### How was vegetation height determined when generating training data?

When labeling vegetation for inclusion or exclusion, height was estimated by visual interpretation and was not directly modeled with remote sensing. For sample areas with uncertain vegetation height, photo-interpretation was guided by the presence of a shadow in high-resolution imagery, by interpreting field photography (from Google Maps imagery, Google StreetView, and regional forestry experts), and/or by considering national or global land cover and ecoregion data. Similar to Bastin et al. (2017), we considered samples where vegetation height was unable to be determined as trees.

### Can I use this data to detect tree species?
The data does not distinguish trees by species. The leaves and branches of different tree species uniquely reflect spectral bands, which can aid in the identification of species. However, there can be variation in how these spectral bands are reflected within a species, due to tree age, health, slope, altitude, phenology and time of day, which makes identification harder.


### Can I use this data to calculate carbon capture? 

This data is valuable in its contribution to emissions evaluations because it provides more granular insight on where carbon sequestration might be happening spatially. However, the data is only capable of informing estimates at this time. We are currently testing applications of this data set to model aboveground biomass and carbon change on tree planting sites to more accurately monitor carbon removals from restoration and regrowth. Results of these research initiatives will help to better understand tree cover dynamics in the tropics, monitor the progress of smallholder restoration projects and estimate carbon sequestered by these efforts. 

### How soon after a tree planting project can the algorithm detect new trees? 

Measuring and validating the results of a planting project or naturally regenerated area using this data requires a minimum of between 3 and 5 years, depending on growing conditions. As this dataset only represents the year 2020, the tree planting project must have taken place between 2015-2017 (approximate) in order for tree canopies to be mapped.

### Can the algorithm take in different types of satellite imagery as input?  

At present, the code and methodology available on GitHub uses Sentinel 1 and 2 imagery. It would be possible to apply the methodology to Planet or Landsat imagery. However, many of the preprocessing steps, such as cloud removal and vegetation indices, are currently tailored to the spectral bands for Sentinel 2.

### Can the data differentiate or detect natural trees in agroforestry systems? 

While the dataset excludes non-tree crops, such as tea, sugar, banana, and cacti, it currently does not distinguish plantation trees from non-plantation trees. We are currently working on plantation pilot projects, which will further our ability to separate natural and planted trees.

### Why am I seeing inconsistencies in the data when I view it on a map? 

Inconsistent imagery selection during the data production process may cause inaccurate predictions or visual artifacts in the data. Visual artifacts are artificial distortions in the image that degrade the performance of the image analysis. The issue, which can appear as a line or region of partially inconsistent pixel values in the image, stems from inconsistent imagery selection between neighboring tiles or issues with the underlying raw satellite imagery. Please look at the limitations section above for more details and future plans to address the inconsistencies. 



***
Questions? Please contact WRI's Restoration Monitoring Team at restoration.monitoring[at]wri.org.

Tell us how you will use TTC data and suggest improvements by filling out this survey:
* [Spanish](https://forms.office.com/Pages/ResponsePage.aspx?id=H6xrR7I22UqGmc2mutH4YnpNgzTkt_5LtwQHboWq7ipUNlRIOTYzVjVIMFdUS0FEWllIUEVDUEJKSi4u)
* [Portuguese](https://forms.office.com/Pages/ResponsePage.aspx?id=H6xrR7I22UqGmc2mutH4YnpNgzTkt_5LtwQHboWq7ipUQVBIMDZIQUhZU0EzRVcxU1FLQzdDOVI5Ty4u)
* [French](https://forms.office.com/Pages/ResponsePage.aspx?id=H6xrR7I22UqGmc2mutH4YnpNgzTkt_5LtwQHboWq7ipUQ0VHQzNBRUNXSzA0UVpWNEZQMlUxQVk2OC4u)
* [English](https://forms.office.com/Pages/ResponsePage.aspx?id=H6xrR7I22UqGmc2mutH4YmMJqDYVRGNHhBI8dlMVbb5UQk1XVEVHWVpGWlkxREhUQlRJRVVDSkhDNCQlQCN0PWcu)