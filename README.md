# OCR Text Extraction App

This is a simple OCR (Optical Character Recognition) application that uses Tesseract OCR, EasyOCR, Mistral AI, or OpenAI to extract text from PDFs and images, displaying the results in markdown format.

## Prerequisites

1. **Install Tesseract OCR on your system (Required for Tesseract engine)**:

   - **For Windows**: Download and install from [Tesseract GitHub Releases](https://github.com/UB-Mannheim/tesseract/wiki)
     - Recommended installation path: `C:\Users\<YourUsername>\AppData\Local\Programs\Tesseract-OCR`
     - **Important**: Note the installation path, as it needs to be configured in the app
   - For macOS: `brew install tesseract`
   - For Ubuntu/Debian: `sudo apt-get install tesseract-ocr`

2. **Configure Tesseract Path (Windows only)**:

   - After installing Tesseract, update the path in `app.py` and `ocr_models/tesseract_ocr.py`
   - Find this line and update it with your Tesseract installation path:

   ```python
   tesseract_path = r'C:\Users\HP\AppData\Local\Programs\Tesseract-OCR\tesseract.exe'
   ```

3. Install Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

   _Note: `requirements.txt` includes packages like `torch` and `torchvision` needed for EasyOCR._

4. Set up environment variables (Optional, only if using API-based engines):
   - Create a `.env` file in the project root (though the app now supports entering keys via the UI)
   - Add your API keys if you want to use Mistral or OpenAI:
   ```
   MISTRAL_API_KEY=your_mistral_key_here
   OPENAI_API_KEY=your_openai_key_here
   ```
   _(You can also enter/manage API keys directly in the app's UI)_

## Usage

1. Run the application:

   ```bash
   python app.py
   ```

2. The application will open in your default web browser
3. Upload a PDF or image containing text (Only image, screenshot of typed text)
4. Choose your preferred OCR engine from the available options:
   - Tesseract: Free, open-source engine running locally. Requires installation (see Prerequisites).
   - EasyOCR: Free, open-source engine running locally. Generally good accuracy, installed via pip.
   - Mistral: AI-powered OCR. Requires a Mistral API key.
   - OpenAI: AI-powered OCR (uses GPT-4 Vision model). Requires an OpenAI API key.
5. The extracted text will be displayed in markdown format
   - For PDFs, each page's text will be separated by a line of equal signs
   - For images, the text will be displayed as is
6. Download the results in either TXT or MD format

## Features

- Simple and intuitive interface
- Supports both PDF and image files
- Handles multi-page PDFs
- Displays results in markdown format
- Multiple OCR engine options:
  - **Tesseract OCR** (free, open-source, local, requires separate install)
    - Uses subprocess for direct execution for better reliability
    - Configurable language and page segmentation mode (PSM)
    - Automatic retry with alternative PSM if initial attempt fails
  - **EasyOCR** (free, open-source, local, installed via pip)
  - **Mistral AI OCR** (AI-powered, requires API key)
  - **OpenAI OCR** (AI-powered via GPT-4 Vision, requires API key)
- Download results in multiple formats (TXT, MD, DOC)
- Preserves document layout and formatting (primarily with Tesseract/EasyOCR)
- API Key management directly within the UI for Mistral and OpenAI
- Robust error handling and logging

## Technical Details

### Tesseract Integration

- Tesseract is called directly via subprocess with the executable path configured
- Supports multiple page segmentation modes (PSM) for improved accuracy
- Language support: English (eng) - configurable in `ocr_models/tesseract_ocr.py`
- Automatically handles image format conversion for optimal OCR results
