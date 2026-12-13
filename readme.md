# ⚠️ SQL Injection Testing Tool

A lightweight, multi-threaded command-line tool built in Python to test web applications and lab environments for SQL injection (SQLi) vulnerabilities. Designed for security students, developers, and ethical hackers.

---

## 🚀 Key Features

- **GET & POST Support:** Test query parameters or form data.
- **Dual Detection:** Checks for database error disclosures and time-based blind delays.
- **Multi-Threaded:** Fast concurrent payload scanning.
- **Report Export:** Automatically save test results to a clean JSON report.

---

## 📥 Installation

Make sure you have Python 3.x installed, then install the required `requests` library:

```bash
pip install requests
```

---

## 🎮 How to Run

### 1. Basic GET Scan
Test a standard URL query parameter (default parameter is `id`):
```bash
python app.py "http://localhost/vulnerable.php?id=1"
```

### 2. Custom Parameter Scan
Specify a different target parameter name using `-p`:
```bash
python app.py "http://localhost/search.php?query=test" -p query
```

### 3. POST Form Scan & Save Report
Test a login or form submission with POST data and save the findings to a JSON file (`report.json`):
```bash
python app.py "http://localhost/login.php" -m POST -p username --post-data "username=admin&password=123" -o report.json
```

---

## 📋 Command-Line Options Reference

| Flag | Argument | Description |
| :--- | :--- | :--- |
| `url` | *Required* | The target URL you want to test |
| `-p` | `PARAM` | Target parameter name to inject (default: `id`) |
| `-m` | `GET/POST` | HTTP Request Method (default: `GET`) |
| `--post-data` | `DATA` | POST body parameters string (e.g. `"user=admin&pass=123"`) |
| `-t` | `SECONDS` | Request timeout limit (default: 7s) |
| `-d` | `SECONDS` | Delay interval between requests (default: 0.2s) |
| `-o` | `FILE.json` | Save scan summary and findings to a JSON report |

---

## 📊 Sample Output

### Terminal Scan Output Example
```text
2026-12-13 18:40:00,123 - INFO - Starting SQL Injection scan on http://localhost/vulnerable.php?id=1 (Parameter: 'id', Method: GET)
2026-12-13 18:40:00,456 - INFO - Tested payload: ' OR 1=1-- - Safe
2026-12-13 18:40:00,789 - WARNING - VULNERABLE Found! Payload: ' OR 1=1-- | Triggered SQL error signature: 'SQL syntax'
2026-12-13 18:40:02,123 - WARNING - VULNERABLE Found! Payload: ' AND (SELECT 1 FROM (SELECT(SLEEP(3)))a)-- | Response delayed by 3.12s (Time-based blind SQLi)
2026-12-13 18:40:02,300 - INFO - Scan report saved to report.json
2026-12-13 18:40:02,305 - WARNING - Scan completed. Total vulnerabilities found: 2
```

---

## ⚠️ Disclaimer

This tool is strictly intended for **educational purposes, defensive verification, and ethical security testing in authorized lab environments** (such as DVWA or local staging servers). Never scan public websites without explicit written permission.
