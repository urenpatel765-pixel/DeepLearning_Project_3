# 🚀 Classical Image Processing & Deep Learning-Based Computer Vision

<p align="center">
  <img src="https://img.shields.io/badge/Project-Deep%20Learning-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-green?style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/YOLOv8-Object%20Detection-red?style=for-the-badge" />
</p>

<p align="center">
  <b>Exploring the power of Computer Vision through Image Processing, Face Detection, Object Detection, and Real-Time AI.</b>
</p>

---

## 📌 About The Project

This project explores **Classical Image Processing and Deep Learning-Based Computer Vision** through five practical tasks.

It combines traditional image processing techniques with modern deep learning models to understand how computers can interpret, analyze, and detect visual information.

The project covers image morphology, bitwise operations, image histograms, YuNet face detection, YOLOv8 object detection, and an integrated real-time computer vision pipeline.

🎯 **Main Objective:** To understand and implement computer vision techniques using Python, OpenCV, and deep learning models.

---

## 🧠 Project Modules

### 🔹 Task 1: Morphological Image Processing

Exploring fundamental morphological operations used to process and analyze binary images.

- Image acquisition and preprocessing
- Grayscale conversion and image binarization
- Erosion and Dilation
- Opening and Closing
- Kernel shape and size comparison
- Practical analysis of morphological operations

### 🔹 Task 2: Bitwise Operations & Image Histograms

Understanding how pixel-level operations and intensity distributions help in image processing.

- Bitwise AND, OR, XOR, and NOT
- Region of Interest (ROI) extraction
- Image masking and watermark compositing
- Grayscale histogram analysis
- RGB/BGR channel histogram visualization
- Brightness and contrast adjustment

### 🔹 Task 3: Face Detection Using YuNet

Implementing a lightweight deep learning-based face detector using OpenCV YuNet.

- YuNet ONNX model integration
- Static image face detection
- Face bounding boxes and confidence scores
- Facial landmark detection
- Confidence threshold comparison
- Real-time webcam face detection
- YuNet model analysis and applications

### 🔹 Task 4: Object Detection Using YOLOv8

Implementing object detection using the YOLOv8 Nano model.

- YOLOv8 model initialization
- Pre-trained COCO dataset model
- Static image object detection
- Real-time webcam object detection
- Confidence threshold experiments
- IoU and Non-Maximum Suppression (NMS) analysis
- Class-wise object detection counts
- Performance visualization

### 🔹 Task 5: Integrated Computer Vision Pipeline

Combining YuNet and YOLOv8 into a single real-time computer vision system.

- Face detection using YuNet
- Object detection using YOLOv8
- Combined detection on the same webcam frame
- Optional morphological preprocessing
- Face and object bounding-box visualization
- Performance benchmarking
- FPS and processing-time comparison

**🎨 Detection Color Convention**

| Detection Model | Bounding Box Color |
|---|---|
| 🟢 YuNet | Green – Face Detection |
| 🔴 YOLOv8 | Red – Object Detection |

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| 🐍 Python | Core Programming Language |
| 👁️ OpenCV | Image Processing and Computer Vision |
| 🧠 YuNet | Face Detection |
| 🚀 YOLOv8 | Object Detection |
| 📊 NumPy | Numerical and Array Operations |
| 📈 Matplotlib | Data Visualization |
| 🗂️ Pandas | Data Handling and Experiment Reports |
| 📓 Jupyter Notebook | Development and Execution |
| 🔗 ONNX | YuNet Model Format |
| 📷 Webcam | Real-Time Detection |

---

## 📂 Project Structure

```text
Deep_Learning_Project_3/
│
├── 📓 Deep_Learning_Project_3.ipynb
│
├── 🌐 CV_PR3.html
│
├── 📁 plots/
│   ├── task_1_1_image_acquisition.png
│   ├── task_1_2_image_binarization.png
│   ├── task_1_3_morphological_operations.png
│   ├── task_1_4_opening_kernel_comparison.png
│   ├── task_1_4_closing_kernel_comparison.png
│   ├── task_1_4_kernel_geometry.png
│   ├── task_2_1_bitwise_operations.png
│   ├── task_2_2_roi_watermark.png
│   ├── task_2_3_image_histograms.png
│   ├── task_2_4_brightness_contrast.png
│   ├── task_3_2_face_detection_comparison.png
│   ├── task_3_3_confidence_threshold_comparison.png
│   ├── task_4_1_yolov8_static_detection.png
│   ├── task_4_3_threshold_comparison.png
│   ├── task_4_4_class_detection_counts.png
│   └── task_5_performance_comparison.png
│
├── 📁 reports/
│   └── Experiment and performance CSV files
│
├── 📄 requirements.txt
│
└── 📄 README.md
```

*Note: Add the folders and files to your GitHub repository using the same names as your actual project files.*

---

## ⚙️ Installation & Setup

Follow these steps to run the project on your local machine.

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git
```

### 2️⃣ Navigate to the Project Directory

```bash
cd YOUR-REPOSITORY-NAME
```

### 3️⃣ Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 4️⃣ Install Required Libraries

```bash
pip install opencv-python numpy pandas matplotlib ultralytics jupyter nbconvert
```

### 5️⃣ Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Deep_Learning_Project_3.ipynb` and execute the notebook cells in order.

---

## 📊 Project Results & Visualizations

The project generates visual outputs and experiment reports for all five tasks.

| Task | Results |
|---|---|
| 🖼️ Task 1 | Morphological operation comparisons |
| 📉 Task 2 | Bitwise operations and image histograms |
| 🙂 Task 3 | YuNet face detection and threshold analysis |
| 🎯 Task 4 | YOLOv8 object detection and class counts |
| ⚡ Task 5 | Integrated pipeline performance comparison |

### ⚡ Integrated Pipeline Benchmark

The following results were recorded during the webcam benchmark:

| Detection Method | Average Processing Time | Average FPS |
|---|---:|---:|
| YuNet Face Only | 25.18 ms | 39.71 |
| YOLOv8 Object Only | 41.20 ms | 24.27 |
| Combined YuNet + YOLOv8 | 72.61 ms | 13.77 |

📌 Benchmark results are from one execution environment and may vary depending on hardware, camera, and system load.

---

## 🎯 Key Learning Outcomes

Through this project, I explored and implemented:

- ✅ Fundamental image processing techniques.
- ✅ Morphological transformations and kernel analysis.
- ✅ Pixel-level bitwise operations and histogram analysis.
- ✅ Deep learning-based face detection using YuNet.
- ✅ Object detection using YOLOv8.
- ✅ Real-time computer vision using a webcam.
- ✅ Confidence threshold and IoU experimentation.
- ✅ Integration of multiple detection models.
- ✅ FPS benchmarking and performance analysis.

---

## 🔮 Future Improvements

Some possible improvements for this project include:

- 🚀 Optimizing real-time detection performance.
- 🧠 Exploring additional deep learning detection models.
- 📱 Building a user-friendly computer vision interface.
- 🎥 Adding video-file detection support.
- 📊 Creating a live detection analytics dashboard.
- ⚡ Improving performance through model optimization.

---

## 👨‍💻 Author

**Het Patel**

🎓 M.Sc. IT Student  
💻 Interested in Artificial Intelligence, Machine Learning, Deep Learning, and Cybersecurity.

---

## ⭐ Support

If you find this project interesting or useful:

- ⭐ Give this repository a Star.
- 🍴 Fork the repository.
- 💡 Share suggestions and improvements.
- 🤝 Contribute to future enhancements.

<p align="center">
  <b>✨ Learning. Experimenting. Building with AI. ✨</b>
</p>

<p align="center">
  Made with ❤️ using Python, OpenCV & Deep Learning.
</p>
