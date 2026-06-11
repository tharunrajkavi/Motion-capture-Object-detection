# Quantum Vision: AI-Powered Detection System

## Overview

Quantum Vision is a web-based application that leverages TensorFlow.js for real-time object detection, face recognition, pose estimation, and gesture recognition. It features a futuristic UI with neon gradients, interactive particle animations, and a modal for previewing captured images.

## Features

- **Object Detection**: Uses COCO-SSD to identify objects with bounding boxes.
- **Face Detection**: Employs BlazeFace for face detection with landmarks.
- **Pose Estimation**: Utilizes PoseNet to track body keypoints and skeleton.
- **Gesture Recognition**: Detects hand gestures (Open Hand, Fist, Pointing) via MediaPipe HandPose.
- **Motion Capture**: Captures images when objects move significantly (&gt;50 pixels).
- **Dynamic UI**: Neon-themed design with Orbitron font and particle.js animations.
- **Image Preview**: Clickable thumbnails open a modal for full-size image viewing.

## Technologies

- **HTML5, CSS3, JavaScript**: Core web technologies.
- **TensorFlow.js**: Powers AI models (COCO-SSD, PoseNet, BlazeFace, HandPose).
- **Particles.js**: Creates interactive background animations.
- **MediaPipe**: Enables hand gesture detection.

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/vinaypinagadi/motion-capture-object-detection.git
   ```
2. Open `index.html` in a modern browser (e.g., Chrome).
3. Allow camera access when prompted.
4. Click "Activate System" to start detection.

## Usage

- **Camera Feed**: Displays real-time video with overlaid detections.
- **Gestures**: Show hand gestures (e.g., open hand, fist, pointing) to see labels.
- **Movement**: Move objects to trigger image captures, stored as thumbnails.
- **Preview**: Click thumbnails to view full-size images in a modal.
- **Detections List**: Shows objects, faces, poses, and gestures with confidence scores.

## Notes

- Runs entirely in the browser; performance depends on hardware.
- Models may take time to load due to their size.
- Optimize particle count (`particlesJS` config) for slower devices.
- Ensure a stable internet connection for loading CDN-hosted scripts.

## Dependencies

- TensorFlow.js: `https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest`
- COCO-SSD: `https://cdn.jsdelivr.net/npm/@tensorflow-models/coco-ssd`
- PoseNet: `https://cdn.jsdelivr.net/npm/@tensorflow-models/posenet`
- BlazeFace: `https://cdn.jsdelivr.net/npm/@tensorflow-models/blazeface`
- HandPose: `https://cdn.jsdelivr.net/npm/@tensorflow-models/hand-pose-detection`
- Particles.js: `https://cdnjs.cloudflare.com/ajax/libs/particles.js/2.0.0/particles.min.js`
- Orbitron Font: Google Fonts

## License

MIT License. See `LICENSE` for details.

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss.

## Author

\[Your Name\] - Feel free to replace with your GitHub profile or contact info.