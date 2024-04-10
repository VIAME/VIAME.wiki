# Trainable Configuration Files

Trainable .conf files have the following prefixes which specify what type of model is trained by the config:

_train_detector_*.conf_ - Train object detectors which put boxes or polygon around specific objects within an image.

_train_frame_classifier_*.conf_ - Train frame classifiers with outputs covering just an entire image.

_train_reclassifier_*.conf_ - Train a secondary classifier around detections or tracks for identifying a species label or a property about the object. Generally makes use of a pre-trained detector or tracker, but doesn't necessarily need to.

_train_tracker_*.conf_ - Train object trackers which link or generate detections across multiple images simultaneously.

These prefix are then followed by the software framework used to generate the model. Examples include:

_*_mmdet_*_ - Train models using the mmdetection (mmdet) open-source project

_*_netharn_*_ - Train models using mmdet architecture specification but in a custom train loop with a few additions (early stopping, fusion, final evaluation)

_*_darknet_*_ - Train models using the darknet implementation of YOLO

_*_tensorflow_*_ -  Train models using Google's TensorFlow (TF) framework

Lastly, is the model architecture being trained, some (in-exhaustive) examples being:

__enet.conf_ or __efficientnetv2.conf_ - EfficientNetV2

__resnextXX.conf_ - ResNeXT50, 101 or the like

__casacde.conf_ - Cascade R-CNN

There are also certain pipelines which can be used to format or augment data prior to model training with the prefix train_aug_*.pipe

# Runnable Pipelines

Files in the configs/pipelines directory have the following layout

common_*.pipe - Short pipeline sub-components included by more than at least 2 other pipelines

convert_*.pipe - Converts between detection or tracking file formats

detector_*.pipe - Runs a pre-trained object detector on images or video

tracker_*.pipe - Runs a pre-trained object tracker on images or video

filter_*.pipe - Transforms images, e.g. running image enhancement or compression

frame_classifier_*.pipe - Runs a pre-trained frame classifier on images or video

index_*.pipe - Runs detectors and also databases for storing object detections, tracks, or descriptors

measurement_*.pipe - Runs detectors or trackers, and also nodes for measuring objects via stereo or monocular systems

transcode_*.pipe - Transcode video from one format to another, e.g. run compression or enhancement

utility_*.pipe - Assorted utility pipelines to assist with annotation generation in interfaces


