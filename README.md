# AI-Based PCB Solder Defect Detection System

An end-to-end deep learning pipeline for detecting and classifying solder defects on Printed Circuit Boards (PCBs) using a hybrid **YOLO + CNN architecture**.

---

## Overview

This project automates PCB inspection by combining object detection and image classification:

- **YOLO** → detects solder joint locations  
- **CNN (ResNet18)** → classifies each joint into defect categories  

The system is designed to improve reliability in manufacturing environments where manual inspection is error-prone.

---

## Defects Detected

-  Good solder joints  
-  Solder Bridges  
-  Insufficient Solder  
-  Cold Joints  
-  Non-cold / Other defects  

---

##  System Pipeline
Input Image -> YOLO (Object Detection) -> ROI Extraction (Solder Joints) -> CNN (Classification) -> Output Image with Labeled Defects


---

##  Models Used

###  YOLO Model
- Detects solder joint regions
- File: `weights/best.pt`

###  CNN Model (ResNet18)
- Classifies defects into 5 categories
- File: `weights/best_cnn.pth`

---

##  Dataset

This project uses the **SolDef_AI PCB Dataset**, a publicly available dataset for solder defect detection. (https://universe.roboflow.com/defectdetection-e5sqy/soldef_ai-for-defect-detection)

###  Original Classes
- exc_solder 
- good
- no_good 
- poor_solder 
- spike

The dataset was restructured to better align with defect categories:
- good
- solder_bridge (from exc_solder)
- insufficient_solder (from poor_solder)
- cold_joint (manually extracted from no_good)
- anomaly (remaining samples)

---

###  ROI-Based Training

Instead of training on full PCB images:

- YOLO is used to extract **Regions of Interest (ROIs)**
- CNN is trained on cropped solder joints

This improves:
- feature focus  
- model efficiency  
- classification accuracy  

---

###  Manual Annotation

Cold joints were **manually identified** since they were not explicitly labeled in the dataset.

Criteria used:
- dull surface  
- grainy texture  
- low reflectivity  

---

###  Dataset Challenges

- Class imbalance (cold joints are rare)  
- High similarity between defect types  
- Lighting and reflection variations  

---

##  Results

- **Best Validation Accuracy: ~77%**

Training progression:
- Initial: ~27%  
- Mid-training: ~60%  
- Final peak: **77%**

---
### Output
Bounding boxes around solder joints
Labels indicating defect type
Color coding:

🟢 Green → Good

🔴 Red → Defective
