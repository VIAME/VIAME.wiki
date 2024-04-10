# Trainable Configuration Files

Trainable .conf files have the following prefixes:

train_detector_*.conf - Train object detectors which put boxes or polygon around specific objects within an image.

train_frame_classifier_*.conf - Train frame classifiers with outputs covering just an entire image.

train_reclassifier_*.conf - Train a secondary classifier around detections or tracks for identifying a species label or a property about the object. Generally makes use of a pre-trained detector or tracker, but doesn't necessarily need to.

train_tracker_*.conf - Train object trackers which link or generate detections across multiple images simultaneously.

train_aug_*.pipe - Pipelines which can be run on inputs to transform either images or detections prior to model training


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


