# NIS_Wapiti

Wapiti Web Vulnerability Scanning using OWASP Juice Shop

This project demonstrates Web Vulnerability Scanning using Wapiti on OWASP Juice Shop, a deliberately vulnerable web application. The goal is to identify common vulnerabilities such as SQL Injection, XSS, and File Disclosure.

Project Overview

This project performs:

Running vulnerable web application (OWASP Juice Shop)
Installing Wapiti vulnerability scanner
Performing different vulnerability scans
Generating HTML vulnerability reports
Analyzing security weaknesses
Technologies Used
Docker
OWASP Juice Shop
Wapiti3
Python
HTML Report Generation
Prerequisites

Make sure you have installed:

Docker
Python 3.10+
pip
Web Browser (Chrome / Edge)
Step-by-Step Execution
1. Run OWASP Juice Shop using Docker
docker run -d -p 3001:3000 bkimminich/juice-shop
2. Verify Container is Running
docker ps
3. Open Application in Browser

Open:

http://localhost:3001
4. Uninstall Existing Wapiti (Optional)
pip uninstall wapiti3
pip uninstall wapiti3
5. Upgrade pip
python -m pip install --upgrade pip
6. Install Wapiti
pip install wapiti3
7. Run Wapiti using Full Path
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe --help
Vulnerability Scans
8. Basic Scan
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 -f html -o report
9. Crawling Test
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 --scope domain
10. SQL Injection Scan
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 --module sql
11. XSS Scan
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 --module xss
12. File Disclosure Scan
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 --module file
13. Full Vulnerability Scan
C:\Users\manas\AppData\Roaming\Python\Python312\Scripts\wapiti.exe -u http://localhost:3001 -f html --level 2
View Generated Report

Navigate to:

cd report

OR

cd C:\Users\manas.wapiti\generated_report
Open Report in Browser

Open:

index.html

OR

localhost_3001_*.html
Stop Docker Container (Optional)
docker ps

Then stop container:

docker stop <container_id>
Output

The scanner generates:

Vulnerability Report (HTML)
Identified Security Issues
Severity Levels
Affected URLs
Vulnerabilities Detected
SQL Injection
Cross Site Scripting (XSS)
File Disclosure
Security Misconfiguration
Information Leakage
