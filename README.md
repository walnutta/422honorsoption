# XR Object Detector — CSE 422 Honors Option

A mixed-reality object detection prototype for Meta Quest 3. The Unity application captures camera frames and sends JPEG images over a WebSocket connection to a Python inference server. The server runs YOLOv8 and returns object labels, confidence scores, and bounding-box coordinates. The headset displays detection information and places bounding-box overlays in the scene using raycasts, with a fallback depth when no surface is hit.

## Architecture

- Unity / C# on the headset for camera capture, WebSocket communication, and visualization.
- Python, Ultralytics YOLOv8, Pillow, and WebSockets for inference.
- `server.py` loads the model once and returns JSON detections for incoming frames.
- `test_client.py` tests the inference server separately with a JPEG image.

## Run the inference server

On a machine reachable from the headset (a GPU is recommended):

```bash
pip install ultralytics websockets pillow
python server.py
```

The server listens on port 8765 and uses the YOLOv8s weights. Use a trusted local network; the prototype WebSocket server does not provide authentication or TLS.

Test with an image before starting the headset application:

```bash
python test_client.py --host localhost --image /path/to/test.jpg
```

Open the Unity project under `My project/`, load the main scene, and configure the headset client's WebSocket address for your inference machine. Building for Quest requires the appropriate Unity/Meta XR and Android tooling.

## Project files

- `My project/Assets/MainScene.unity` — main application scene
- `QuestYoloEngine.cs` — frame capture and WebSocket data transfer
- `DetectionRowView.cs` — detection text display
- `DetectionPanelView.cs` — bounding-box placement and visualization
- Unity scene prefabs and supporting scripts under `My project/Assets/`

Claude was used for code support and comments, as noted in the original project documentation.
