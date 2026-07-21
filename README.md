# Invisible Cloak

A real-time computer vision project that creates an **invisibility cloak** effect using OpenCV. Hold a white object in front of the camera and the background captured earlier appears in its place.

**Repository:** [https://github.com/SmritiSaxena01/INVISIBLE-CLOAK-](https://github.com/SmritiSaxena01/INVISIBLE-CLOAK-)

## Description

This project uses color-based segmentation in HSV color space to detect a white object (such as a white sheet or paper) and replace it with a pre-captured background frame. The result is a live "invisibility cloak" effect from your webcam feed.

## Features

- **Background capture** with a 5-second countdown before recording the scene
- **HSV color masking** to detect white objects in the frame
- **Morphological operations** (open/close) to clean up the mask
- **Real-time compositing** that blends the live feed with the stored background
- **Mirror view** for a natural selfie-style camera experience

## Tech Stack

| Tool | Purpose |
|------|---------|
| **Python** | Core programming language |
| **OpenCV (cv2)** | Video capture, image processing, and display |
| **NumPy** | Array operations for frame manipulation |
| **Jupyter Notebook** | Interactive development and experimentation |

## Project Structure

```
INVISIBLE-CLOAK-/
├── INVISIBLE CLOAK .ipynb   # Invisibility cloak implementation
├── README.md                # Project documentation
└── .gitignore               # Git ignore rules
```

## Installation

### Prerequisites

- Python 3.8 or higher
- pip
- A working webcam

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/SmritiSaxena01/INVISIBLE-CLOAK-.git
   cd INVISIBLE-CLOAK-
   ```

2. (Optional) Create and activate a virtual environment:

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install opencv-python numpy jupyter
   ```

## Usage

1. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

2. Open `INVISIBLE CLOAK .ipynb`.

3. Run all cells in order:
   - Move away from the camera during the 5-second background capture
   - Hold a **white object** (paper, cloth, etc.) in front of the camera
   - Press **Q** to quit the camera window

### Tips for Best Results

- Use a plain white object with consistent lighting
- Keep the background still during the initial capture
- Avoid wearing white clothing that may be detected as part of the cloak
- Ensure good, even lighting for reliable HSV detection

## How It Works

1. **Background capture** — The first 5 seconds record an empty scene as the reference background.
2. **HSV masking** — Each frame is converted to HSV and filtered for white pixels (`lower_white` / `upper_white`).
3. **Mask refinement** — Morphological open/close operations remove noise from the mask.
4. **Compositing** — Pixels inside the mask show the background; everything else shows the live camera feed.

## Author

**Smriti Saxena**

- GitHub: [@SmritiSaxena01](https://github.com/SmritiSaxena01)

## GitHub Repository

[https://github.com/SmritiSaxena01/INVISIBLE-CLOAK-](https://github.com/SmritiSaxena01/INVISIBLE-CLOAK-)
