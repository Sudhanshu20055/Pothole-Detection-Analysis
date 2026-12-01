# RoadSense – Pothole Detection Analysis

A Computer Vision and Deep Learning based project that detects potholes in road images using YOLOv8s, enhances image quality using OpenCV, estimates pothole severity, and generates downloadable PDF reports.

## Project Overview

RoadSense is an intelligent pothole detection system designed to identify and analyze potholes from road images. It uses a fine-tuned YOLOv8s object detection model along with LAB color space and CLAHE-based image enhancement to improve local image contrast.

The system provides an interactive Gradio interface where users can upload road images, view detected potholes, analyze their confidence scores and approximate severity, and download PDF reports.

## Key Features

- **Pothole Detection:** Detects and localizes potholes using YOLOv8s.
- **Image Enhancement:** Applies LAB color conversion and CLAHE to improve local contrast.
- **Severity Estimation:** Categorizes detected potholes into Mild, Moderate, and Severe based on bounding-box area percentage.
- **Detection Analysis:** Displays pothole count, bounding boxes, and confidence scores.
- **PDF Report Generation:** Generates downloadable reports containing detection and severity information.
- **Interactive Interface:** Provides an easy-to-use Gradio web interface.

## Technologies Used

- **Programming Language:** Python
- **Deep Learning:** YOLOv8s, PyTorch
- **Computer Vision:** OpenCV
- **Numerical Processing:** NumPy
- **Interface:** Gradio
- **PDF Generation:** ReportLab
- **Development Environment:** Google Colab
- **GPU:** NVIDIA Tesla T4

## Dataset

The project uses the **Potholes Detection YOLOv8** dataset from Kaggle.

**Original Dataset Source:**  
https://www.kaggle.com/datasets/anggadwisunarto/potholes-detection-yolov8

The complete dataset is not included in this GitHub repository due to its size. It is available as a downloadable ZIP archive.

**Google Drive Dataset:** [Download Dataset (archive.zip)](PASTE_YOUR_GOOGLE_DRIVE_LINK_HERE)

### Dataset Details

| Description | Details |
|---|---|
| Training Images | 1,586 |
| Validation Images | 396 |
| Total Images | 1,982 |
| Classes | 1 (Pothole) |
| Annotation Format | YOLO |

### Dataset Structure

After downloading and extracting `archive.zip`, the dataset follows this structure:

```text
RoadSense/
├── train/
│   ├── images/
│   └── labels/
│
└── valid/
    ├── images/
    └── labels/
```

## Project Workflow

1. **Dataset Preparation:** Load labelled pothole images and prepare training and validation data.
2. **Image Preprocessing:** Convert images into LAB color space and apply CLAHE to enhance local contrast.
3. **Model Training:** Fine-tune the pretrained YOLOv8s model on the pothole dataset.
4. **Pothole Detection:** Predict pothole locations using bounding boxes and confidence scores.
5. **Severity Estimation:** Calculate bounding-box area percentage and assign approximate severity levels.
6. **Report Generation:** Display detection results through Gradio and generate downloadable PDF reports.

## Image Preprocessing

The system uses LAB color space and Contrast Limited Adaptive Histogram Equalization (CLAHE).

**Preprocessing Steps:**

1. Convert the input image from RGB/BGR to LAB color space.
2. Separate the L (Lightness), A and B channels.
3. Apply CLAHE to the L channel.
4. Merge the enhanced channels.
5. Convert the processed image back and pass it to YOLOv8s for detection.

**CLAHE Configuration:**
- Clip Limit: 2.0
- Tile Grid Size: 8 × 8

## Model Training Configuration

| Parameter | Configuration |
|---|---|
| Model | YOLOv8s |
| Pretrained Weights | yolov8s.pt |
| Epochs | 20 |
| Image Size | 640 × 640 |
| Batch Size | 8 |
| Patience | 8 |
| Training Platform | Google Colab |
| GPU | NVIDIA Tesla T4 |
| Confidence Threshold | 0.25 |

The best-performing trained weights are saved as `best.pt`.

## Model Evaluation Results

The model was evaluated on the validation dataset.

| Evaluation Metric | Score |
|---|---:|
| Precision | 76.70% |
| Recall | 68.49% |
| mAP@0.50 | 77.30% |
| mAP@0.50:0.95 | 50.43% |

## Pothole Severity Estimation

The system estimates pothole severity using the percentage of image area occupied by each predicted bounding box.

**Formula:**

```text
Area Percentage =
(Bounding Box Area / Total Image Area) × 100
```

### Severity Categories

| Severity | Area Percentage |
|---|---|
| Mild | Below 1% |
| Moderate | 1% to below 4% |
| Severe | 4% or above |

**Note:** Severity is an approximate image-area-based estimation. It does not measure actual pothole depth or physical road damage.

## Project Results

The training process generates several evaluation and visualization outputs:

- Training and validation loss graphs.
- Precision and recall curves.
- F1-score curve.
- Confusion matrix.
- Training batch visualizations.
- Validation prediction images.

These outputs are available in the `runs/train/` directory.

## Application Interface

The Gradio interface allows users to:

- Upload road images.
- View original and enhanced images.
- View pothole detections with bounding boxes.
- Check total pothole count.
- View confidence scores.
- Analyze approximate severity.
- Download PDF analysis reports.

ReportLab is used to generate PDF reports.

## Installation and Execution

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd RoadSense
```

### 2. Install Dependencies

```bash
pip install ultralytics opencv-python numpy gradio reportlab pillow matplotlib
```

### 3. Download the Dataset

Download `archive.zip` from the Google Drive dataset link provided above.

Extract the dataset and arrange the folders as described in the Dataset Structure section.

### 4. Open the Notebook

Open `code_pothole_detection.ipynb` in Google Colab.

### 5. Configure Dataset and Model Paths

Update the Google Drive paths in the notebook according to your folder structure.

### 6. Train the Model

Run the training cells to fine-tune YOLOv8s using the prepared dataset.

### 7. Run Pothole Detection

Load the trained `best.pt` weights and execute the Gradio application cells to analyze road images and generate PDF reports.

**Note:** The notebook was developed for Google Colab. Dataset and model paths must be configured before execution. The trained model weights are not included in this repository.

## Limitations

- Detection performance can be affected by shadows, rain, glare, and road textures.
- Very small, distant, or blurred potholes may be missed.
- Similar-looking road patches may produce false detections.
- Bounding-box area depends on camera distance and viewing angle.
- A single 2D image cannot determine actual pothole depth.

## Future Scope

- Expand the dataset with more diverse road conditions.
- Explore instance segmentation and depth estimation.
- Extend detection to video with object tracking.
- Integrate GPS-based pothole location mapping.
- Explore permanent deployment for road monitoring.

## References

- Ultralytics YOLOv8 Documentation: https://docs.ultralytics.com/
- OpenCV Documentation: https://docs.opencv.org/
- Gradio Documentation: https://www.gradio.app/docs
- Kaggle Potholes Detection YOLOv8 Dataset: https://www.kaggle.com/datasets/anggadwisunarto/potholes-detection-yolov8

---

**Project:** RoadSense – Pothole Detection Analysis  
**Domain:** Computer Vision and Image Processing  
**Institute:** Jaypee Institute of Information Technology, Noida
