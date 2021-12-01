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

All notebooks are implementations provided by the ZeroCostDL4Mic platform. Further documentation can be found on the [ZeroCostDL4Mic wiki](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki)


| Network | Paper(s) | Task | Link to DeepBac example training and test dataset | Direct link to notebook in Colab |
|:-:|:-:|:-:|:-:|:-:|
| U-Net (2D) | [here][Unet_NMeth_link] and [here][Unet_arXiv_link] | Segmentation | [here](https://zenodo.org/record/5550935#.YYMBAxwxlqg) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/U-Net_2D_ZeroCostDL4Mic.ipynb) |
| U-Net (2D) multilabel | [here][Unet_NMeth_link] and [here][Unet_arXiv_link] | Semantic segmentation | [here](https://zenodo.org/record/5639253#.YYMAeBwxlqg) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/Beta%20notebooks/U-Net_2D_Multilabel_ZeroCostDL4Mic.ipynb) |
| StarDist (2D) | [here][Stardist_arXiv_link1] and [here][Stardist_arXiv_link2]  | Instance segmentation of star-convex objects | [here](https://zenodo.org/record/5551009#.YYMBthwxlqg) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/StarDist_2D_ZeroCostDL4Mic.ipynb) |
| SplineDist | [here](https://www.biorxiv.org/content/10.1101/2020.10.27.357640v2) | Instance segmentation | [here](https://zenodo.org/record/5550935#.YYMBAxwxlqg) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/Beta%20notebooks/SplineDist_2D_ZeroCostDL4Mic.ipynb) |
| Noise2Void (2D) | [here][N2V_arXiv_link] | Denoising | [_B. subtilis_ FtsZ](https://zenodo.org/record/5551135#.YYMDZRwxlqg) and [_E. coli_ nucleoid](https://zenodo.org/record/5551112#.YYMFJxwxlqg) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/Noise2Void_2D_ZeroCostDL4Mic.ipynb) |
| CARE (2D) | [here][CARE_NatMethods_link] | Denoising | [_E. coli_ nucleoid](https://zenodo.org/record/5551112#.YYMFJxwxlqg) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/CARE_2D_ZeroCostDL4Mic.ipynb) |
| Label-free prediction (fnet) 2D| [here][fnet_NMeth_link] | Artificial labelling | [Artificial labelling](https://zenodo.org/record/5551123#.YYMEhBwxlqg) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/fnet_2D_ZeroCostDL4Mic.ipynb) |
| pix2pix | [here][Pix2pix_paper]  | Paired Image-to-Image Translation | [B. subtilis segmentation](https://zenodo.org/record/5550935#.YYMBAxwxlqg) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/pix2pix_ZeroCostDL4Mic.ipynb) |
| YOLOv2 | [here][Yolo_paper] | Object detection (bounding boxes) | [Growth stage](https://zenodo.org/record/5551016#.YYMCjhwxlqg) and [Antibiotic phenotyping](https://zenodo.org/record/5551057#.YYMCtRwxlqg) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/YOLOv2_ZeroCostDL4Mic.ipynb) |


## Tools
| Network | Paper(s) | Task | Link to example training and test dataset | Direct link to the notebook in Colab |
|:-:|:-:|:-:|:-:|:-:|
| Augmentor | [here][Augmentor_paper] | Image augmentation | None | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Tools/Augmentor_ZeroCostDL4Mic.ipynb) |
| Quality Control | Available soon | Error mapping and quality metrics estimation | None | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Tools/Quality_Control_ZeroCostDL4Mic.ipynb) |


# Contributors

* [Christoph Spahn](https://twitter.com/miCHRIScopy)
* [Romain F. Laine](https://twitter.com/LaineBioImaging)
* [Pedro Matos Pereira](https://twitter.com/microbematos)
* [Estibaliz Gómez de Mariscal](https://twitter.com/gomez_mariscal)
* [Lucas von Chamier](https://twitter.com/ChamierLucas)
* [Seamus Holden](https://twitter.com/seamus_holden)
* Mia Conduit
* [Mariana Gomes de Pinho](https://twitter.com/pinholab)
* [Guillaume Jacquemet](https://twitter.com/guijacquemet)
* [Mike Heilemann](https://orcid.org/0000-0002-9821-3578)
* [Ricardo Henriques](https://twitter.com/HenriquesLab)


### You can find our preprint here [https://doi.org/10.1101/2021.11.03.467152](https://doi.org/10.1101/2021.11.03.467152)

```bibtex
@article{cspahn2021,
  title={DeepBacs: Bacterial image analysis using open-source deep learning approaches},
  author={Spahn, Christoph and Laine, Romain F. and Matos Pereira, Pedro and von Chamier, Lucas and Conduit, Mia and G{\'o}mez-de-Mariscal, Estibaliz and Gomes de Pinho, Mariana and Jacquemet, Guillaume and Holden, S{\'{e}}amus and Heilemann, Mike and Henriques, Ricardo},
  journal={bioRxiv},
  year={2021},
  doi = {10.1101/2021.11.03.467152},
  publisher = {Cold Spring Harbor Laboratory},
  URL = {https://www.biorxiv.org/content/early/2021/11/03/2021.11.03.467152}
}
```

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



