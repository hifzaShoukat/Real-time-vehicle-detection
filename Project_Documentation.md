Real-Time Vehicle Detection 

Project Overview

Real-Time Vehicle Detection is a computer vision project designed to detect vehicles in images and videos using the YOLOv11 deep learning model.

Features

- Real-time vehicle detection.
- YOLOv11-based object detection.
- Trained custom model ("best.pt").
- Image and video processing.
- Annotated detection outputs.
- Model training and testing.

Technologies Used

- Python
- YOLOv11
- Deep Learning
- Computer Vision
- OpenCV
- Jupyter Notebook

Project Structure

- "app.py" – Main application.
- "best.pt" – Trained YOLO model.
- "static/" – Static resources.
- "templates/" – HTML templates.
- "Extracted_training.py" – Training script.
- "Extracted_testing.py" – Testing script.
- "Yolo11_training.ipynb" – Training notebook.
- "Yolo11_testing.ipynb" – Testing notebook.
- "Output_annotated/" – Annotated outputs.

Installation & Setup

1. Install Python.

2. Clone the repository:
   
   "git clone YOUR_GITHUB_REPOSITORY_LINK"

3. Open the project folder.

4. Create a virtual environment:
   
   "python -m venv venv"

5. Activate it:
   
   "venv\Scripts\activate"

6. Install dependencies:
   
   "pip install -r requirements.txt"

7. Run the application:
   
   "python app.py"

How It Works

1. The application loads the trained YOLOv11 model.
2. Input images or videos are processed.
3. The model detects vehicles.
4. Detection results are displayed with annotations.

Project Author

Name: Hifza Shoukat

Project Title: Real-Time Vehicle Detection

Signature: Hifza Shoukat

Conclusion

This project demonstrates the use of deep learning and computer vision for vehicle detection, including model training, testing, and real-time object detection.
