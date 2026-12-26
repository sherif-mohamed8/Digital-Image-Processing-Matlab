# Digital Image Processing in MATLAB

![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square)
![Image Processing Toolbox](https://img.shields.io/badge/Image_Processing_Toolbox-D95319?style=flat-square)
![GUIDE](https://img.shields.io/badge/GUI-GUIDE-555555?style=flat-square)

A MATLAB desktop app that demonstrates classic image processing techniques. Each button runs one operation and shows the original image next to the result.

![Application interface](Gui_interface.png)

## Features

| Group | Operations |
|---|---|
| **Point operations** | Addition, subtraction, multiplication, division, average, complement (solarisation) |
| **Colour operations** | Boost or remove the red, green or blue channel; swap any two channels |
| **Histograms** | Histogram, contrast stretching and equalisation for grayscale and RGB images |
| **Linear filters** | Average and Laplacian filters for grayscale and RGB images |
| **Non-linear filters** | Max, min, rank, median and mode filters for grayscale and RGB images |
| **Segmentation** | Global, automatic (iterative) and adaptive (block-based Otsu) thresholding |
| **Edge detection** | Sobel, Prewitt and Roberts operators side by side |
| **Restoration** | Salt-and-pepper noise: average, median, rank and outlier methods. Gaussian noise: image averaging and average filter |
| **Morphology** | Dilation, erosion, opening, internal and external boundaries, morphological gradient |

Several operations are written step by step instead of calling a single built-in function, including histogram equalisation from the cumulative distribution, the outlier noise method and iterative threshold selection.

## Requirements

- MATLAB with the **Image Processing Toolbox**
- The layout file `project.fig` (see the note below)

> **Missing file:** the interface was built with GUIDE, which stores its layout in `project.fig`. That file is not in this repository yet, so the app window cannot open. The code for every operation is in `project.m` and can be read or run separately.

## Getting started

```bash
git clone https://github.com/sherif-mohamed8/Digital-Image-Processing-Matlab.git
```

1. Place `project.fig` in the project folder.
2. Open the folder in MATLAB and run:

   ```matlab
   project
   ```

3. Click an operation to see its result, and **Clear** to reset the display.

Most operations use sample images that come with MATLAB, such as `peppers.png` and `cameraman.tif`. Addition, subtraction, multiplication, division and average read two images from a fixed path, so change the `imread` paths in those functions to two images of the same size on your computer.

## Project structure

```
├── project.m            # App code and all image operations
├── Gui_interface.png    # Screenshot of the interface
└── README.md
```

## Team

- **Sherif Mohamed**: [GitHub](https://github.com/sherif-mohamed8) · [LinkedIn](https://www.linkedin.com/in/sherif-mohamed8)
- **Ahmed Noshy**: [GitHub](https://github.com/NASO7Y) · [LinkedIn](https://www.linkedin.com/in/nos7y/)

The project was first published at [NASO7Y/Digital-Image-Processing-Matlab](https://github.com/NASO7Y/Digital-Image-Processing-Matlab).

## Contact

**Sherif Mohamed**, AI Engineer

[GitHub](https://github.com/sherif-mohamed8) · [LinkedIn](https://www.linkedin.com/in/sherif-mohamed8) · [Portfolio](https://sherif-mohamed8.vercel.app/) · [sherif.mohamed82004@gmail.com](mailto:sherif.mohamed82004@gmail.com)
