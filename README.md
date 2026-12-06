# SafeCityAI

I used YOLOv5s to detect two types of traffic violations in road images: no helmet and no seat belt. The Flask app accepts an image or video, runs the model and returns the detections. The `/predict` endpoint returns the detected class, score and bounding box as JSON.

## Files

- `server.py` contains the Flask app and the image, video and API routes.
- `model/best.pt` is the trained YOLOv5 checkpoint used by the app.
- `Notebook/Environment Setup & Training.ipynb` records the environment setup, training command and plots.
- `results/training_log.csv` contains the 20-epoch log supplied with this project.
- `data/custom_traffic.yaml.example` shows the dataset folder layout expected by the training notebook.

The image dataset and labels are not included. Copy `data/custom_traffic.yaml.example` to `data/custom_traffic.yaml` and update the `path` value before training. The notebook also contains Windows paths from the original training machine; update those paths before running it somewhere else.

## Run the app

The app loads `model/best.pt` through PyTorch Hub. The first run needs an internet connection so the YOLOv5 code can be downloaded.

Create a virtual environment, install the packages and start the server:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python server.py
```

Open `http://127.0.0.1:5000` in a browser. The app has routes for image upload, video upload and `/predict`.

## API

Send a POST request to `/predict` with an image in a multipart form field named `image`. The response contains the class, score and bounding box for each detection. The box is returned as `[x, y, width, height]`.

## Training notes

The notebook uses YOLOv5s, 640-pixel images, batch size 16 and a command requesting 100 epochs. I kept the original command in the notebook, but check it against the YOLOv5 version you clone before starting a new run. The available CSV contains 20 epochs (0 to 19), so it may be from a shorter or separate run. The log does not identify the checkpoint it belongs to. See `docs/TRAINING_LOG_NOTES.md` before quoting these metrics.

## Current limitation

I saw weaker no-helmet detections in some videos recorded from higher camera positions. The training images contain more low-angle views, so the model needs more testing on elevated CCTV footage. The video route processes frames one at a time. This is a project prototype, not a deployed traffic enforcement system.
