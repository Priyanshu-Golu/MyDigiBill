# 📄 Digi-planner – Intelligent OCR & NLP-Based Receipt and Invoice Digitizer

## Overview

Digi-planner is an AI-powered expense management application that automates receipt and invoice processing using **Optical Character Recognition (OCR)**, **Natural Language Processing (NLP)**, and **data analytics**. It extracts key financial information from images and PDFs, validates the data, stores it securely, and provides interactive dashboards for expense analysis.

---

## ✨ Features

* 📤 Upload receipts and invoices (JPG, PNG, PDF)
* 🔍 OCR-based text extraction using Tesseract & PaddleOCR
* 🤖 Intelligent field extraction with NLP (spaCy & Regex)
* 📅 Automatic extraction of:

  * Vendor Name
  * Transaction Date
  * Total Amount
  * Tax Amount
  * Expense Category
* 🔄 Duplicate receipt detection
* 🧹 Data validation and cleaning
* 📊 Interactive analytics dashboard
* 📈 Monthly spending trends
* 🏪 Vendor-wise expense analysis
* 🥧 Category-wise spending distribution
* ⚠️ Anomaly detection for unusual transactions
* 📥 Export reports in CSV, Excel, PDF, and JSON formats
* 🌐 Multilingual support

---

## 🏗️ System Architecture

```
Receipt/Image Upload
        │
        ▼
 Image Preprocessing
        │
        ▼
 OCR Engine
(Tesseract / PaddleOCR)
        │
        ▼
NLP & Field Extraction
 (spaCy + Regex + Gemini)
        │
        ▼
Validation & Cleaning
        │
        ▼
 Receipt Vault (SQLite)
        │
        ▼
Analytics Dashboard
 (Plotly + Streamlit)
```

---

## 🛠️ Technology Stack

### Frontend

* Streamlit
* HTML
* CSS

### Backend

* Python
* Pandas
* NumPy

### OCR

* Tesseract OCR
* PaddleOCR
* pdf2image
* OpenCV

### NLP

* spaCy
* Regular Expressions
* Google Gemini API

### Database

* SQLite
* SQLAlchemy

### Visualization

* Plotly
* Matplotlib

---

## 📂 Project Structure

```
Digi-planner/
│── app.py
│── requirements.txt
│── receipts/
│── database/
│── templates/
│── utils/
│── models/
│── exports/
│── assets/
│── README.md
```

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Digi-planner.git

cd Digi-planner
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run app.py
```

---

## 📋 Workflow

1. Upload receipt/invoice
2. Image preprocessing
3. OCR text extraction
4. NLP-based field extraction
5. Data validation
6. Duplicate detection
7. Store in Receipt Vault
8. Generate analytics dashboard
9. Export reports

---

## 📊 Dashboard Includes

* Total Expenses
* Total Tax Paid
* Number of Receipts
* Average Transaction Value
* Monthly Spending Trends
* Category Distribution
* Vendor Statistics
* Outlier Detection

---

## 🎯 Future Enhancements

* Mobile Application (Android/iOS)
* ERP Integration
* Banking API Integration
* AI-based Spending Prediction
* Cloud Deployment
* Automated Reimbursement Workflow
* Advanced Security (AES-256 & RBAC)

---

## 📸 Screenshots

Add screenshots here:

* Dashboard
* Upload Page
* Receipt Processing
* Analytics View

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push to your branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Authors

**Digi-planner Team**

AI-powered Receipt & Invoice Digitizer for Intelligent Expense Management.

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.
