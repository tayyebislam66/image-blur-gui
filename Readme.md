# Computer Vision — Image Blur Studio

A lightweight desktop GUI application built with **Python**, **OpenCV**, **Tkinter**, and **Pillow** for applying real-time convolution blur filters to images.

Originally inspired by university computer vision coursework, this project provides an interactive way to compare how different smoothing kernels affect an image without writing command-line scripts.

## Features

- **Real-time Blur Preview:** Adjust filter intensity dynamically using a kernel-size slider (odd values from `1` to `31`).
- **Three Classic Filters:**
  - **Box (Average) Blur:** Replaces each pixel with the unweighted average of its neighborhood.
  - **Gaussian Blur:** Applies a weighted Gaussian kernel for smoother, more natural blurring.
  - **Median Blur:** Replaces each pixel with the median value in its neighborhood—effective for removing salt-and-pepper noise while preserving edges.
- **Image Management:** Open common formats (`.png`, `.jpg`, `.jpeg`, `.bmp`, `.tiff`, `.webp`), reset filters with one click, and save the processed result.

## Prerequisites

- **Python 3.8+**
- **Tkinter** (bundled with Python on Windows and macOS; on Ubuntu/Debian, install via `sudo apt install -y python3-tk`)

## Installation

1. **Clone this repository:**
   ```bash
   git clone https://github.com/YOUR-USERNAME/image-blur-gui.git
   cd image-blur-gui
   ```

2. **Install the required Python packages:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Or install directly with `pip install opencv-python pillow numpy`)*

## Usage

Run the application from your terminal:

```bash
python image_blur_gui.py
```

*(On Linux/macOS, you may need to use `python3 image_blur_gui.py`; on Windows, `py image_blur_gui.py` also works.)*

1. Click **Open Image** to load a photo from your computer.
2. Choose a filter type (**Box (Average)**, **Gaussian**, or **Median**).
3. Drag the **Kernel Size** slider to adjust blur strength.
4. Click **Reset Filter** to restore the original image, or **Save Result** to export the blurred output.

## Project Structure

```text
image-blur-gui/
├── image_blur_gui.py   # Main Tkinter + OpenCV GUI application
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

## Technologies Used

- [OpenCV (`opencv-python`)](https://opencv.org/) — Image loading, color conversion, and convolution blur filters
- [NumPy](https://numpy.org/) — Underlying array representation of image pixels
- [Pillow (PIL)](https://python-pillow.org/) — Converting and resizing images for display
- [Tkinter](https://docs.python.org/3/library/tkinter.html) — Cross-platform desktop GUI

## Future Improvements

- Add a side-by-side original vs. blurred comparison view
- Include additional filters (e.g., Bilateral filter, edge detection with Canny)
- Support drag-and-drop image loading
