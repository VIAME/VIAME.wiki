## Installation Instructions

To install models or add-ons, extract them (from .zip or .tar.gz), then copy them into an existing VIAME installation folder. Folder structure should match. For example, if the add-on packages contains a 'configs' folder, and the main installation also contains a 'configs' folder, they should just be merged. Some models are specific to a certain operating system (OS), while others can be used on any OS.


## Generic Add-Ons

Generic add-ons provide additional functionality that are not present in the base installation of VIAME, but can be applied to wider number of problems and are not targeting a single domain.


### SAM2 Auto and Interactive Segmentation Models

**Description:** Configuration files for automatic segmentation (for new problems or converting boxes to masks)

**Architectures/Frameworks:** PyTorch, SAM2

**Authors/Source:** Models by Meta (VIAME wrappers by Kitware)

**Version:** v1.1

[Download (All OS)](https://viame.kitware.com/api/v1/item/69c42957dc8332f478b60389/download)


### SAM3 Text Query Segmentation Models

**Description:** Vision language models useful for performing text queries for segmentation

**Architectures/Frameworks:** PyTorch, SAM3

**Authors/Source:** Models by Meta (VIAME wrappers by Kitware)

**License:** Custom, see inside of distribution or on [SAM3 github](https://github.com/facebookresearch/sam3/blob/main/LICENSE)

**Version:** v1.1

[Download (All OS)](https://viame.kitware.com/api/v1/item/69c42a6bdc8332f478b603cc/download)


### ConvNext Low-Shot Models

**Description:** Training configs useful for generating models with less training data than normal

**Architectures/Frameworks:** convnext, mmdetection with custom loss

**Authors/Source:** Kitware, DARPA

**Version:** v1.1

[Download (Linux)](https://viame.kitware.com/girder/api/v1/item/64e2c485ef791ec92a7221b2/download)


### Community Fish Detection Models

**Description:** Additional fish detection models trained for the [community fish detection](https://github.com/filippovarini/community-fish-detector) project on an aggregate of many fish projects

**Architectures/Frameworks:** PyTorch, Ultralytics-YOLO

**Authors/Source:** Filippo Varini, Dan Morris

**License:** See [Ultralytics Repo](https://github.com/ultralytics/ultralytics/blob/main/LICENSE) and included which has some restrictions against commercial use

**Version:** v1.0

[Download (All OS)](https://data.kitware.com/api/v1/item/6611cf192357cf6b55ca8ad3/download)


### Additional Fish Detection Models

**Description:** Additional models which just fish within an image (as single class detectors), including models which use or don't use motion information, and slower fusion models. These model majorly targets underwater fish. This contains models beyond the single default fish detector within VIAME, including:

_detector_fish_with_motion_1080_ - Detect fish across across automatically computed greyscale and motion channel inputs at 1080x1080 fixed resolution

_detector_fish_without_motion_640_ - Detect fish in RGB imagery subdividing the image into 640x640 segments (and also processing the full image resampled to 640x640 and processing that, then running non-max suppression on the output)

_detector_fish_without_motion_800_ - Same as above just with 800x800 sub-sampling

_detector_fish_without_motion_1920_ - Same as above just with 1920x1920 sub-sampling

_detector_fish_fusion_ - Runs 3 of the above the detectors and combines the output

**Training Data:** FishTrack23 dataset

**Architectures/Frameworks:** Mixed

**Authors/Source:** Kitware

**Version:** v1.0

[Download (All OS)](https://data.kitware.com/api/v1/item/6611cf192357cf6b55ca8ad3/download)


### Motion Detector Model

**Description:** A model aimed at detecting just moving objects within a scene

**Authors/Source:** Kitware

**Version:** v1.0

[Download (All OS)](https://viame.kitware.com/api/v1/item/627b326fea630db5587b577b/download)


### Additional Darknet YOLO Architectures

**Description:** Additional YOLO architectures for model training using the older darknet framework

**Architectures/Frameworks:** Darknet / YOLO-v4, YOLO-v4-csp, YOLO-v7-s

**Authors/Source:** Darknet (Alexey B fork)

**Version:** v1.0

[Download (All OS)](https://data.kitware.com/api/v1/item/656fd7b6dfc0e5d60cffa247/download)


## Default Models

Default models are included in the base install of VIAME, but are relisted on this page for visibility and for potential download outside of a full VIAME installation.


### Fish Detector

**Description:** A detection model aimed at detecting fish in an image without additional species labels. This is packaged in VIAME by default. This model majorly targets underwater fish.

**Authors/Source:** Kitware

**Training Data:** FishTrack23 dataset

**Architectures/Frameworks:** NetHarn / MMDetection / Cascade R-CNN

**Version:** v1.6

[Download (All OS)](https://data.kitware.com/api/v1/item/660a2e5aaa5c8de3874c4160/download)


### Generic Object Detector

**Description:** A detection model aimed at putting boxes around arbitrary objects in the scene without any additional labels. This is packaged in VIAME by default.

**Authors/Source:** Kitware

**Architectures/Frameworks:** Darknet / YOLOv4-CSP

**Version:** v1.5

[Download (All OS)](https://data.kitware.com/api/v1/item/626e05b54acac99f425acc46/download)


## Problem-Specific Models

This list contains models people have developed for specific domains and target species. They are not packaged within the VIAME base installers.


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


### Sea Lion Models

**Description:** Detects sea lions from high resolution aerial surveys

**Species:** Steller Sea Lions, Fur Seals

**Authors:** NOAA AKFSC MML

**Version:** v2.11

[Download (All OS)](https://viame.kitware.com/api/v1/item/64e391660ee78064c384dbb9/download)


### SEFSC 100-200 Class Fish Models

**Description:** Detects, tracks, and classifies a large number (~140) of fish species, mostly in the Gulf of Mexico

**Species:** Multiple

**Authors:** NOAA SEFSC, Kitware

**Version:** v2.5.5

[Download (All OS) v2.5](https://viame.kitware.com/api/v1/file/69cea9e2dc8332f478b87605/download)

[Download (All OS) v2.4](https://viame.kitware.com/api/v1/item/627b32b1994809b024f207a7/download)
