# CCS3208 – Week 5 Laboratory: Still Image Compression

## Overview

This repository contains the work completed for the **CCS3208 Multimedia Systems – Week 5 Laboratory** at Dedan Kimathi University of Technology.

The practical explores still image compression techniques, focusing on **JPEG and JPEG2000**. It uses Python and Jupyter Notebook to demonstrate image compression, colour representation, transform coding, image quality measurement and wavelet-based reconstruction.

## Objectives

- Understand raw image data and image compression.
- Examine the effects of different JPEG quality settings.
- Explore RGB to YCbCr colour conversion and chroma subsampling.
- Understand the Discrete Cosine Transform (DCT) and quantization.
- Evaluate image quality using Mean Squared Error (MSE) and Peak Signal-to-Noise Ratio (PSNR).
- Investigate the effects of repeated JPEG recompression.
- Explore Haar wavelet decomposition and image reconstruction.
- Compare JPEG and JPEG2000 compression techniques.

## Technologies and Tools

- **Python 3.11**
- **Jupyter Notebook**
- **NumPy** – numerical operations and array manipulation.
- **Pillow (PIL)** – image processing and format conversion.
- **PyCharm** – Python development environment.
- **Git and GitHub** – version control and project hosting.

## Laboratory Activities

### Task 1: Image Data and JPEG Compression
- Calculated the raw pixel payload of an RGB image.
- Generated a synthetic test image.
- Compared JPEG compression at quality levels 10, 30, 60 and 90.
- Examined the relationship between image quality and file size.

### Task 2: JPEG Compression Fundamentals
- Converted RGB images into YCbCr colour channels.
- Compared 4:4:4 and 4:2:0 chroma subsampling.
- Implemented an 8×8 DCT transformation.
- Investigated quantization and its effect on image reconstruction.
- Explored zig-zag scanning, run-length encoding and Huffman coding.

### Task 3: Image Quality Evaluation
- Calculated MSE and PSNR for different JPEG quality settings.
- Investigated repeated JPEG recompression over five generations.
- Examined compression artifacts, including blocking, ringing and colour changes.
- Discussed the importance of preserving lossless original images.

### Task 4: Wavelet Transform and JPEG2000
- Performed Haar wavelet decomposition into LL, LH, HL and HH subbands.
- Examined the energy distribution across the subbands.
- Reconstructed the image using all four subbands.
- Compared full reconstruction with LL-only reconstruction.
- Compared JPEG and JPEG2000 compression techniques.
- Tested JPEG2000 support using Pillow.

## Project Structure

```text
CCS3208-Week5-Still-Image-Compression/
│
├── week5_lab.ipynb
├── CCS 3208 WEEK 5.pdf
├── original.png
│
├── jpeg_q10.jpg
├── jpeg_q30.jpg
├── jpeg_q60.jpg
├── jpeg_q90.jpg
│
├── channel_Y.png
├── channel_Cb.png
├── channel_Cr.png
│
├── chroma_444.jpg
├── chroma_420.jpg
│
├── generation_1.jpg
├── generation_2.jpg
├── generation_3.jpg
├── generation_4.jpg
├── generation_5.jpg
│
├── LL.png
├── LH.png
├── HL.png
├── HH.png
├── LL_only.png
│
└── test_jpeg2000.jp2
```

## Key Observations

- Higher JPEG quality settings generally produce larger files and lower reconstruction error.
- Chroma subsampling reduces file size by storing colour information at a lower spatial resolution.
- Stronger quantization removes more frequency information and increases reconstruction error.
- Repeated JPEG recompression can accumulate compression artifacts.
- The LL wavelet subband retains the coarse image structure, while the detail subbands preserve edges and finer information.
- JPEG2000 supports wavelet-based compression, progressive image representation and lossless compression.

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-GITHUB-USERNAME/CCS3208-Week5-Still-Image-Compression.git
   ```

2. Open the project folder in PyCharm or Jupyter Notebook.

3. Install the required packages if they are not already installed:

   ```bash
   pip install numpy pillow jupyter
   ```

4. Open `week5_lab.ipynb`.

5. Run the notebook cells sequentially to reproduce the practical activities.

## Author

**Student:** Tabitha Macharia

**Institution:** Dedan Kimathi University of Technology

**Course:** CCS3208 – Multimedia Systems

**Practical:** Week 5 – Still Image Compression

---

*This repository was created for academic and learning purposes as part of the CCS3208 Multimedia Systems laboratory work.*
