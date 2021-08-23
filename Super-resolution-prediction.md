# Prediction of super-resolution images

Bacteriology suffers strongly from the diffraction limit of light, as many processes occur at subdiffraction scale. Therefore, gaining subdiffraction information from diffraction-limited images represents a very desirable task.

**Up to date, there have been several publications demonstrating the potential of DL networks for this task, for example:**

* [**Deep learning enables cross-modality super-resolution in fluorescence microscopy**](https://www.nature.com/articles/s41592-018-0239-0) from the _Aydogan Ozcan lab_
* [**Content-aware image restoration: pushing the limits of fluorescence microscopy**](https://www.nature.com/articles/s41592-018-0216-7) from the _Eugene W. Myers lab_
* [**Evaluation and development of deep neural networks for image super-resolution in optical microscopy**](https://www.nature.com/articles/s41592-020-01048-5) from the _Dong Li lab_
* [**Three-dimensional residual channel attention networks denoise and sharpen fluorescence microscopy image volumes**](https://www.nature.com/articles/s41592-021-01155-x) from the _Hari Shroff lab_

In these publications, super-resolution prediction was demonstrated for different technques, i.e. _confocal-to-STED_ or _widefield-to-SIM_. 

**Here, we demonstrate widefield-to-SIM prediction for labeled membranes in live _E. coli_ and _S. aureus_ cells using [CARE](https://www.nature.com/articles/s41592-018-0216-7)**

## Important disclaimer

Here are the links to the original articles/repositories of the networks we employ for prediction of super-resolution images:

**CARE:**

- [**Content-aware image restoration: pushing the limits of fluorescence microscopy** by *Martin Weigert et al.*](https://www.nature.com/articles/s41592-018-0216-7)
- CARE original code and documentation is freely available in [GitHub](https://github.com/csbdeep/csbdeep)

**Please also cite the original CARE paper when using it with our notebook.**

## Requirements

* Successful and robust prediction of super-resolution images using the CARE network requires properly registered image pairs. Typically, this is achieved by consecutive recording of a widefield and SR image (here: SIM). Depending on the **dynamics of the target structure**, this can pose a non-trivial problem, as motion blur and structural changes between recording of both images can introduce artifacts in network predictions. The recent publication by the Dong Li lab on [single-image super resolution microscopy with DL](https://www.nature.com/articles/s41592-020-01048-5) highlights this issue for the highly dynamic nature of the endoplasmic reticulum. A typical strategy to prevent this is to train the network on images obtained from fixed cells, but this requires proper fixation controls.

* Alignment of diffraction-limited and super-resolved images should be checked carefully. Misaligned image pairs (and even worse, a combination of well-aligned and misaligned images) can confuse the network, which can then lead to poor models (i.e. blurring of structures as a kind of "averaging") or artifacts. _An overlay of both channels in ImageJ/Fiji can reveal mismatches, which can be corrected by image registration methods_.

* **Training dataset size depends on the heterogeneity of the observed structure**. Structures with strongly varying shapes likely require large datasets, allowing the network to learn all features and generalize well. If structures are more uniform, smaller datasets (several tens of image pairs) can be sufficient. Also here, **data augmentation** can help to increase the size of the training dataset. However, these images are not fully independent from the underlying images and thus only limitedly increase dataset diversity.

# Datasets

**In DeepBugs, we provide two datasets:**

* Live _E. coli_ cells labeled with FM5-95 and recorded with structured illumination microscopy (SIM)
* Live _S. aureus_ cells labeled with Nile Red and recorded with structured illumination microscopy (SIM)

### Sample preparation and image acquisition

**For _S. aureus_ experiments** overnight cultures of _S. aureus_ strain JE2 were back-diluted 1:500 in TSB and grown to mid-exponential phase (OD600 ≈ 0.5). One milliliter of the culture was incubated for 5 min (at 37°C) with the membrane dye Nile Red (5 µg ml−1, Invitrogen), washed once with phosphate buffered saline (PBS), subsequently pelleted and resuspended in 20 µl PBS. 

**For _E. coli_ experiments** overnight cultures of _E. coli_ strain DH5α were back-diluted 1:500 in LB and grown to mid-exponential phase (OD600 ≈ 0.3). One milliliter of the culture was incubated for 10 min (at 37°C) with the membrane dye FM5-95 (10 µg ml−1, Invitrogen), washed once with PBS, subsequently pelleted and resuspended in 10 µl PBS. 

One microliter of the labelled culture (_E. coli_ and _S. aureus_) was then placed on a microscope slide covered with a thin layer of agarose (1.2% (w/v) in 1:1 PBS/TSB solution). 

Images were acquired by structured illumination microscopy (SIM) or classical diffraction limited widefield microscopy in a GE HealthCare Deltavision OMX system (with temperature and humidity control, 37°C). The images were acquired using 2 PCO Edge 5.5 sCMOS cameras (one for DIC, one for fluorescence), an Olympus 60x 1.42NA Oil immersion objective (oil refractive index 1.522), Cy3 fluorescence filter sets (for the 561 nm laser) and DIC optics. Each time-point is a Z-stack of 3 epifluorescence images using either the 3D-SIM optical path (for SIM images) or classical widefield optical path (for non super-resolution images). These stacks were acquired with a Z step of 125 nm in order to use the 3D-SIM-reconstruction modality (for the SIM images) of Applied Precision's softWorx software (AcquireSRsoftWoRx), as this provides higher quality reconstructions. A 561 nm laser (100 mW) was used at 11–18 W cm-2 with exposure times of 10-30 ms. For single-acquisition S. aureus experiments, sample preparation and image acquisition was performed as mentioned above but single images were acquired. 

**Preparation of training datasets**

To generate the paired training dataset for super-resolution prediction of _E. coli_ menbranes, raw SIM images were averaged to obtain the diffraction limited widefield image, while the in-focus plane of the SIM reconstruction was used as corresponding high-resolution image. Diffraction-limited images were scaled 2x without interpolation in Fiji to match the pixel size of the reconstructed SIM image. The dataset was curated by removing defocused images and images with low signal resulting in reconstruction artifacts. In total, 55 training and 5 test image pairs were used.

For _S. aureus_, widefield images were recorded separately before acquiring the SIM images. Diffraction-limited images were scaled 2x without interpolation in Fiji to match the pixel size of the reconstructed SIM image. In total, 94 training and 5 test image pairs were used.

** Here are example images for the _E.coli_ and _S. aureus_ datasets: **

<p align="center">
   <img src="https://github.com/HenriquesLab/DeepBugs/blob/main/wiki_files/Examples_SR_prediction.png" width="800">
</p>

<br>

### Network training parameters

CARE models for the prediction of SIM images of _E. coli_ and _S. aureus_ cells were trained using the following parameters: 

| Organism  | Scaling | Network | Images (train/test) | Epochs | Steps | Image size      | Patch size (#/img) | Batch size | LR     | % Valid. | Augmentation   | Train time |
| :---------: | :-------: | :-------: | :-------------------: | :------: | :-----: | :---------------: | :------------------: | :----------: | :------: | :--------: | :--------------: | :----------: |
| E. coli   | 2x      | CARE    | 55/5 (link)         | 300    | 2500  | 1024 x 1024 px² | 80 x 80 px² (100)  | 8          | 0.0004 | 10       | 4x (flip/rot.) | 6 h 6 min  |
| S. aureus | 2x      | CARE    | 94/5 (link)         | 300    | 3000  | 1024 x 1024 px² | 80 x 80 px² (100)  | 8          | 0.0004 | 10       | 4x (flip/rot.) | 7 h 23 min |

<br>

## Training in google colab

| Network | Link to example training and test dataset | Pretrained models | Direct link to notebook in Colab |
|:-:|:-:|:-:|:-:|
| CARE (2D) | [_E. coli_](https://zenodo.org/) and [_S. aureus_](https://zenodo.org/) | [_E. coli_ model](https://zenodo.org/) and [_S. aureus_ model](https://zenodo.org/) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/CARE_2D_ZeroCostDL4Mic.ipynb) |