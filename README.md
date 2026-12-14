# PhishNet – Phishing Detection Web Application

PhishNet is a Flask-based web application that checks submitted URLs or text for common phishing indicators. It assigns a rule-based risk score and displays a result as **Legitimate**, **Suspicious**, or **Phishing**.

**Live Demo:** https://phishnet-1-yghs.onrender.com/

> **Important:** The current web application uses keyword-based rules for its live scan results. The separate TF-IDF and Logistic Regression model included in this repository is a small training demonstration and is not currently used for Flask predictions. The risk score is a heuristic score, not a statistically calibrated probability or a guarantee that a URL is safe.

## Features

- Scan URLs or text for common phishing-related keywords.
- Calculate a heuristic risk score from 0 to 100.
- Classify scan results as Legitimate, Suspicious, or Phishing.
- Analyze URL indicators such as domain length, credential-bait keywords, selected high-risk top-level domains, and HTTPS usage.
- Return URL analysis details through the `/scan` JSON API.
- Save scan records in a local SQLite database.
- Retrieve the latest 10 scan records through the `/history` endpoint.
- Train a separate TF-IDF + Logistic Regression example model using `train_model.py`.

  
## Screenshots

### Homepage
![PhishNet Homepage](phishnet-homepage.png)

### Phishing Detection Result
![PhishNet Detection Result](phishnet-result.png)


## Technology Stack

- **Backend:** Python, Flask
- **Frontend:** HTML, CSS, JavaScript
- **Storage:** SQLite
- **Model Training:** pandas, scikit-learn

## Project Structure

```text
PhishNet/
├── app.py
├── train_model.py
├── model.pkl
├── vectorizer.pkl
├── requirements.txt
├── requirements-train.txt
├── Procfile
├── README.md
├── .gitignore
├── templates/
│   └── index.html
├── static/
│   └── style.css
└── php/
    ├── db.php
    └── save_scan.php
```

The PHP files are included in the source repository but are not used by the current Flask application. The active scan-history implementation uses SQLite in `app.py`.

## Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/icchayadav16/PhishNet.git
cd PhishNet
```

### 2. Create and Activate a Virtual Environment

**Windows – Command Prompt:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Windows – PowerShell:**

```bash
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the Application

```bash
python app.py
```

Open http://127.0.0.1:5000 in your browser.

The SQLite database (`scans.db`) is created automatically when the application starts. It is excluded from Git through `.gitignore`.

## Optional: Train the Demonstration Model

The repository also contains a separate example training script.

Install its dependencies:

```bash
pip install -r requirements-train.txt
```

Run the training script:

```bash
python train_model.py
```

This script trains a TF-IDF vectorizer and Logistic Regression classifier on a very small, hard-coded sample of URLs, then saves `model.pkl` and `vectorizer.pkl`.

**Note:** This model is not connected to the current live scan prediction logic. The Flask application calculates its scan score using keyword rules in `app.py`. The sample dataset is for demonstration only and is not suitable for evaluating real-world phishing detection performance.

## API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/` | GET, POST | Displays the web interface and handles form-based scans. |
| `/scan` | POST | Accepts JSON input and returns a rule-based scan result with URL analysis. |
| `/history` | GET | Returns the latest 10 scan records as JSON. |

### Example `/scan` Request

```json
{
  "url": "https://example.com"
}
```

## Limitations

- Keyword and URL-pattern checks can produce false positives and false negatives.
- HTTPS alone does not mean a website is trustworthy.
- A low risk score does not prove that a URL is safe.
- The included machine-learning model is trained on a tiny sample dataset and is not used for live predictions.
- This project is an educational demonstration, not a replacement for professional security tools.

## Future Improvements

- Connect the trained machine-learning model to the Flask prediction route.
- Train and evaluate the model using a larger, reliable, labelled dataset.
- Add validation and safer URL parsing.
- Improve scan-history management and deployment-ready database configuration.
- Add automated tests and report model evaluation metrics.

## Author

**Iccha Ramprasad Yadav**  
Computer Science

---

If you find this project useful, feel free to ⭐ the repository.
