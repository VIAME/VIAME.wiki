## Installation Instructions

To install models or add-ons on the Desktop version, extract them (from .zip or .tar.gz), then copy them into an existing VIAME installation folder. Folder structure should match. For example, if the add-on packages contains a 'configs' folder, and the main installation also contains a 'configs' folder, they should just be merged. Some models are specific to a certain operating system (OS), while others can be used on any OS.


## Default Models

Default models are included in the base install of VIAME, but are relisted on this page for download outside of a full installation.


### Fish Detector and Tracker

**Description:** A detection and tracking model aimed at detecting fish in video without additional species labels. This is packaged in VIAME by default. This model majorly targets underwater fish from roughly stationary video cameras, and optionally uses motion in conjunction with input pixels. Both motion and single frame detectors are released in the package. Simultaneously, there are both box and segmentation models.

**Authors/Source:** Matt Dawkins, Kitware

**Training Data:** FishTrack23 dataset

**Architectures/Frameworks:** PyTorch, RF-DETR

**Version:** v2.1

[Download (All OS)](https://viame.kitware.com/api/v1/item/6a75367956d7c3abbe88932b/download)


### Generic Object Proposer

**Description:** A detection model aimed at putting boxes around arbitrary objects in the scene without any additional labels. Only a 1-class 'Generic Object Proposal' label is output.

**Authors/Source:** Kitware

**Architectures/Frameworks:** PyTorch, RF-DETR

**Version:** v2.0

[Download (All OS)](https://viame.kitware.com/api/v1/item/6a76362456d7c3abbe88fd9a/download)


## Additional Generic Add-Ons

Generic add-ons provide additional functionality that are not present in the base installation of VIAME, but can be applied to wider number of problems and are not targeting a single domain.


### SAM2 Auto and Interactive Segmentation Models

**Description:** Configuration files for automatic segmentation (for new problems or converting boxes to masks)

**Architectures/Frameworks:** PyTorch, SAM2

**Authors/Source:** Model by Meta, interactive component by KW

**Version:** v1.1

[Download (All OS)](https://viame.kitware.com/api/v1/item/69c42957dc8332f478b60389/download)


### SAM3 Text Query Segmentation and Tracking Models

**Description:** Vision language models useful for performing text queries for segmentation and tracking. Additional contains high-level fish and animal kingdom detectors. 

**Architectures/Frameworks:** PyTorch, SAM3

**Authors/Source:** Meta

**License:** Custom, see inside of distribution or on [SAM3 github](https://github.com/facebookresearch/sam3/blob/main/LICENSE)

**Version:** v1.1

[Download (All OS)](https://drive.google.com/file/d/1Oe-2xvuPsbPiySUn4etkvI0Na5RNjkAf/view?usp=drive_link)


### Community Fish Detection Models

**Description:** Additional fish detection models trained for the [community fish detection](https://github.com/filippovarini/community-fish-detector) project on an aggregate of many fish projects

**Architectures/Frameworks:** PyTorch, RF-DETR, Ultralytics-YOLO

**Authors/Source:** Filippo Varini, Dan Morris, Sonny Burniston, Oceane Boulais, Kevin Barnard, Laura Chrobak, Alexander Merdian-Tarko, Devi Ayyagari, Mona Dhiflaoui, Joshua Chen, Gerard Calvo Bartra

**License:** See [Ultralytics Repo](https://github.com/ultralytics/ultralytics/blob/main/LICENSE) and included which has some restrictions against commercial use

**Version:** v1.0

[Download (All OS)](https://viame.kitware.com/api/v1/item/6a7536765584f7704ef009b6/download)


### ConvNext Low-Shot Models

**Description:** Training configs useful for generating models with less training data than normal

**Architectures/Frameworks:** convnext, mmdetection with custom loss

**Authors/Source:** Kitware, DARPA

**Version:** v1.1

[Download (Linux)](https://viame.kitware.com/girder/api/v1/item/64e2c485ef791ec92a7221b2/download)


### Additional Darknet YOLO Architectures

**Description:** Additional YOLO architectures for model training using the older darknet framework

**Architectures/Frameworks:** Darknet / YOLO-v4, YOLO-v4-csp, YOLO-v7-s

**Authors/Source:** Darknet (Alexey B fork)

**Version:** v1.0

[Download (All OS)](https://data.kitware.com/api/v1/item/656fd7b6dfc0e5d60cffa247/download)


## Problem-Specific Models

This list contains models people have developed for specific domains and target species. They are not packaged within the VIAME base installers.


### Sea Lion Models

**Description:** Detects sea lions from high resolution aerial surveys

**Species:** Steller Sea Lions, Fur Seals

**Authors:** Kitware, NOAA AKFSC MML

**Version:** v3.2

[Download (All OS)](https://viame.kitware.com/api/v1/file/6a6387e9bc0a57110860881b/download)


### Gulf Fish Identification Track (GFIT) Fish Tracking and Classifiers

**Description:** Detects, tracks, and classifies a large number (~150) of fish species, mostly in the Gulf of Mexico

**Species:** Multiple

**Authors:** NOAA SEFSC, Kitware

**Version:** v3.0

[Download (All OS) v3.0](https://viame.kitware.com/api/v1/item/6a834a1081ad96f0843ab077/download)

[Download (All OS) v2.5](https://viame.kitware.com/api/v1/item/69f0e2f521b2f31e1c6bfbd4/download)


### Arctic Seals

**Description:** YOLO models for detecting seals in the Arctic

**Species:** Ringed Seals, Bearded Seals

**Authors:** NOAA AKFSC Marine Mammals Lab, Yuval B, Microsoft, Kitware

**Version:** v1.0.10

[Download (Windows)](https://data.kitware.com/api/v1/item/5e30b8ffaf2e2eed3545bff6/download), [Download (Linux)](https://data.kitware.com/api/v1/item/5e30b283af2e2eed3545a888/download) 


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

**Version:** v2.4

[Download (Linux)](https://viame.kitware.com/girder/api/v1/file/685eecb7a2df48d3c1ae8bfb/download)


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