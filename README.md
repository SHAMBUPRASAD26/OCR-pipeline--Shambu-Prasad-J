OCR and PII Extraction Pipeline for Handwritten Documents

This project implements an end-to-end OCR and Personally Identifiable Information (PII) extraction pipeline for handwritten medical or clinical documents in JPEG format. The system extracts text from handwritten prescriptions, cleans the text, detects PII, and can optionally generate a redacted image that hides sensitive information.



Features

• Image pre-processing (grayscale, noise removal, adaptive threshold, deskewing)  
• OCR using Tesseract OCR  
• Text cleaning using regular expressions  
• PII detection using regex for:
  - Phone numbers
  - Email addresses
  - Date of birth
  - Aadhaar/PAN style IDs
  - Names and address heuristics
• Optional redacted image output (blacks out detected PII)
• Saves both OCR cleaned text and redacted image to output folder



Project Structure

securelytix aiml assignment
│
├─ data
│   ├─ samples                -> input handwritten JPEG images
│   └─ outputs                -> OCR text output + redacted images
│
├─ notebooks
│   └─ ocr_pii_pipeline.ipynb -> main notebook containing full pipeline
│
├─ requirements.txt
├─ README.md
└─ .gitignore



Setup and Installation

Step 1: Create and activate virtual environment
    python -m venv .venv
    .\.venv\Scripts\Activate.ps1

Step 2: Install dependencies
    pip install -r requirements.txt

Step 3: Install Tesseract OCR
Download from: https://github.com/UB-Mannheim/tesseract/wiki

Default installation path on Windows:
    C:\Program Files\Tesseract-OCR\tesseract.exe

In the notebook, update this line if the path is different:
    pytesseract.pytesseract.tesseract_cmd = r"your_path_to_tesseract.exe"



How to Run

1. Open the notebook:
       notebooks/ocr_pii_pipeline.ipynb
2. Run all cells from top to bottom.
3. The notebook will automatically:
       - Load and preprocess the input image
       - Perform OCR and clean the text
       - Detect PII
       - Generate a redacted image
       - Save final outputs inside data/outputs



Output

After running the notebook, the following files will be generated inside data/outputs:

• <filename>_ocr.txt         -> cleaned OCR text  
• <filename>_redacted.jpg    -> redacted image with PII covered  

A screenshot of the notebook with PII results and redacted image can be taken for assignment submission.



Tools and Technologies Used

• Python  
• OpenCV and Pillow for image processing  
• Tesseract OCR via pytesseract  
• Regex-based PII extraction  
• Jupyter Notebook (VS Code)



Important Note

This project is developed purely for academic and research purposes. It should not be used for commercial or diagnostic purposes. Handle personal medical data ethically and responsibly.



Author

Shambu Prasad Jakka  
GitHub: https://github.com/SHAMBUPRASAD26
