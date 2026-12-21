# Object measurement with ArUco markers

Measures the width and height of objects in a photo, in centimetres, using a printed ArUco marker as a size reference. This is part of my M.Tech thesis work at Jadavpur University (2022–2024).

## How it works

1. **Find the marker.** OpenCV detects a 5 cm × 5 cm ArUco marker from the 5×5 dictionary (this project used ID 10).
2. **Work out the scale.** The marker's perimeter is 20 cm, so its perimeter in pixels divided by 20 gives pixels per centimetre.
3. **Find the objects.** `object_detector.py` applies an adaptive threshold and keeps contours larger than 2,000 square pixels.
4. **Measure.** Each object gets a rotated bounding box, and its sides are converted from pixels to centimetres.

## Running it

The notebook uses functions that newer OpenCV and NumPy releases have removed, so install these versions:

```
pip install notebook "opencv-contrib-python==4.10.0.84" "numpy==1.26.4"
```

1. Print a 5 cm marker from the `DICT_5X5_50` dictionary.
2. Photograph it flat beside your object, on a plain background, with the camera directly above.
3. Save the photo next to the notebook as `aruco_remote.jpeg`. No sample image is included.
4. Open `ArUco_object_detection.ipynb` and run the first image cell. Skip the install cell at the top, because it doesn't pin a version.

The annotated image is saved as `result_image.jpg`.

## Files

| File | Purpose |
| --- | --- |
| `ArUco_object_detection.ipynb` | Measurement from a photo, a variant with an adjusted scale, and a webcam version |
| `object_detector.py` | Finds object contours on a plain background |

## Known limitations

- The object must lie in the same plane as the marker. Height differences and camera tilt cause errors.
- The background must be plain, or it will be picked up as objects.
- The marker is also detected as an object, so its size appears in the output too.
- The second image cell enlarges the scale by 8.5%, a correction specific to the original setup. Use the first cell for general use.
- The webcam cell releases the camera inside its loop, so it currently stops after one frame.

## Credits

The object detector and overall approach build on Pysource's tutorial, [Measure size of an object with OpenCV, ArUco marker and Python](https://pysource.com/2021/05/28/measure-size-of-an-object-with-opencv-aruco-marker-and-python/).
