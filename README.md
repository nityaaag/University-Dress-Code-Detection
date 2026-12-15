# University Student Dress Code Detection System

An AI-based computer vision project that uses **YOLOv8** to detect and verify university student dress-code components from uploaded images. The system identifies required clothing items and an ID card, then checks compliance based on predefined dress-code rules.

## Project Overview

The system uses object detection to identify the following components:

- ID Card
- Shirt
- Pants
- Tie

After detection, the system counts the identified items and determines whether the student meets the defined dress-code requirements.

## Technologies Used

- **Python** – Programming language
- **YOLOv8 (Ultralytics)** – Object detection model
- **OpenCV** – Image processing
- **Google Colab** – Model training and execution
- **Roboflow** – Dataset preparation and annotation
- **Matplotlib** – Detection result visualization

## Dress-Code Rules

| Component | Requirement |
|---|---|
| ID Card | Mandatory for all students |
| Shirt | Mandatory for all students |
| Pants | Mandatory for all students |
| Tie | Mandatory for boys; optional for girls |

The system uses the detected components to classify the uploaded image as compliant or non-compliant according to these rules.

## How It Works

1. Upload a student image.
2. The YOLOv8 model processes the image.
3. The model detects the predefined dress-code components.
4. Detected objects are counted and displayed.
5. The system checks the detections against the dress-code rules.
6. A compliance result is generated.

## Model Training

The object detection model was trained using a custom annotated dataset exported in YOLOv8 format.

Training was performed in Google Colab using the Ultralytics YOLOv8 framework and a pretrained YOLOv8 Nano model.

## Project Structure

```text
University-Dress-Code-Detection/
│
├── University_Dress_Code_Detection.ipynb
├── best.pt
├── README.md
└── requirements.txt
```

*Note: The notebook and model filenames may differ depending on the files uploaded to the repository.*

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/University-Dress-Code-Detection.git
cd University-Dress-Code-Detection
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Requirements

```text
ultralytics
torch
torchvision
opencv-python
matplotlib
PyYAML
```

## Running the Project

The project was developed in Google Colab.

1. Open the `.ipynb` notebook in Google Colab.
2. Upload or extract the dataset when prompted.
3. Ensure the trained model file (`best.pt`) is available at the specified path.
4. Run the notebook cells in sequence.
5. Upload a student image to view the detection and compliance result.

## Limitations

- The model was trained on a small custom dataset and requires further training with more diverse images.
- Detection accuracy may vary depending on image quality, lighting, camera angle, and object visibility.
- The system is currently a prototype and requires additional testing and validation before real-world deployment.
- Automated predictions should not be used as the sole basis for disciplinary or entry decisions; manual verification is recommended.

## Future Enhancements

- Expand the dataset with more student images and varied environments.
- Improve detection accuracy through additional training and validation.
- Develop a real-time detection interface using a webcam.
- Integrate a web-based dashboard for viewing detection results.
- Explore automated attendance and ID-card verification integration.

## Author

**Nitya Gupta**  
BCA Student | CHRIST (Deemed to be University), Pune Lavasa Campus

[GitHub](https://github.com/nityaaag) | [LinkedIn](https://www.linkedin.com/in/nityaa-g/)

---

*This project was developed for academic and learning purposes as an application of computer vision and object detection.*
