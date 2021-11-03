## Shared data and models

The table below lists the datasets and models used in DeepBacs together with the identifier on Zenodo.

| **Figure** | **Task**             | **Species**   | **Zenodo link**                | **Type**                                    |
| :--------: | :------------------: | :-----------: | :--------------------: | :-----------------------------------------: |
| 2B         | [Segmentation](https://github.com/HenriquesLab/DeepBacs/wiki/Segmentation)        | _S. aureus_   | [here](https://zenodo.org/record/5550933#.YYMBMxwxlqg) | Training/test data                          |
| 2C         | [Segmentation](https://github.com/HenriquesLab/DeepBacs/wiki/Segmentation)         | _E. coli_     | [here](https://zenodo.org/record/5550935#.YYMBAxwxlqg) | Training/test data                          |
| 2D         | [Segmentation](https://github.com/HenriquesLab/DeepBacs/wiki/Segmentation)         | _B. subtilis_ | [here](https://zenodo.org/record/5550968#.YYMBgRwxlqg) | Training/test data                          |
| 2D         | [Segmentation](https://github.com/HenriquesLab/DeepBacs/wiki/Segmentation)         | _B. subtilis_ | [here](https://zenodo.org/record/5639253#.YYMGHRwxlqg) | Training/test data + Multilabel-U-Net model |
| S2         | [Segmentation](https://github.com/HenriquesLab/DeepBacs/wiki/Segmentation)         | Mixed         | [here](https://zenodo.org/record/5551009#.YYMBthwxlqg) | Training/test data \+ StarDist 2D model     |
| 3A         | [Object detection](https://github.com/HenriquesLab/DeepBacs/wiki/Object-Detection)     | _E. coli_     | [here](https://zenodo.org/record/5551016#.YYMCjhwxlqg)| Training/test data + YOLOv2 model           |
| 3B         | [Object detection](https://github.com/HenriquesLab/DeepBacs/wiki/Object-Detection)     | _E. coli_     | [here](https://zenodo.org/record/5551057#.YYMCtRwxlqg) | Training/test data + YOLOv2 model           |
| 4A         | [Denoising](https://github.com/HenriquesLab/DeepBacs/wiki/Denoising)            | _E. coli_     | [here](https://zenodo.org/record/5551112#.YYMFJxwxlqg) | Training/test data + CARE 2D model          |
| 4E         | [Denoising](https://github.com/HenriquesLab/DeepBacs/wiki/Denoising)            | _B. subtilis_ | [here](https://zenodo.org/record/5551135#.YYMDZRwxlqg) | Training/test data                          |
| 5A         | [Artificial labelling](https://github.com/HenriquesLab/DeepBacs/wiki/Artificial-Labeling) | _E. coli_     | [here](https://zenodo.org/record/5551123#.YYMEhBwxlqg) | Training/test data + fnet/CARE models       |
| 6A         | [SR prediction](https://github.com/HenriquesLab/DeepBacs/wiki/Super-resolution-prediction)        | _E. coli_     | [here](https://zenodo.org/record/5551153#.YYME2xwxlqg) | Training/test data + CARE model             |
| 6B         | [SR prediction](https://github.com/HenriquesLab/DeepBacs/wiki/Super-resolution-prediction)        | _S. aureus_   | [here](https://zenodo.org/record/5551141#.YYMFCRwxlqg) | Training/test data + CARE model             |



## How to use the data and models

1. Download the data from the repository and upload it to your Google Drive
2. Get the notebooks from the [ZeroCostDL4Mic repository](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki) or from the [main page of this wiki](https://github.com/HenriquesLab/DeepBacs/wiki) and save a copy in your drive
3. Follow the instructions given in the notebook to train a model or run predictions with pretrained models

### Using pretrained models in Fiji

StarDist, Noise2Void and CARE come with Fiji plugins that allow for easy application of pretrained models. As prediction requires much less computational power compared to network training, this can also be done using CPUs. 

**How-to-guides and much more information can be found on the developers [CSBDeep homepage](https://csbdeep.bioimagecomputing.com/):**

- [StarDist](https://imagej.net/plugins/stardist)
- [Noise2Void](https://imagej.net/plugins/n2v)
- [CARE](https://github.com/CSBDeep/CSBDeep_website/wiki/CSBDeep-in-Fiji)


