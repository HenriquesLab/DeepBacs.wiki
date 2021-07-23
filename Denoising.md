# Improving image quality and SNR with denoising

Bioimages are often corrupted by noise, which reduces image quality and the signal-to-noise ratio (SNR). Especially when using low laser light intensities in fluorescence microscopy (e.g. to be gentle to live specimen), noise can become very large and render data interpretation difficult. As this is a very general problem, several deep learning approaches were developed to denoise microscope images. This includes supervised networks and self-supervised networks. In DeepBugs we used [CARE](https://www.nature.com/articles/s41592-018-0216-7) and [Noise2Void](https://arxiv.org/abs/1811.10980) as supervised and self-supervised networks, respectivel.

Things to add:
* Everything