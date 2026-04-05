# Wapiti Web Vulnerability Scanning using OWASP Juice Shop

## Project Overview

This project demonstrates **Web Vulnerability Scanning using Wapiti** on **OWASP Juice Shop**, a deliberately vulnerable web application. The objective is to identify common web vulnerabilities such as **SQL Injection, Cross-Site Scripting (XSS), and File Disclosure**.

---

## Technologies Used

- Docker  
- OWASP Juice Shop  
- Wapiti3  
- Python  
- HTML Report Generation  

---

## Prerequisites

Make sure the following are installed:

- Docker  
- Python 3.10 or higher  
- pip  
- Web Browser (Chrome / Edge)  

---

## Step-by-Step Execution

### 1. Run OWASP Juice Shop using Docker

```bash
docker run -d -p 3001:3000 bkimminich/juice-shop
```

---

### 2. Verify Container is Running

```bash
docker ps
```

---

### 3. Open Application in Browser

Open the following URL:

```
http://localhost:3001
```

---

### 4. Uninstall Existing Wapiti (Optional)

```bash
pip uninstall wapiti3
pip uninstall wapiti3
```

---

### 5. Upgrade pip

```bash
python -m pip install --upgrade pip
```

---

### 6. Install Wapiti

```bash
pip install wapiti3
```

---

### 7. Verify Wapiti Installation

```bash
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe --help
```

---

## Vulnerability Scans

### 8. Basic Scan

```bash
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 -f html -o report
```

---

### 9. Crawling Test

```bash
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 --scope domain
```

---

### 10. SQL Injection Scan

```bash
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 --module sql
```

---

### 11. XSS Scan

```bash
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 --module xss
```

---

### 12. File Disclosure Scan

```bash
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 --module file
```

---

### 13. Full Vulnerability Scan

```bash
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 -f html --level 2
```

---

## View Generated Report

Navigate to report folder:

```bash
cd report
```

OR

```bash
cd C:\Users\manas.wapiti\generated_report
```

---

## Open Report in Browser

Open:

```
index.html
```

OR

```
localhost_3001_*.html
```

---

## Stop Docker Container (Optional)

List containers:

```bash
docker ps
```

Stop container:

```bash
docker stop <container_id>
```

---

## Output

The scanner generates:

- HTML Vulnerability Report  
- Identified Security Issues  
- Severity Levels  
- Affected URLs  

---

## Vulnerabilities Detected

- SQL Injection  
- Cross Site Scripting (XSS)  
- File Disclosure  
- Security Misconfiguration  
- Information Leakage  

---

## Learning Outcomes

- Understanding Web Vulnerability Scanning  
- Using OWASP Juice Shop for testing  
- Using Wapiti scanner  
- Generating vulnerability reports  
- Security testing workflow  

---

## Project Structure

```
project/
│
├── report/
│   ├── index.html
│   └── vulnerability files
│
├── README.md
└── execution steps
```

## References

- OWASP Juice Shop  
- Wapiti Documentation  
- Docker Documentation  
