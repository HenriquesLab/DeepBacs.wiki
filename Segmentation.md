Segmentation is an important task in most image analysis pipelines. 
Typically, segmentation extracts single-cell instances from images containing many bacterial cells and uses these instances to measure parameters such as cell size, shape or fluorescence intensity.

However, microbial datasets are very diverse and thus often require separate models for a specific condition (strain, growth condition, microscopy technique). In DeepBugs, we provide the following datasets:

| Organism | Image type | Link to training and test dataset | Associated publication | Comments |
|:-:|:-:|:-:|:-:|:-:|
|_S. aureus_ | Brightfield and Fluorescence | [Zenodo_link_S.aureus] | unpublished |
| _E. coli_ | Brightfield | [Zenodo_link_E.coli_BF] | unpublished | 
| _B. subtilis_ | Fluorescence | [Zenodo_link_B.subtilis] | [Link_FtsZ_treadmilling]|

Things to add:

* Show difference semantic and instance segmentation
* Add links to some interesting Segmentation papers, especially for microbiology
* Include dataset description and example images
* Add link to the Zenodo datasets

[Zenodo_link_S.aureus]: coming soon
[Zenodo_link_E.coli_BF]: coming soon
[Zenodo_link_B.subtilis]: coming soon
[Link_FtsZ_treadmilling]: https://www.nature.com/articles/s41467-021-22526-0