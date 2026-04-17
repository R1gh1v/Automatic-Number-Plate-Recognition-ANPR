# Vehicle Registration Plate Detection & Recognition

## Project Overview
This project implements an **Automatic Number Plate Recognition (ANPR)** system using Python and Computer Vision. The pipeline identifies a vehicle's license plate within an image, crops the detected region, and uses Optical Character Recognition (OCR) to extract the alphanumeric text.

## Technical Workflow
The detection process follows these key image processing steps:
1. **Preprocessing**: Conversion to grayscale and application of bilateral filters to reduce noise while preserving edges.
2. **Edge Detection**: Using the Canny algorithm to identify structural boundaries.
3. **Contour Detection**: Finding closed shapes and filtering them to locate the rectangular profile of a license plate.
4. **Masking & Cropping**: Isolating the specific plate region from the rest of the image.
5. **Character Recognition**: Utilizing **EasyOCR** to translate the visual plate into digital text.

## Visual Pipeline
Below are the stages of the detection process in chronological order:

### 1. Edge Detection & Contours
![Edge Detection](https://github.com/R1gh1v/Automatic-Number-Plate-Recognition-ANPR/blob/main/Screenshot%202026-04-18%20012405.png?raw=true)
*Applying Canny edge detection and locating the contours of the vehicle.*

### 2. Localization
![Plate Localization](https://github.com/R1gh1v/Automatic-Number-Plate-Recognition-ANPR/blob/main/Screenshot%202026-04-18%20012421.png?raw=true)
*Filtering contours to find the four-sided polygon representing the plate.*

### 3. Cropped Result
![Cropped Plate](https://github.com/R1gh1v/Automatic-Number-Plate-Recognition-ANPR/blob/main/Screenshot%202026-04-18%20012447.png?raw=true)
*The isolated license plate ready for OCR processing.*

### 4. Final Recognition
![Final Result](https://github.com/R1gh1v/Automatic-Number-Plate-Recognition-ANPR/blob/main/Screenshot%202026-04-18%20012336.png?raw=true)
*The system successfully identifies and overlays the extracted text onto the original image.*

## Tools & Libraries
* **Python**: Core programming language.
* **OpenCV**: Used for image manipulation, filtering, and contouring.
* **EasyOCR**: For high-accuracy text extraction.
* **Matplotlib**: For visualizing the processing steps.

## How to Run
1. Clone the repository.
2. Install dependencies:  
   `pip install easyocr opencv-python matplotlib`
3. Open `Vehicle_Registration_Plate_detection.ipynb` in Jupyter Notebook or VS Code.
4. Run the cells to process your own vehicle images.
