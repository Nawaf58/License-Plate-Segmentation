# License Plate Preprocessing & Character Segmentation 

A computer vision and digital image processing project implemented in Python using OpenCV, NumPy, and Matplotlib. This project executes a full preprocessing, noise removal, and character segmentation pipeline on vehicle license plate images to prepare them for optical character recognition (OCR).

---

## Processing Pipeline

The project follows a multi-stage image enhancement and segmentation workflow:

1. **Image Ingestion & Grayscale Conversion (`IM1`)**:
   * Reads the original BGR image, renders RGB, and extracts the single-channel grayscale representation.
2. **Intensity Transformations (`IM2`, `IM3`)**:
   * **Logarithmic Transformation:** Dynamic range expansion using $s = c \cdot \log(1 + r)$ normalized to $[0, 255]$. This flattens non-uniform illumination/gradients across the plate surface.
   * **Power-Law (Gamma) Transformation:** Non-linear contrast adjustment using $s = 255 \cdot (r / 255)^\gamma$ ($\gamma = 0.5$).
   * *Selection:* The log-transformed image is selected for downstream processing as it effectively isolates foreground elements against the background.
3. **Binary Thresholding (`IM4`)**:
   * Converts the transformed image into a binary mask, separating the plate characters and numerals from the background.
4. **Morphological Cleaning (`IM5`)**:
   * Applies morphological filtering using a custom $7 \times 7$ kernel to remove noise and bridge broken strokes (specifically preventing script disconnection in Arabic characters like "ح").
5. **Quadrant Splitting & Character Segmentation (`P1` - `P4`)**:
   * Crops and segments the plate into four primary regions:
     * **P1 (Top-Left):** Arabic numerals (4 characters).
     * **P2 (Top-Right):** Arabic letters (3 characters).
     * **P3 (Bottom-Left):** English numerals (4 characters).
     * **P4 (Bottom-Right):** English letters (3 characters).

---

## Repository Structure

```text
├── Assignment_3_License_Plate_Segmentation.ipynb  # Main Jupyter / Colab notebook
├── NumPlate.jpeg                                  # Sample vehicle plate image
└── README.md                                      # Documentation
