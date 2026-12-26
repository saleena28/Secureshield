# Secureshield
Web Application Vulnerability Scanner
 
SecureShield is a lightweight Python-based web application, security assessment tool designed to identify common website security weaknesses and generate structured
vulnerability assessment reports.
 
## Project Overview
 
SecureShield aims to automate basic web application
security assessments by analyzing HTTP security headers,
SSL/TLS certificates, network ports, and common
web security misconfigurations.
 
The project is developed for educational purposes
and authorized security testing.
 
## Objectives
 
- Identify missing HTTP security headers
- Analyze SSL/TLS certificate validity
- Identify open TCP ports
- Detect common security misconfigurations
- Categorize security findings by severity
- Generate structured vulnerability reports
- Recommend mitigation measures
 
## Planned Security Features
 
### 1. Website Reconnaissance
- HTTP response header collection
- IP address resolution
- Web server identification
- Basic technology detection
 
### 2. HTTP Security Header Analysis
Checks for:
 
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security
 
### 3. SSL/TLS Assessment
- Certificate validity checking
- Certificate expiration detection
- Basic SSL/TLS configuration assessment
 
### 4. Port Scanning
Checks common TCP ports associated with:
 
- HTTP
- HTTPS
- SSH
- FTP
- SMTP
 
### 5. Vulnerability Assessment
Identifies potential security risks, including:
 
- Missing security headers
- Invalid SSL certificates
- Unnecessary open ports
- Publicly accessible sensitive directories
- Insecure HTTP redirections
 
### 6. Vulnerability Reporting
Planned report formats:
 
- CSV
- JSON
 
Each finding includes:
 
- Vulnerability Name
- Severity
- Description
- Recommended Mitigation
 
##  Technology Stack
 
**Programming Language**
- Python
 
**Libraries**
- requests
- BeautifulSoup4
- python-nmap
- ssl
- socket
- pandas
- logging
 
**Development Environment**
- Kali Linux / Ubuntu
 
##  Ethical Usage
 
SecureShield is intended exclusively for
educational purposes and authorized
security assessments.
 
Only scan websites and systems that you
own or have explicit permission to test.

##  Future Enhancements

- Web-based dashboard
- Automated PDF reporting
- Enhanced vulnerability detection
- Improved severity classification
- Interactive security analytics
 
## Developer
 
**Saleena**
 
Cybersecurity Enthusiast | Python Developer
 
## Disclaimer
 
This project is intended for educational
and ethical security testing purposes only.
