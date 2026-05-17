# OptiText

An OCR-to-speech tool using Python, OpenCV, Tesseract, and pyttsx3.

## Setup Instructions

1. Install [Tesseract OCR](https://github.com/tesseract-ocr/tesseract).
   - On Windows: download the installer and check "Add Tesseract to system PATH".
   - On macOS/Linux: install via package manager (`brew install tesseract` or `sudo apt install tesseract-ocr`).

2. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/OptiText.git
   cd OptiText
3. Install dependencies:
bash
pip install -r requirements.txt

4. Run the program:
bash
python main.py


#Usage
Press r to capture an image from the camera.

Press q to quit the camera preview.

The program will read text from images/6.png and speak it aloud.