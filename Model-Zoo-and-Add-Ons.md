## Installation Instructions

To install models or add-ons, extract them (from .zip or .tar.gz), then copy them into an existing VIAME installation folder. Folder structure should match. For example, if the add-on packages contains a 'configs' folder, and the main installation also contains a 'configs' folder, they should just be merged. Some models are specific to a certain operating system (OS), while others can be used on any OS.

## Generic Add-Ons

Generic add-ons provide additional functionality that  that can be applied to wider number of problems. These are detailed on this page. Lastly are default models, which are included in the base install of VIAME, but are relisted on this page for visibility and for potential download independent of a full VIAME installation.

### ConvNext Low-Shot Models - [All OS](https://viame.kitware.com/girder/api/v1/item/64e2c485ef791ec92a7221b2/download)

**Description:** Training configs useful for generating models with less training data than normal

**Architectures/Frameworks:** convnext, mmdetection with custom loss

**Authors/Source:** Kitware, DARPA

**Version:** v1.1


### Additional YOLO Architectures - [All OS](https://data.kitware.com/api/v1/item/656fd7b6dfc0e5d60cffa247/download)

**Description:** Additional YOLO architectures for model training

**Architectures/Frameworks:** Darknet / YOLO-v4, YOLO-v4-csp, YOLO-v7-s

**Authors/Source:** Darknet (Alexey B fork)

**Version:** v1.0


### Motion Detector Model - [All OS](https://viame.kitware.com/api/v1/item/627b326fea630db5587b577b/download)

**Description:** A model aimed at detecting just moving objects within a scene

**Authors/Source:** Kitware

**Version:** v1.0

## Default Models

Default models are included in the base install of VIAME, but are relisted on this page for visibility and for potential download outside of a full VIAME installation.

### Fish Detector - [All OS](https://data.kitware.com/api/v1/item/660a2e5aaa5c8de3874c4160/download)

**Description:** A detection model aimed at detecting fish in an image without additional species labels. This is packaged in VIAME by default.

**Authors/Source:** Kitware

**Training Data:** FishTrack23 dataset

**Architectures/Frameworks:** NetHarn, MMDetection / Cascade R-CNN

**Version:** v1.6

### Generic Object Detector - [All OS](https://data.kitware.com/api/v1/item/626e05b54acac99f425acc46/download)

**Description:** A detection model aimed at putting boxes around arbitrary objects in the scene without any additional labels. This is packaged in VIAME by default.

**Authors/Source:** Kitware

**Architectures/Frameworks:** Darknet / YOLOv4-CSP

**Version:** v1.5


## Problem-Specific Models

This list contains models people have developed for specific domains and target species. They are not packaged within the VIAME base installers.

### Arctic Seals - [Windows](https://data.kitware.com/api/v1/item/5e30b8ffaf2e2eed3545bff6/download), [Linux](https://data.kitware.com/api/v1/item/5e30b283af2e2eed3545a888/download) 

**Description:** YOLO models for detecting seals in the Arctic

**Species:** Ringed Seals, Bearded Seals

**Authors:** NOAA AKFSC Marine Mammals Lab, Yuval B, Microsoft, Kitware

**Version:** v1.0.10


### EM Tuna Detectors - [All OS](https://viame.kitware.com/api/v1/item/627b326cc4da86e2cd3abb5b/download)

**Description:** Detects tuna and tuna heads/tails from public electronic monitoring data (FishNet)

**Species:** 

**Authors:** NOAA PIFSC

**Version:** v1.0

### HabCam Models - [Linux](https://viame.kitware.com/api/v1/item/645a7f6d4c19222431de7953/download)

**Description:** Detects scallops, skates, and flatfish. Also contains background (substrate) classifiers, and optional subcategories of scallops (swimming, buried, alive vs dead). Trained on a sensor with color imagery pointing roughly straight down at the benthic sea floor.

**Species:** Atlantic Sea Scallop (placopecten magellanicus), Skates, Flatfish

**Authors:** Kitware, Coonamesett Farm Foundation, NOAA NEFSC

**Version:** v2.2

### MOUSS Deep 7 Bottomfish Models - [All OS](https://viame.kitware.com/api/v1/item/627b3282c4da86e2cd3abb5d/download)

**Description:** Detect, track, and classify the Hawaiian Deep 7 bottomfish from underwater optical black and white video

**Species:** Ehu (squirrelfish snapper, etelis carbunculus), Gindai (Brigham's snapper, pristipomoides zonatus), Hapuʻupuʻu (Seale's grouper, Hawaiian grouper, hyporthodus quernus), Kalekale (Von Siebold's snapper, pristipomoides sieboldii), Lehi (silverjaw snapper, aphareus rutilans), Onaga (longtail snapper, etelis coruscans)

**Authors:** NOAA PIFSC, Kitware

**Version:** v2.1

### Penguin Head FF Models - [All OS](https://viame.kitware.com/api/v1/item/627b3289ea630db5587b577d/download)

**Description:** Classifies the viewpoint of penguins using imagery from head mounted cameras

**Species:** Krill, Penguins

**Authors:** NOAA SWFSC

**Version:** v1.1

### Sea Lion Models - [All OS](https://viame.kitware.com/api/v1/item/64e391660ee78064c384dbb9/download)

**Description:** Detects sea lions from high resolution aerial surveys

**Species:** Steller Sea Lions, Fur Seals

**Authors:** NOAA AKFSC MML

**Version:** v2.11


### SEFSC 100-200 Class Fish Models - [All OS](https://viame.kitware.com/api/v1/item/627b32b1994809b024f207a7/download) 

**Description:** Detects, tracks, and classifies a large number (~140) of fish species, mostly in the Gulf of Mexico

**Species:** Multiple

**Authors:** NOAA SEFSC, Kitware

**Version:** v2.4.3
