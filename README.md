Vehicle Detection & Counting System using YOLO

1.Overview

This project is a real-time Vehicle Detection and Counting System built using YOLO (You Only Look Once) and computer vision techniques.
It detects multiple vehicles in images/videos such as cars, buses, and trucks, draws bounding boxes, and performs vehicle counting for traffic analysis.

2.Objective

To build a deep learning-based system that can:

Detect vehicles in real-time
Count number of vehicles in a frame/video
Visualize detection using bounding boxes
Demonstrate applications in smart traffic systems

3. Tech Stack

Python 
OpenCV
YOLO (You Only Look Once)
NumPy
Deep Learning
Jupyter Notebook

4.Project Structure

Vehicle_Detection_Counting/
│
├── computer_vision.ipynb     # Main notebook
├── Untitled.ipynb            # Experimental notebook
├── bus.jpg                   # Sample image
├── test_line.jpg            # Test input image
├── yolov8n.pt               # Pre-trained model
├── output/                  # Output results
├── vedeos/                  # Input videos
├── .gitignore

5.How It Works

Load pre-trained YOLO model
Read image/video input
Detect objects (vehicles) in frames
Apply bounding boxes with confidence scores
Count detected vehicles
Display output results

6.Installation & Setup

1. Clone the repository
   git clone https://github.com/Chandana-1010/vehicle-detection-counting.git
   cd vehicle-detection-counting
2.Install dependencies
  pip install -r requirements.txt
3.Run the notebook
  computer_vision.ipynb

7.Results

a.Accurate vehicle detection in images and videos
b.Real-time bounding box visualization
c.Vehicle counting system implemented successfully

8.Applications

a.Smart traffic management 
b.Road surveillance systems
c.Toll collection automation
d.Smart city infrastructure
e.AI-based transportation monitoring


Author
Chandana K S
India
GitHub: https://github.com/Chandana-1010
