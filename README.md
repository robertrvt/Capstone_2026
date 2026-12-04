# Mercury Systems Capstone: AOI Demonstration

## Overview

This project supports a mechatronics engineering capstone focused on a universal adjustable fixture for Mercury Systems. The fixture aims to hold different electronic modules, printed circuit boards (PCBs), and housings in a consistent position during automated optical inspection (AOI).

This repository documents the separate Python and OpenCV inspection demonstration developed alongside the fixture project. The demonstration compares a reference image of an acceptable sample with a test image and highlights visible differences in a selected inspection area.

## Project scope

The capstone includes adjustable-fixture CAD development and 3D-printed prototypes, work with Mercury Systems' existing NYTVision inspection software, and an independent OpenCV demonstration. Aluminum is the intended final fixture material.

The Python demonstration runs independently of Nordson YESTECH NYTVision 3.3.5. It does not connect to or replace Mercury Systems' production AOI software.

## How the OpenCV demonstration works

1. Capture a clear reference image of an acceptable sample.
2. Select a region of interest (ROI), such as the lighter connection lines on the sample.
3. Capture a test image using the same camera position and lighting.
4. Convert the inspection images to grayscale and calculate their differences.
5. Apply a difference threshold and filter small changed regions.
6. Compare the remaining differences with the configured tolerance and display the inspection result.

The demonstration uses these result labels:

| Result | Meaning |
| --- | --- |
| VISUAL MATCH | The image differences remain within the configured tolerance. |
| REINSPECT | The differences exceed the configured tolerance and need review. |

A visual match describes image similarity. It does not certify that the sample is free of defects.

## Equipment and software

- Windows laptop or desktop
- Python and Visual Studio Code
- OpenCV (development version: 4.13)
- NumPy
- Logitech C920 webcam for image capture
- Sample with visible connection features

The camera demonstration used 1920 × 1080 snapshots. Actual camera settings depend on the capture script and available camera modes.

## Setup

Download or clone this repository, open its folder in Visual Studio Code, and open a terminal in that folder.

Create a Python virtual environment:

```powershell
py -m venv .venv
```

Install the core image-processing dependencies into that environment:

```powershell
.\.venv\Scripts\python.exe -m pip install opencv-python numpy
```

In Visual Studio Code, use **Python: Select Interpreter** from the Command Palette and select the interpreter inside `.venv`.

If the repository provides a `requirements.txt`, use it for the project's dependency versions instead:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Running the demonstration

Keep the camera and sample fixed, use even lighting, and avoid glare on the inspection area.

1. Open the image-capture script included in this repository and run it with the `.venv` Python interpreter.
2. Capture the acceptable reference image.
3. Capture a test image, keeping the sample position and lighting consistent.
4. Open and run the inspection script.
5. Select the ROI and adjust the comparison settings as supported by the script.
6. Review the displayed reference, test, difference, and highlighted-result images.

Exact filenames, image paths, and capture controls depend on the scripts included in the repository. Check those scripts before running them.

## Demonstration test

A simulated visible defect was created by painting over part of a connection line. Comparing that test image with the original reference demonstrated how a change could appear in the difference image and trigger reinspection, depending on the selected settings.

## Limitations

Changes in lighting, focus, camera position, or sample orientation can create image differences unrelated to defects. Threshold, minimum-area, and tolerance settings affect sensitivity and require adjustment for the sample.

This is a prototype demonstration. Inspection accuracy, false-positive rates, and false-negative rates have not been established through a validated test dataset. Fixture positioning repeatability also requires quantitative testing.

## Confidentiality

Mercury Systems' confidential component images, inspection recipes, and proprietary software are excluded from this public project. Use only images and materials approved for sharing.

## Future work

- Fabricate the final fixture in aluminum and evaluate fit and durability.
- Test repeatable positioning across different sample sizes.
- Improve lighting consistency and evaluate inspection settings across more samples.
- Measure detection performance using known acceptable and defective samples.

## Team

Keanu Ramirez, Ben Barukh, and Robert Vega  
California State University Channel Islands  
Mechatronics Engineering Capstone
