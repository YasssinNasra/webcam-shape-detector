# Webcam Shape Detector

Detect squares, triangles, and circles on a tabletop with a webcam. FastSAM-s finds candidate objects, and OpenCV measures their masks to assign each a shape label. Candidates that fail the geometry checks are labeled `Unknown`. Inference runs locally on the CPU, and camera frames stay in memory. [FastSAM documentation](https://docs.ultralytics.com/models/fast-sam/)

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

- Press **Space** to freeze the displayed frame and run detection once. Each detected shape gets a label and center dot.
- Press **Space** again to return to the live feed and get ready for the next capture.
- Press **Q** in the preview or **Ctrl+C** in the terminal to quit.

The terminal prints results such as `Square (144, 209)`. The center is an `(x, y)` pixel coordinate measured from the upper-left corner of the full camera frame, even when a tabletop crop is used.

## Options

| Option | Purpose |
| --- | --- |
| `--camera 1` | Select a different webcam. The default index is `0`. |
| `--roi X Y WIDTH HEIGHT` | Limit detection to a tabletop rectangle, in camera pixels. |
| `--weights PATH` | Load pretrained FastSAM weights from a different local path. |
| `--headless` | Detect continuously and print results in the terminal. Press **Ctrl+C** to stop. |

Keep the pieces separated and inside the crop. If small pieces are segmented but skipped, lower `MIN_MASK_AREA` near the top of `shape_detector.py`. If the model misses faint or small pieces entirely, try lowering `MODEL_CONFIDENCE` or increasing `MODEL_IMAGE_SIZE`.

If the webcam fails to open from a restricted terminal, run the script in Windows PowerShell. If the wrong camera opens, try a different index with `--camera`.
