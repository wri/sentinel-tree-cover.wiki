## Background

The extent of trees in agricultural land, urban areas, and open-canopy or fragmented forests is not yet well understood. These areas, referred to as _mosaic landscapes_, can support a wide variety of tree distributions, including sparse tree cover, scattered or clustered open canopy forests, and fragmented closed-canopy forests. Trees in mosaic landscapes are very difficult to detect, let alone monitor, with medium resolution satellite imagery. However, they contribute greatly to carbon biomass stocks and landscape connectivity, provide fuel to nearly two-thirds of the world’s population in developing countries, and are the subject of sustainable land management agendas.

Here we present two novel datasets: 
* **Tree extent**: the continuous probability of the presence of one or more trees in each 10 meter pixel
* **Tree cover percent**: continuous data representing the proportion of 10 meter pixels containing one or more trees within grids of varying sizes between 30 x 30 and 100 x 100 meters

The data is derived from multi-temporal convolutional neural network models applied to Sentinel optical and radar satellite data with methods that build off those in [Brandt and Stolle (2020)](https://www.tandfonline.com/doi/abs/10.1080/01431161.2020.1841324). 

***

## Data Extent

The trees in mosaic landscapes (TML) data maps tree extent and tree cover percent within select mosaic landscapes in Africa and Latin America, totaling more than 1.4 billion hectares. Mosaic landscapes are algorithmically identified by thresholding the land cover data in the [European Space Agency (ESA) Climate Change Initiative (CCI) 300 meter land cover product](http://maps.elie.ucl.ac.be/CCI/viewer/download.php) (**Figure 1**).  Specifically, we process any 6 x 6 km area (corresponding to 20 x 20 ESA CCI pixels) that meets either of the following criteria based on the 2015 CCI land cover map:
* Contains at least 5% cropland or urban pixels; and/or
* At least 30% of the total area is comprised of any combination of mosaic cropland, mosaic natural vegetation, mosaic tree and shrub, mosaic herbaceous cover, or sparse tree/vegetation land cover classes.

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/readme/process_area.gif?raw=true)

**Figure 1.** Steps for calculating processing extent.

We select the 5% and 30% thresholds for the inclusion criterion based on visual assessments of high-resolution imagery within random processing regions, at different thresholds, in order to focus on areas where heterogeneous tree distribution is a primary characteristic of the landscape. We include gaps smaller than 12 x 12 km that are adjacent to areas that fulfill the criteria to increase data coverage around forest edges. The full processing extent is visualized in Figure 2.

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/highquality/processing_area.png?raw=true)

**Figure 2.** TML processing extent covering 1,406 million hectares across Latin America and Africa.

Data is available for all geographic regions with at least 3 cloud-free images (<25% cloud cover for a 400 hectare window) for the processing year. If cloud-free imagery for the processing year was not available, the closest available year was used. Some (<0.1%) of tiles are missing due to corrupted or missing satellite data. Data is released by country in WGS 84 (EPSG: 4326) for the 2020 calendar year as an 8-bit TIF file with a no-data flag value of 255. 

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

Training and validation data were labeled by the authors on Collect Earth Online. A total of 14,500 sample plots sized 140 x 140 meters were labeled with sampling points positioned at 10 meter intervals for 196 samples per plot (**Figure 3**). Pixels were marked positive if their centroid intersected a tree as identified through photointerpretation of high-resolution satellite imagery. 

![img](https://github.com/wri/sentinel-tree-cover/blob/master/references/highquality/train_plots_new.png?raw=true)

**Figure 3.** Locations of 14,500 training sample plots. 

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

The TML data is still a draft product and data for some regions are subject to change in the future. In its draft form, TML provides complimentary monitoring data for mosaic and non-forested ecosystems when utilized with the [Hansen et al. (2013)](https://science.sciencemag.org/content/342/6160/850) data. Combining with the Hansen et al. (2013) data achieves complete coverage, as TML does not currently cover steppe grasslands or dense, contiguous forests. While the dataset properly excludes non-tree crops, such as tea, sugar, banana, and cacti, it currently does not disambiguate plantation trees from non-plantation trees. 

Inconsistent imagery selection during the data production process may cause inaccurate predictions or visual artifacts in the data. Visual artifacts are artificial distortions in the image that degrade the performance of the image analysis. The issue, which can appear as a line of partially inconsistent pixel values in the image, stems from inconsistent imagery selection between neighboring tiles. Corrections will be retroactively applied in version 1.1 of the data product, but the following regions may be affected in the draft data: 

* Mali near the border with southern Mauritania 
* Sudan near the borders with Central African Republic and South Sudan 
* Parts of coastal Kenya, Tanzania, and Somalia 

In some cases, data quality issues arise at the boundary between Sentinel orbits, which takes place at 290 km longitudinal intervals.  Canopy shapes and brightness can be represented differently due to the different angles at which Sentinel satellites acquire images, resulting in high variability in a canopy’s spectral signature. This makes it much harder to use remote sensing vegetation indices, which are based on special characteristics in spectral features, to distinguish mosaic tree cover. This issue primarily affects regions where the algorithm attempts to distinguish between closed canopy shrubs and closed canopy forests. 

TML defines mosaic landscapes based on the pre-existing stratification of land cover classes in the 2015 European Space Agency (ESA) Climate Change Initiative (CCI) 300 meter land cover product. The processing extent and analysis use these classifications to extract areas of interest, and therefore are subject to its associated limitations and errors. This can manifest as the irregular/inconsistent processing of a single 6 x 6 km tile. 

***
Questions? Please contact WRI's Restoration Monitoring Team at restoration.monitoring[at]wri.org.

Tell us how you will use TML data and suggest improvements by filling out this survey:
* [Spanish](https://forms.office.com/Pages/ResponsePage.aspx?id=H6xrR7I22UqGmc2mutH4YnpNgzTkt_5LtwQHboWq7ipUNlRIOTYzVjVIMFdUS0FEWllIUEVDUEJKSi4u)
* [Portuguese](https://forms.office.com/Pages/ResponsePage.aspx?id=H6xrR7I22UqGmc2mutH4YnpNgzTkt_5LtwQHboWq7ipUQVBIMDZIQUhZU0EzRVcxU1FLQzdDOVI5Ty4u)
* [French](https://forms.office.com/Pages/ResponsePage.aspx?id=H6xrR7I22UqGmc2mutH4YnpNgzTkt_5LtwQHboWq7ipUQ0VHQzNBRUNXSzA0UVpWNEZQMlUxQVk2OC4u)
* [English](https://forms.office.com/Pages/ResponsePage.aspx?id=H6xrR7I22UqGmc2mutH4YmMJqDYVRGNHhBI8dlMVbb5UQk1XVEVHWVpGWlkxREhUQlRJRVVDSkhDNCQlQCN0PWcu)