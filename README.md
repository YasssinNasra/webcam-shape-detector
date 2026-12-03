# Webcam Shape Detector

Detect squares, triangles, and circles on a tabletop with a webcam. FastSAM-s finds candidate objects, and OpenCV measures their masks to assign each a shape label. Candidates that fail the geometry checks are omitted from the output. Inference runs locally on the CPU, and camera frames stay in memory. [FastSAM documentation](https://docs.ultralytics.com/models/fast-sam/)

## Setup on Windows

Install Python 3.12, then open PowerShell in the project folder. Create a virtual environment, install the dependencies, and download the pretrained weights beside `shape_detector.py`.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install ultralytics==8.4.226
Invoke-WebRequest -UseBasicParsing -Uri "https://github.com/ultralytics/assets/releases/download/v8.4.0/FastSAM-s.pt" -OutFile "FastSAM-s.pt"
```

## Run

```powershell
.\.venv\Scripts\python.exe shape_detector.py
```

Click the **Webcam Shape Detector** window to give it keyboard focus.

- Press **Space** to freeze the displayed frame and run detection once. The preview draws a box around each recognized shape and labels it with its shape type and FastSAM confidence percentage.
- Press **Space** again to return to the live feed and get ready for the next capture.
- Press **Q** in the preview or **Ctrl+C** in the terminal to quit.

The terminal prints the label of the highest-confidence recognized shape in the frame, such as `Triangle`. If no shapes are recognized, it prints `No recognized shape`.

## Use as a Python module

Copy the `webcam_shapes` folder into your project, install `ultralytics==8.4.226`, and provide a local `FastSAM-s.pt` weights file. Pass an OpenCV frame to `detect_shapes` to get the label of the highest-confidence recognized shape, or `None` if the frame has no recognized shapes.

```python
import cv2
from webcam_shapes import detect_shapes, load_model

model = load_model("FastSAM-s.pt")
camera = cv2.VideoCapture(0)
success, frame = camera.read()
if success:
    shape = detect_shapes(model, frame)
    print(shape or "No recognized shape")
camera.release()
```

## Options

| Option | Purpose |
| --- | --- |
| `--camera 1` | Select a different webcam. The default index is `0`. |
| `--roi X Y WIDTH HEIGHT` | Limit detection to a tabletop rectangle, in camera pixels. |
| `--weights PATH` | Load pretrained FastSAM weights from a different local path. |
| `--headless` | Detect continuously and print results in the terminal. Press **Ctrl+C** to stop. |

Keep the pieces separated and inside the crop. If small pieces are segmented but skipped, lower `MIN_MASK_AREA` near the top of `webcam_shapes/detector.py`. If the model misses faint or small pieces entirely, try lowering `MODEL_CONFIDENCE` or increasing `MODEL_IMAGE_SIZE` there.

If the webcam fails to open from a restricted terminal, run the script in Windows PowerShell. If the wrong camera opens, try a different index with `--camera`.
