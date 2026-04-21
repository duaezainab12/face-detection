# Face Detection & Color Region Detection

This project is based on Computer Vision using Python and OpenCV. It includes multiple detection tasks such as face detection, eye detection, color region detection, and video-based face & eye tracking.

## Project Features

* Face detection from images
* Eye detection from face images
* Face and eye detection in video
* Color region detection using image processing
* Real-time object highlighting based on color regions

## Technologies Used

* Python
* OpenCV
* NumPy
* Jupyter Notebook (.ipynb)

## Project Files

* `face_detection.ipynb` – Main notebook containing the implementation
* Image samples for face and eye detection
* Video file for face and eye tracking
* Color region detection examples

## How It Works

### Face Detection

The model uses Haar Cascade Classifiers in OpenCV to detect human faces from images and video frames.

### Eye Detection

After detecting the face, the system identifies eyes within the facial region using OpenCV classifiers.

### Color Region Detection

The project detects specific color regions by converting images into HSV format and applying masks to highlight selected colors.

### Video Detection

A video input is processed frame by frame to detect faces and eyes in real time.

## Requirements

Install the required libraries before running the project:

```bash
pip install opencv-python numpy
```

## Output

The project successfully detects:

* Human faces
* Eyes
* Specific color regions
* Face and eye movement in videos

## Future Improvements

* Real-time webcam detection
* Smile detection
* Object tracking
* Improved deep learning-based face recognition

## Author

Created for learning and project submission purposes.
