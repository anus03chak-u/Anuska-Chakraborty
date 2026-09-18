Features
Real-Time Detection: Processes video streams instantly using OpenCV.

Deep Learning Model: Built with a Convolutional Neural Network (CNN) trained on facial dataset images.

Visual Overlay: Highlights detected faces with bounding boxes and displays the predicted emotion on screen.

Tech Stack
Language: Python

Computer Vision: OpenCV

Machine Learning / Deep Learning: TensorFlow / Keras

Data Processing: NumPy, Pandas

How It Works
Face Detection: The system scans the input frame using OpenCV to isolate human faces.

Preprocessing: The detected face region is resized, converted to grayscale, and normalized.

Emotion Prediction: The pre-trained CNN model evaluates the preprocessed image and predicts the matching emotion label.

Future Enhancements
Add support for multi-face emotion tracking simultaneously.

Deploy as a web app using Streamlit or Flask.

Improve model accuracy across different lighting conditions.
