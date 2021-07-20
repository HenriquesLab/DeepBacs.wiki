**Object detection** is a common task in computer vision. It is used to locate and identify objects in images, such as a cat or a dog. Such as object detection algorithms are developed for self-driving cars, they can also be used to control microscopes (see e.g. the paper from [Waithe et al.](https://rupress.org/jcb/article/219/10/e201903166/152049/Object-detection-networks-and-augmented-reality)). Object detection networks are typically trained on images that were annotated with bounding boxes. Bounding boxes are drawn around the object and labeled with a specific class. This is also the output of the trained network when applied to data.
In our work, we employ the famous YOLOv2 network from Joseph Redmon and Ali Farhadi (see disclaimer below).
<br><br> 
Please also have a look at the corresponding [ZeroCostDL4Mic wiki page](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki/Object-Detection-(YOLOv2)).

## Important disclaimer

Our YOLOv2 notebook is based on the following paper: 

- [YOLO9000: Better, Faster, Stronger](https://openaccess.thecvf.com/content_cvpr_2017/html/Redmon_YOLO9000_Better_Faster_CVPR_2017_paper.html)

- The original source code of YOLOv2 can be found here: https://pjreddie.com/darknet/yolov2/

- In this notebook we use a version of YOLOv2 adapted for Keras the source code of which can be found here: https://github.com/experiencor/keras-yolo2

**Please also cite this original paper when using or developing our notebook.**

## General tipps for data annotation

There are many tools available to annotate data for object detection. One important thing is to choose the tool that allows you to export the annotations in the format required for the DL network to be used. The YOLOv2 implementation in the ZeroCostDL4Mic platform requires the PASCAL VOC format. In our work, we used two different tools:
* The online annotation tool [makesense.ai](https://www.makesense.ai/) from Piotr Skalski (see also his [github repository](https://github.com/SkalskiP/make-sense)
* The python-based annotation tool [LabelImg](https://github.com/tzutalin/labelImg) from Tzu Ta Lin

While the first option does not require any installation, LabelImg has to be installed via a Python distribution (i.e. [Anaconda](https://www.anaconda.com/)).
<br> The advantage of the latter is that annotations can be saved, so you don't have to annotate all images at once or break the dataset into pieces.

## Datasets

**We employ object detection for two purposes:**
* Detect and classify cells according to their growth stage (non-dividing, dividing and microcolonies)
* Antibiotic profiling (classifying cells treated with specific antibiotics)

### Growth stage classification

**Sample preparation**
<br> _E. coli_ MG1655 cultures were grown in LB Miller at 37°C and 220 rpm overnight. Working cultures were inoculated 1:200 and grown at 23°C and 220 rpm to OD600 ~ 0.5 – 0.8. For time lapse imaging, cells were immobilized under agarose pads prepared using microarray slides (VWR, catalogue number 732-4826) as described in [de Jong et al., 2011][link_agarose_pads]. Brightfield time series (1 frame/min, 80 min total length) of 10 regions of interest were recorded with an Andor iXon Ultra 897 EMCCD camera (Oxford instruments) attached to a Nikon Eclipse Ti inverted microscope (Nikon Instruments) bearing a motorized XY-stage (Märzhäuser) and an APO TIRF 1.49NA 100x oil objective (Nikon Instruments).


[link_agarose_pads]: https://dx.doi.org/10.3791/3145