# DeepBacs 
## Analyzing bacterial bioimages with open-source deep learning approaches

**Deep learning** is a powerful tool in many areas. In the last years, it also gained large popularity in the field of bioimage analysis.
Yet, bacteriologists make only limited use of this technology, although there is great potential. To leverage the use of DL in microbiology, we created several datasets of bacterial bioimages and tested DL networks for different image analysis tasks.

Our work is based on the [ZeroCostDL4Mic](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki) platform, as it provides simple access to different DL networks and gives you free GPU computing power! For this it employs the [Google Colab](https://colab.research.google.com) platform.
<br>

### Here's an overview on the tasks that we perform using open-source DL approaches:
<p align="center">
  <img src="https://github.com/HenriquesLab/DeepBugs/blob/main/wiki_files/Figure_1_DeepBugs.png" width="700">
</p>

_Scale bars are 2 µm_

**We are always happy for new ideas and examples. Please feel free to contact us if you want to contribute data and models or want to discuss any useful applications of DL for microbiology!**

***
<u>List of tasks with links to the respective pages:<u>

* [Segmentation](https://github.com/HenriquesLab/DeepBugs/wiki/Segmentation)
* [Object detection](https://github.com/HenriquesLab/DeepBugs/wiki/Object-Detection)
* [Denoising](https://github.com/HenriquesLab/DeepBugs/wiki/Denoising)
* [Artificial labeling](https://github.com/HenriquesLab/DeepBugs/wiki/Artificial-Labeling)
* [Prediction of super-resolution images](https://github.com/HenriquesLab/DeepBugs/wiki/Super-resolution-prediction)

## Notebooks used in our work:

All notebooks are implementations provided by the ZeroCostDL4Mic platform. Further documentation can be found on the [ZeroCostDL4Mic wiki](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki))


| Network | Paper(s) | Task | Link to example training and test dataset | Direct link to notebook in Colab |
|:-:|:-:|:-:|:-:|:-:|
| U-Net (2D) | [here][Unet_NMeth_link] and [here][Unet_arXiv_link] | Segmentation | [ISBI challenge][UnetISBILink] or [here][zhixuhaoGithubLink]| [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/U-Net_2D_ZeroCostDL4Mic.ipynb) |
| StarDist (2D) | [here][Stardist_arXiv_link1] and [here][Stardist_arXiv_link2]  | Nuclei segmentation | [here][StardistZenodoLink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/StarDist_2D_ZeroCostDL4Mic.ipynb) |
| SplineDist | [here](https://www.biorxiv.org/content/10.1101/2020.10.27.357640v2) | Instance segmentation | Coming soon! | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/Beta%20notebooks/SplineDist_2D_ZeroCostDL4Mic.ipynb) |
| Noise2Void (2D) | [here][N2V_arXiv_link] | Denoising | [here][Noise2Void2DZenodoLink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/Noise2Void_2D_ZeroCostDL4Mic.ipynb) |
| CARE (2D) | [here][CARE_NatMethods_link] | Denoising | [here][CARE2DZenodoLink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/CARE_2D_ZeroCostDL4Mic.ipynb) |
| Label-free prediction (fnet) 2D| [here][fnet_NMeth_link] | Artificial labelling | [here][fnetZenodoLink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/fnet_2D_ZeroCostDL4Mic.ipynb) |
| pix2pix | [here][Pix2pix_paper]  | Paired Image-to-Image Translation | [here][pix2pixZenodoLink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/pix2pix_ZeroCostDL4Mic.ipynb) |
| YOLOv2 | [here][Yolo_paper] | Object detection (bounding boxes) | [here][Yolov2ZenodoLink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/YOLOv2_ZeroCostDL4Mic.ipynb) |


## Tools
| Network | Paper(s) | Task | Link to example training and test dataset | Direct link to the notebook in Colab |
|:-:|:-:|:-:|:-:|:-:|
| Augmentor | [here][Augmentor_paper] | Image augmentation | None | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Tools/Augmentor_ZeroCostDL4Mic.ipynb) |
| Quality Control | Available soon | Error mapping and quality metrics estimation | None | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Tools/Quality_Control_ZeroCostDL4Mic.ipynb) |


# Contributors

* [Christoph Spahn](https://twitter.com/miCHRIScopy)
* [Romain F. Laine](https://twitter.com/LaineBioImaging)
* [Pedro Matos Pereira](https://twitter.com/microbematos)
* [Lucas von Chamier](https://twitter.com/ChamierLucas)
* [Seamus Holden](https://twitter.com/seamus_holden)
* Mia Conduit
* [Guillaume Jacquemet](https://twitter.com/guijacquemet)
* [Mike Heilemann](https://orcid.org/0000-0002-9821-3578)
* [Ricardo Henriques](https://twitter.com/HenriquesLab)


### You can find our preprint here ## add preprint link here ##

  [Unet_arXiv_link]: https://arxiv.org/abs/1505.04597
  [Unet_Github_link]: https://github.com/zhixuhao/unet
  [Unet_NMeth_link]: https://www.nature.com/articles/s41592-018-0261-2#author-information
  [N2V_arXiv_link]: https://arxiv.org/abs/1811.10980
  [N2V_Github_link]: https://github.com/juglab/n2v
  [Stardist_arxiv_link1]: https://arxiv.org/abs/1806.03535
  [Stardist_arxiv_link2]: http://openaccess.thecvf.com/content_WACV_2020/papers/Weigert_Star-convex_Polyhedra_for_3D_Object_Detection_and_Segmentation_in_Microscopy_WACV_2020_paper.pdf
  [Stardist_Github_link]: https://github.com/mpicbg-csbd/stardist
  [fnet_NMeth_link]: https://www.nature.com/articles/s41592-018-0111-2
  [fnet_Github_link]: https://github.com/AllenCellModeling/pytorch_fnet
  [CARE_NatMethods_link]: https://www.nature.com/articles/s41592-018-0216-7
  [CARE_Github_link]: https://github.com/csbdeep/csbdeep
  [Stardist_Fiji]: https://imagej.net/StarDist
  [Pix2pix_paper]: https://arxiv.org/abs/1611.07004
  [Yolo_paper]: https://ieeexplore.ieee.org/document/8100173
  [Augmentor_paper]: https://academic.oup.com/bioinformatics/article-abstract/35/21/4522/5466454?redirectedFrom=fulltext



  [TrainingData_Link]: https://drive.google.com/drive/folders/1Q_y-Ggrv9N_8_0jX-41LUw4wqEE1a8XY?usp=sharing
  [NetworkTasksFigure]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Representative_dataset.png

  [StardistZenodoLink]: https://zenodo.org/record/3715492#.XnMhuXUzY5l
  [Stardist3Dgithub]: https://github.com/mpicbg-csbd/stardist/releases/download/0.3.0/demo3D.zip
  [Noise2Void2DZenodoLink]: https://zenodo.org/record/3713315#.XnEC6i2cZQI
  [CARE2DZenodoLink]: https://zenodo.org/record/3713330#.XnEJoi2cZQI
  [fnetZenodoLink]: https://zenodo.org/record/3748967#.XpRQgy-ZNQI
  [UnetISBILink]: http://brainiac2.mit.edu/isbi_challenge/home
  [DeepSTORMZenodoLink]: https://zenodo.org/record/3959089#.Xxrko2MzaV4
  [pix2pixZenodoLink]: https://zenodo.org/record/3941889#.XxrkzWMzaV4
  [CycleGANZenodoLink]: https://zenodo.org/record/3941884#.XxrkwWMzaV4
  [Yolov2ZenodoLink]: https://zenodo.org/record/3941908#.XxrksWMzaV4
  [zhixuhaoGithubLink]: https://github.com/zhixuhao/unet
  [3DUnetDataset]: https://www.epfl.ch/labs/cvlab/data/data-em/




