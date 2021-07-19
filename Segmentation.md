Segmentation is an important task in most image analysis pipelines. 
Typically, segmentation extracts single-cell instances from images containing many bacterial cells and uses these instances to measure parameters such as cell size, shape or fluorescence intensity.

However, microbial datasets are very diverse and thus often require separate models for a specific condition (strain, growth condition, microscopy technique). In DeepBugs, we provide the following datasets:

| Organism | Image type | Link to training and test dataset | Associated publication | Comments |
|:-:|:-:|:-:|:-:|:-:|
|_S. aureus_ | Brightfield and Fluorescence | [here][Zenodo_link_S.aureus] | unpublished |
| _E. coli_ | Brightfield | [here][Zenodo_link_E.coli_BF] | unpublished | 
| _B. subtilis_ | Fluorescence | [here][Zenodo_link_B.subtilis] | [here][Link_FtsZ_treadmilling]|


### _S. aureus_ dataset ###

The _S. aureus_ data provided here consists of two datasets:
(1) Paired DIC images and segmentation mask
(2) Paired fluorescence membrane images and segmentation mask

**Data acquisition and preparation:**
For S. aureus time-lapse experiments overnight cultures of S. aureus strain JE2 were back-diluted 1:500 in TSB and grown to mid-exponential phase (OD600nm ≈ 0.5). One milliliter of the culture was incubated for 5 min (at 37°C) with the membrane dye Nile Red (5 µg ml−1, Invitrogen), washed once with phosphate buffered saline (PBS), subsequently pelleted and resuspended in 20 µl PBS. One microliter of the labelled culture was then placed on a microscope slide covered with a thin layer of agarose (1.2% (w/v) in 1:1 PBS/TSB solution). Imaging was performed in a GE HealthCare Deltavision OMX system (with temperature and humidity control, 37°C). The images were acquired using 2 PCO Edge 5.5 sCMOS cameras (one for DIC, one for fluorescence), an Olympus 60x 1.42NA Oil immersion objective (oil refractive index 1.522), Cy3 fluorescence filter sets (for the 561 nm laser) and DIC optics. 

To generate the training dataset for [StarDist](https://arxiv.org/abs/1806.03535) segmentation, individual channels were separated and preprocessed using [Fiji](https://www.nature.com/articles/nmeth.2019). Nile Red fluorescence images were manually annotated using ellipsoid selections to approximate the S. aureus cell shape. Resulting ROIs were used to generate the required ROI map images (using the “ROI map” command included in the Fiji plugin LOCI) in which each individual cell is represented by an area with a unique integer value. Training images (512 x 512 px²) were further split into 256 x 256 px² images, resulting in 28 training images pairs. 5 full field-of-view test image pairs were provided for model quality control.
For segmentation of S. aureus bright field images (corresponding to the Nile Red fluorescence images) were paired with the ROI masks created for fluorescence image segmentation. 

## add the example data image here ##


### _E. coli_ dataset ###

The _E. coli_ dataset provided here consists of paired brightfield images and segmentation masks.

**Data acquisition and preparation:**
_E. coli_ MG1655 cultures were grown in LB Miller at 37°C and 220 rpm overnight. Working cultures were inoculated 1:200 and grown at 23°C and 220 rpm to OD<sub>600</sub> ~ 0.5 – 0.8. For time lapse imaging, cells were immobilized under agarose pads prepared using microarray slides (VWR, [catalogue number 732-4826](https://de.vwr.com/store/product?keyword=732-4826)) as described in [de Jong et al., 2011][link_agarose_pads]. Brightfield time series (1 frame/min, 80 min total length) of 10 regions of interest were recorded with an Andor iXon Ultra 897 EMCCD camera (Oxford instruments) attached to a Nikon Eclipse Ti inverted microscope (Nikon Instruments) bearing a motorized XY-stage (Märzhäuser) and an APO TIRF 1.49NA 100x oil objective (Nikon Instruments). To generate the segmentation training data, 19 individual frames from different regions of interest were rescaled using Fiji (2x scaling without interpolation) to allow for betterer annotation. Resulting images were annotated manually using the freehand selection ROI tool in Fiji. For quality control, a test dataset of 15 frames was generated similarly. Contrast was enhanced in Fiji and images were either converted into 8-bit TIFF (CARE, U-Net, StarDist) or PNG format (pix2pix). 


Things to add:

* Show difference semantic and instance segmentation
* Add links to some interesting Segmentation papers, especially for microbiology
* Include dataset description and example images
* Add link to the Zenodo datasets

[Zenodo_link_S.aureus]: https://zenodo.org/
[Zenodo_link_E.coli_BF]: https://zenodo.org/
[Zenodo_link_B.subtilis]: https://zenodo.org/
[Link_FtsZ_treadmilling]: https://www.nature.com/articles/s41467-021-22526-0
[link_agarose_pads]: https://dx.doi.org/10.3791/3145