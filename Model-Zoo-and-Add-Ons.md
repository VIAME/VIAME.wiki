## Installation Instructions

To install models or add-ons on the Desktop version, extract them (from .zip or .tar.gz), then copy them into an existing VIAME installation folder. Folder structure should match. For example, if the add-on packages contains a 'configs' folder, and the main installation also contains a 'configs' folder, they should just be merged. Some models are specific to a certain operating system (OS), while others can be used on any OS.


## Default Models

Default models are included in the base install of VIAME, but are relisted on this page for download outside of a full installation.


### Fish Detector and Tracker

**Description:** A detection and tracking model aimed at detecting fish in video without additional species labels. This is packaged in VIAME by default. This model majorly targets underwater fish from roughly stationary video cameras, and optionally uses motion in conjunction with input pixels. Both motion and single frame detectors are released in the package. Simultaneously, there are both box and segmentation models.

**Authors/Source:** Matt Dawkins, Kitware

**Training Data:** FishTrack23 dataset

**Architectures/Frameworks:** PyTorch, RF-DETR

**Version:** v2.7

[Download (All OS)](https://viame.kitware.com/api/v1/item/6b201250d6733b955bc4aa03/download)


### Generic Object Proposer

**Description:** A detection model aimed at putting boxes around arbitrary objects in the scene without any additional labels. Only a 1-class 'Generic Object Proposal' label is output.

**Authors/Source:** Kitware

**Architectures/Frameworks:** PyTorch, RF-DETR

**Version:** v2.3

[Download (All OS)](https://viame.kitware.com/api/v1/item/6b20124b4817bb0927090629/download)


## Additional Generic Add-Ons

Generic add-ons provide additional functionality that are not present in the base installation of VIAME, but can be applied to wider number of problems and are not targeting a single domain.


### SAM2 Auto and Interactive Segmentation Models

**Description:** Configuration files for automatic segmentation (for new problems or converting boxes to masks)

**Architectures/Frameworks:** PyTorch, SAM2

**Authors/Source:** Model by Meta, interactive component by KW

**Version:** v1.3

[Download (All OS)](https://viame.kitware.com/api/v1/item/6ab57103f5210eb39c11f26a/download)


### SAM3 Text Query Segmentation and Tracking Models

**Description:** Vision language models useful for performing text queries for segmentation and tracking. Additional contains high-level fish and animal kingdom detectors. 

**Architectures/Frameworks:** PyTorch, SAM3

**Authors/Source:** Meta

**License:** Custom, see inside of distribution or on [SAM3 github](https://github.com/facebookresearch/sam3/blob/main/LICENSE)

**Version:** v3.2

[Download (All OS)](https://drive.google.com/file/d/1EtWe2yRjYrCaRWhwPsx40N2jIul02iZ7/view?usp=sharing)


### RF-DETR Seed Models

**Description:** COCO-pretrained RF-DETR weights (large, nano, and segmentation-large) that the RF-DETR training configs start from. Installing this pack means training does not need to download them at run time.

**Architectures/Frameworks:** PyTorch, RF-DETR

**Authors/Source:** Roboflow

**License:** Apache 2.0

**Version:** v1.2

[Download (All OS)](https://viame.kitware.com/api/v1/item/6b201256d6733b955bc4aa05/download)


### DEIMv2 Seed Models

**Description:** COCO-pretrained DEIMv2 weights (DINOv3 backbone, X size) that the DEIMv2 training configs start from. Installing this pack means training does not need to download them at run time.

**Architectures/Frameworks:** PyTorch, DEIMv2

**Authors/Source:** Intellindust

**License:** Apache 2.0, see the [VIAME DEIMv2 fork](https://github.com/VIAME/DEIMv2/blob/viame/main/LICENSE). These weights and the code VIAME builds predate DEIMv2's August 2026 license change. Newer DEIMv2 releases are under the more limited [DEIMv2 License](https://github.com/Intellindust-AI-Lab/DEIMv2/blob/master/LICENSE.md), which allows non-commercial use only, so users who switch to a more recent version are bound by it instead.

**Version:** v1.0

[Download (All OS)](https://viame.kitware.com/api/v1/item/6b20125a4817bb092709062d/download)


### Community Fish Detection Models

**Description:** Additional fish detection models trained for the [community fish detection](https://github.com/filippovarini/community-fish-detector) project on an aggregate of many fish projects

**Architectures/Frameworks:** PyTorch, RF-DETR, Ultralytics-YOLO

**Authors/Source:** Filippo Varini, Dan Morris, Sonny Burniston, Oceane Boulais, Kevin Barnard, Laura Chrobak, Alexander Merdian-Tarko, Devi Ayyagari, Mona Dhiflaoui, Joshua Chen, Gerard Calvo Bartra

**License:** See [Ultralytics Repo](https://github.com/ultralytics/ultralytics/blob/main/LICENSE) and included which has some restrictions against commercial use

**Version:** v1.2

[Download (All OS)](https://viame.kitware.com/api/v1/item/6aa0783b991892abb723e28c/download)


### Fast Foundation Stereo Models

**Description:** Fast Foundation Stereo disparity estimation exported to ONNX, with an optional TensorRT engine, for interactive stereo measurement and the measure-from-annotations pipelines in DIVE. Ships 0.25x and 0.50x service-scale variants for smaller GPUs.

**Architectures/Frameworks:** ONNX, TensorRT, Foundation Stereo

**Authors/Source:** Foundation Stereo by NVIDIA, VIAME export and pipelines by Kitware

**Version:** v1.1

[Download (All OS)](https://viame.kitware.com/api/v1/item/6ab570fbf5210eb39c11f266/download)


### DINO Stereo Point Matching Models

**Description:** DINOv2 features that pre-select candidates for normalized cross-correlation matching along the epipolar line, for interactive stereo point matching and measurement from annotations. Requires a GPU.

**Architectures/Frameworks:** PyTorch, DINOv2

**Authors/Source:** DINOv2 by Meta, matching pipelines by Kitware

**Version:** v1.0

[Download (All OS)](https://viame.kitware.com/api/v1/item/6aaa0fd5e4e84dbe3cb5b40d/download)


### Camera Alignment Models

**Description:** MINIMA-LoFTR cross-spectral matcher used to register two- and three-camera rigs, pooling one homography per camera pair over many frames and writing a DIVE camera registration with per-frame observations and quality statistics.

**Architectures/Frameworks:** PyTorch, MINIMA, LoFTR

**Authors/Source:** MINIMA and LoFTR authors, registration pipelines by Kitware

**Version:** v1.3

[Download (All OS)](https://viame.kitware.com/api/v1/item/6aa07873991892abb723e293/download)


### SRNN Appearance Tracker Models

**Description:** Siamese RNN multi-object tracker, a modified "Tracking the Untrackable" implementation trained on assorted fish data. The pack's common tracker keeps ByteTrack as the default and exposes SRNN as a selectable tracker in DIVE, along with a training config for new SRNN models.

**Architectures/Frameworks:** PyTorch

**Authors/Source:** Kitware

**Version:** v1.1

[Download (All OS)](https://viame.kitware.com/api/v1/item/6ab571122d17596fb9c5d3c3/download)


### SiamMask and SiamRPN++ Short-Term Trackers

**Description:** Single-object short-term trackers used to track user selections in DIVE, with SiamMask (box and mask) and SiamRPN++ (box only) models plus training configs for both.

**Architectures/Frameworks:** PyTorch

**Authors/Source:** Kitware/PYSOT

**Version:** v1.3

[Download (All OS)](https://viame.kitware.com/api/v1/item/6ab5710ef5210eb39c11f26d/download)


### ConvNext Low-Shot Models

**Description:** Training configs useful for generating models with less training data than normal, with the ConvNeXt XL cascade baseline they start from. Also carries the DARPA LEARN novelty detection pipelines (ReMax over ConvNeXt and DINO xView detectors), the unsupervised MaskCut segmenter, and a 10-shot CutLER example detector.

**Architectures/Frameworks:** convnext, mmdetection with custom loss, DINO, CutLER, MaskCut, ReMax

**Authors/Source:** Kitware, DARPA

**Version:** v1.3

[Download (Linux)](https://viame.kitware.com/api/v1/item/6ab585402d17596fb9c5d44a/download)


### Additional Darknet YOLO Architectures

**Description:** Every Darknet training config in VIAME with the network definitions and seed weights they start from, for training YOLO models with the older darknet framework. Training through Darknet is fairly deprecated.

**Architectures/Frameworks:** Darknet / YOLO-v4-csp-s, YOLO-v4-csp-m, YOLO-v7-s

**Authors/Source:** Darknet (Alexey B fork)

**Version:** v1.0

[Download (All OS)](https://viame.kitware.com/api/v1/item/6ab57a7ff5210eb39c11f2af/download)


## Problem-Specific Models

This list contains models people have developed for specific domains and target species. They are not packaged within the VIAME base installers.


### Sea Lion Models

**Description:** Detects sea lions from high resolution aerial surveys

**Species:** Steller Sea Lions, Fur Seals

**Authors:** Kitware, NOAA AKFSC MML

**Version:** v3.5

[Download (All OS)](https://viame.kitware.com/api/v1/item/6b20124a4817bb0927090627/download)


### Gulf Fish Identification Track (GFIT) Trackers and Classifiers

**Description:** Detects, tracks, and classifies a large number (~150) of fish species, mostly in the Gulf of Mexico

**Species:** Multiple

**Authors:** NOAA SEFSC, Kitware

**Version:** v3.0

[Download (All OS) v3.0](https://viame.kitware.com/api/v1/item/6aaa0d09e4e84dbe3cb5b409/download)

[Download (All OS) v2.5](https://viame.kitware.com/api/v1/item/69f0e2f521b2f31e1c6bfbd4/download)


### Arctic Seals

**Description:** YOLO models for detecting seals in the Arctic

**Species:** Ringed Seals, Bearded Seals

**Authors:** NOAA AKFSC Marine Mammals Lab, Yuval B, Microsoft, Kitware

**Version:** v1.12

[Download (All OS)](https://viame.kitware.com/api/v1/item/6ab570e72d17596fb9c5d3b7/download)


### EM Tuna Detectors

**Description:** Detects tuna and tuna heads/tails from public electronic monitoring data (FishNet) above water, from cameras on fishing vessels

**Species:** 

**Authors:** NOAA PIFSC

**Version:** v1.0

[Download (All OS)](https://viame.kitware.com/api/v1/item/627b326cc4da86e2cd3abb5b/download)


### HabCam Models

**Description:** Detects scallops, skates, and flatfish. Also contains background (substrate) classifiers, and optional subcategories of scallops (swimming, buried, alive vs dead). Trained on a sensor with color imagery pointing roughly straight down at the benthic sea floor.

**Species:** Atlantic Sea Scallop (placopecten magellanicus), Skates, Flatfish

**Authors:** Kitware, Coonamesett Farm Foundation, NOAA NEFSC

**Version:** v2.8

[Download (All OS)](https://viame.kitware.com/api/v1/item/6aa07a7b32a37c12f2fa53b1/download)


### MOUSS Deep 7 Bottomfish Models

**Description:** Detect, track, and classify the Hawaiian Deep 7 bottomfish from underwater optical black and white video

**Species:** Ehu (squirrelfish snapper, etelis carbunculus), Gindai (Brigham's snapper, pristipomoides zonatus), Hapuʻupuʻu (Seale's grouper, Hawaiian grouper, hyporthodus quernus), Kalekale (Von Siebold's snapper, pristipomoides sieboldii), Lehi (silverjaw snapper, aphareus rutilans), Onaga (longtail snapper, etelis coruscans)

**Authors:** NOAA PIFSC, Kitware

**Version:** v2.1

[Download (All OS)](https://viame.kitware.com/api/v1/item/627b3282c4da86e2cd3abb5d/download)


### Penguin Head FF Models

**Description:** Classifies the viewpoint of penguins using imagery from head mounted cameras

**Species:** Krill, Penguins

**Authors:** NOAA SWFSC

**Version:** v1.1

[Download (All OS)](https://viame.kitware.com/api/v1/item/627b3289ea630db5587b577d/download)


### SWFSC Aerial Penguin Models

**Description:** Detects penguins in aerial imagery captured from fixed-wing aircraft and drones

**Species:** Penguins

**Authors:** NOAA SWFSC, Kitware

**Version:** v1.1

[Download (All OS)](https://viame.kitware.com/api/v1/item/615bc7aa7e5c13a5bb9af7a7/download)


### Grouper Moon Models

**Description:** Detection and tracking models developed for the Grouper Moon project's underwater video of spawning aggregations

**Species:** Nassau Grouper

**Authors:** Grouper Moon Project, Kitware

**Version:** v1.0

[Download (All OS)](https://viame.kitware.com/api/v1/item/68001795334bc54295c78afd/download)
