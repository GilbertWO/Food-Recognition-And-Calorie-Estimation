# AI Food Recognition and Calorie Estimation

## Overview

This project is an AI-powered mobile application that detects food items from images and estimates their calorie content. The system integrates a Flutter mobile application with a Python backend that runs a deep learning model for food recognition.

The goal of this project is to demonstrate how computer vision and mobile development can be combined to assist users in monitoring their food intake.

## Features

* Food recognition using a trained deep learning model
* Calorie estimation for detected food items
* Mobile application built using Flutter
* Python backend for running AI inference
* Image upload and processing from the mobile app
* Integration between mobile frontend and AI backend

## Tech Stack

### Mobile Application

* Flutter
* Dart

### Backend

* Python
* Flask / FastAPI

### Machine Learning

* PyTorch
* Deep learning segmentation / detection model

## Project Structure

```
Food-Recognition-And-Calorie-Estimation
│
├── backend
│   ├── app.py
│   ├── requirements.txt
│   └── bestSeg.pt
│
├── mobile_app
│   ├── lib
│   ├── android
│   ├── ios
│   └── pubspec.yaml
│
└── README.md
```

## How the System Works

1. The user captures or uploads an image of food using the Flutter mobile application.
2. The image is sent to the Python backend server.
3. The deep learning model processes the image and detects the food item.
4. The system estimates the calorie content based on the detected food.
5. The results are returned to the mobile app and displayed to the user.

## Installation Guide

### 1. Clone the Repository

```
git clone https://github.com/GilbertWO/Food-Recognition-And-Calorie-Estimation.git
cd Food-Recognition-And-Calorie-Estimation
```

### 2. Backend Setup

Install Python dependencies:

```
pip install -r backend/requirements.txt
```

Run the backend server:

```
python backend/app.py
```

### 3. Flutter App Setup

Navigate to the Flutter project folder:

```
cd mobile_app
```

Install Flutter dependencies:

```
flutter pub get
```

Run the application:

```
flutter run
```

## Purpose of the Project

This application was developed as a Final Year Project (FYP) to explore the use of artificial intelligence in food recognition and dietary monitoring. The project focuses on integrating machine learning with mobile application development to create a practical health-related tool.

## Future Improvements

* Improve model accuracy with a larger dataset
* Support more food categories
* Improve calorie estimation accuracy
