# Trainable Configuration Files

Trainable .conf files have the following prefixes which specify what type of model is trained by the config:

train_detector_*.conf - Train object detectors which put boxes or polygon around specific objects within an image.

train_frame_classifier_*.conf - Train frame classifiers with outputs covering just an entire image.

train_reclassifier_*.conf - Train a secondary classifier around detections or tracks for identifying a species label or a property about the object. Generally makes use of a pre-trained detector or tracker, but doesn't necessarily need to.

train_tracker_*.conf - Train object trackers which link or generate detections across multiple images simultaneously.

These prefix are then followed by the software framework used to generate the model. Examples include:

*_mmdet_*: Train models using the mmdetection (mmdet) open-source project

*_netharn_*: Train models using mmdet architecture specification but in a custom train loop with a few additions (early stopping, fusion, final evaluation)

*_darknet_*: Train models using the darknet implementation of YOLO

*_tensorflow_*:  Train models using Google's TensorFlow (TF) framework

Lastly, is the model architecture being trained, some (in-exhaustive) examples being:

_enet.conf or _efficientnetv2.conf: EfficientNetV2

_resnextXX.conf: ResNeXT50, 101 or the like

_casacde.conf: Cascade R-CNN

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


