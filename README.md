# Video Object Detection with Privacy Mode

A real-time video processing application that detects objects and faces, identifies when people are talking, and provides a privacy mode blurring faces and device screens.

## Requirements (install included in the program file)

```
ultralytics
opencv-python
mediapipe
numpy
open3d
usd-core
```

## Usage

1. Open `objdet.ipynb` in an environment such as Jupyter Notebook
2. Run all cells in order
3. Configure options in the final cell if needed
   ```python
   VIDEO_SOURCE = None          # None for webcam, or change to the path for a video file
   CAMERA_INDEX = 0             # Camera index if using webcam
   MODEL_SIZE = 'n'             # YOLOv8 size: 'n', 's', 'm', 'l', 'x'
   USDZ_MODEL_PATH = "Simple_Cube_in_OBJ_FBX_format.usdz"  # 3D model path
   ```
   
## Controls

| Key | Action |
|-----|--------|
| `P` | Toggle privacy mode |
| `Q` | Quit application |


## Models Used

- **YOLOv8** (Ultralytics): General object detection, pre-trained on COCO dataset
- **MediaPipe Face Detection**: Face localisation
- **MediaPipe Face Mesh**: Facial landmark tracking for talking detection

## How It Works

### Object Detection
YOLOv8 processes each frame to detect objects from a predefined list of categories. Detected objects are highlighted with coloured bounding boxes, with confidence scores shown.

### Talking Detection
The application tracks mouth landmarks using MediaPipe Face Mesh and calculates the Mouth Aspect Ratio (MAR) over time. Change in the MAR value indicates mouth movement, displaying the talking indicator.

### Privacy Mode
When enabled:
- **Faces** are pixelated
- **Screens** (laptops, TVs, phones) are blurred with a spinning 3D cube and a text notice displayed
