# sketcher-using-python

This script turns a photo into a pencil sketch using the cv2 library.

<img src="sketcher/random.jpg" width="220" alt="Input photo"> <img src="sketcher/sketch.png" width="220" alt="Sketch output">

It makes the photo gray, inverts it, blurs it, and divides the gray image by the inverted blur. What is left is mostly the edges, which look like pencil lines.

## How to run

```bash
pip install opencv-python
cd sketcher
python main.py
```

It reads `random.jpg` and writes `sketch.png` in the same folder. To use your own photo, change the file name in `main.py`.
