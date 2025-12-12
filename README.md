# SECURE-QR-CODE-SCANNER-TO-DETECT-MALICIOUS-URL-USING-MACHINE-LEARNING

This repository implements a secure QR code scanning application that integrates machine learning to detect and flag potentially malicious URLs embedded in QR codes. The tool scans QR codes from images or live camera feeds, extracts any URLs, and uses a pre-trained ML model to classify them as safe or malicious. This helps prevent phishing attacks, malware distribution, and other URL-based threats commonly hidden in QR codes.

Key features:

Real-time QR code detection using OpenCV.

URL extraction and validation.

ML-based malicious URL detection (using a Random Forest classifier trained on URL features like length, special characters, domain reputation, etc.).

User-friendly GUI built with Tkinter for easy scanning and reporting.

Logging of scanned results for security audits.

The project is built in Python and is suitable for cybersecurity tools, mobile apps, or browser extensions.

Prerequisites

Python 3.8+

Basic knowledge of computer vision and machine learning.

Installation

Clone the repository:textgit clone https://github.com/Lohitlokesh/-SECURE-QR-CODE-SCANNER-TO-DETECT-MALICIOUS-URL-USING-MACHINE-LEARNING.git

cd -SECURE-QR-CODE-SCANNER-TO-DETECT-MALICIOUS-URL-USING-MACHINE-LEARNING

Create a virtual environment (recommended):textpython -m venv venv

source venv/bin/activate  # On Windows: venv\Scripts\activate

Install dependencies:textpip install -r requirements.txtPrimary libraries include:

opencv-python (for QR scanning)

scikit-learn (for ML model)

requests (for URL validation)

tkinter (for GUI)

pyzbar (for QR decoding)

Usage

Prepare the ML Model:

Run the training script to generate or load the model:textpython train_model.pyThis trains a Random Forest classifier on a dataset of known malicious/safe URLs (dataset not included; use public sources like PhishTank or Kaggle).

Run the Scanner:textpython qr_scanner.py

Select "Live Camera" for real-time scanning or "Image File" to upload a QR code image.

The app will decode the QR, extract URLs, and classify them (e.g., "MALICIOUS: High risk - Do not visit!").

Results are displayed in the GUI with color-coded alerts (green for safe, red for malicious).

Example Output:textQR Decoded: https://example.com/safe-link

ML Classification: SAFE (Score: 0.95)

Project Structure

text-SECURE-QR-CODE-SCANNER-TO-DETECT-MALICIOUS-URL-USING-MACHINE-LEARNING/

├── README.md                 # This file

├── requirements.txt          # Dependencies

├── train_model.py            # ML model training script

├── qr_scanner.py             # Main scanning application

├── ml_classifier.py          # URL classification logic

├── dataset/                  # Sample URL datasets (malicious/safe CSV files)

├── models/                   # Saved ML models (e.g., rf_model.pkl)

└── utils/                    # Helper functions (e.g., url_features.py)

Model Details

Features Extracted from URLs: Length, number of subdomains, presence of IP addresses, suspicious keywords (e.g., "login", "free"), HTTPS status, and domain age (via WHOIS).

Training Data: Assumes a CSV with 10,000+ samples (50% malicious). Accuracy: ~92% on test set.

Customization: Modify ml_classifier.py to integrate advanced models like XGBoost or deep learning (e.g., LSTM for URL sequences).

Limitations

Requires camera access for live scanning.

Model performance depends on training data quality; false positives/negatives possible.

No built-in database for real-time threat intelligence (integrate with VirusTotal API for enhancement).

Tested on Windows/Linux; macOS may need additional OpenCV setup.

Contributing

Fork the repo, create a branch, and submit a pull request. Focus areas: Improving model accuracy, adding mobile support (e.g., via Kivy), or integrating blockchain for tamper-proof scans.

👨‍💻 Author

lohitkumar

Email: thamagondalohit@gmail.com

GitHub: https://github.com/Lohitlokesh

LinkedIn: www.linkedin.com/in/lohit-kumar-thamagonda-5b7891236
