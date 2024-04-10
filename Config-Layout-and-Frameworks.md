# Trainable Configuration Files

Trainable .conf files have the following prefixes which specify what type of model is trained by the config:

_train_detector\_*.conf_ - Train object detectors which put boxes or polygon around specific objects within an image.

_train_frame_classifier\_*.conf_ - Train frame classifiers with outputs covering just an entire image.

_train_reclassifier\_*.conf_ - Train a secondary classifier around detections or tracks for identifying a species label or a property about the object. Generally makes use of a pre-trained detector or tracker, but doesn't necessarily need to.

_train_tracker\_*.conf_ - Train object trackers which link or generate detections across multiple images simultaneously.

These prefix are then followed by the software framework used to generate the model. Examples include:

_*\_mmdet\_*_ - Train models using the mmdetection (mmdet) open-source project

_*\_netharn\_*_ - Train models using mmdet architecture specification but in a custom train loop with a few additions (early stopping, fusion, final evaluation)

_*\_darknet\_*_ - Train models using the darknet implementation of YOLO

_*\_tensorflow\_*_ -  Train models using Google's TensorFlow (TF) framework

Lastly, is the model architecture being trained, some (in-exhaustive) examples being:

_\_enet.conf_ or __efficientnetv2.conf_ - EfficientNetV2

_\_resnextXX.conf_ - ResNeXT50, 101 or the like

_\_casacde.conf_ - Cascade R-CNN

There are also certain pipelines which can be used to format or augment data prior to model training with the prefix train_aug_*.pipe

# Runnable Pipelines

Files in the configs/pipelines directory have the following layout

_common\_*.pipe_ - Short pipeline sub-components included by more than at least 2 other pipelines

_convert\_*.pipe_ - Converts between detection or tracking file formats

_detector\_*.pipe_ - Runs a pre-trained object detector on images or video

_tracker\_*.pipe_ - Runs a pre-trained object tracker on images or video

_filter\_*.pipe_ - Transforms images, e.g. running image enhancement or compression

_frame_classifier\_*.pipe_ - Runs a pre-trained frame classifier on images or video

_index\_*.pipe_ - Runs detectors and also databases for storing object detections, tracks, or descriptors

_measurement\_*.pipe_ - Runs detectors or trackers, and also nodes for measuring objects via stereo or monocular systems

_transcode\_*.pipe_ - Transcode video from one format to another, e.g. run compression or enhancement

_utility\_*.pipe_ - Assorted utility pipelines to assist with annotation generation in interfaces


