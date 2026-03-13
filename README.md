# Nano3Dgait
The dataset composed of 1,455 gait sequences collected from 120 participants, in the format of 24 SMPL 3D keypoints. The samples are mostly collected in outdoor, less controlled environment with natural diversity in many external factors, including lighting, viewing angle, clothing, race, video resolution, background, and others. 

## Dataset Split
The dataset has a preset train set, validation set and test set split with the ratio of 16:4:5 with mixed subject IDs.

## File Naming
24 SMPL joints' 3D keypoints of a sequence are stored in a file with the below naming conventions:
```
subject_<ID>_<gender>_<age>_<record date in DDMMYYYY>_<view>_<sequence number>_pk
```
Each file can be opened using Python library `pickle`.

## Ethics Statement
We hereby declared that the gait data collected are solely used for research purposes and handled with care to eliminate any potential privacy issue. The dataset only made available publicly with the following information: subject IDs, record dates, subject’s age and gender information, and 3D keypoints data. Every participant of data collection was informed and asked to declare consent in providing age and gender information.
