# OWASP ZAP Web Application Security Lab (DVWA)

## Overview
This lab demonstrates the use of **OWASP ZAP (Zed Attack Proxy)** to identify common web application vulnerabilities in a controlled and authorized environment using **DVWA (Damn Vulnerable Web Application)**.

The exercise focuses on:
- Passive and active scanning
- Application mapping and spidering
- Alert analysis
- Mapping findings to the **OWASP Top 10**

---

## Objectives
By completing this lab, you will be able to:
- Configure OWASP ZAP for web application security testing
- Capture and analyze HTTP traffic via proxy
- Perform spidering to enumerate application endpoints
- Conduct active vulnerability scans
- Interpret ZAP alerts and risk levels
- Map findings to OWASP Top 10 categories

---

## Lab Environment

### Tools Used
- OWASP ZAP 2.13.0
- DVWA (Damn Vulnerable Web Application)
- Web browser (Firefox / Chromium)

### Target Application
- URL: `http://172.17.0.2`
- Application: DVWA
- Security Level: Low (for learning purposes)

> ⚠️ **Authorization Notice**  
> All testing was performed against a deliberately vulnerable application in a controlled lab environment.

---

## Step-by-Step Methodology

### 1. Launch OWASP ZAP
- Start OWASP ZAP in **Standard Mode**
- Confirm the proxy is running on `localhost:8080`

### 2. Configure Browser Proxy
- Proxy Host: `127.0.0.1`
- Proxy Port: `8080`
- Navigate to the DVWA application

### 3. Manual Browsing (Passive Scanning)
- Log in to DVWA
- Navigate through available pages
- Allow ZAP to capture and analyze traffic passively

### 4. Site Enumeration
- Review discovered URLs in the **Sites** tree
- Identify pages such as:
  - `/dvwa/login.php`
  - `/phpinfo.php`
  - `/robots.txt`
  - `/sitemap.xml`

### 5. Spider the Application
- Right-click the target in ZAP
- Select **Attack → Spider**
- Allow ZAP to enumerate additional paths and parameters

### 6. Active Scan
- Right-click the target site
- Select **Attack → Active Scan**
- Use default scan policies
- Monitor scan progress and generated alerts

---

## Results and Findings

### High Risk
- **Remote Code Execution (CVE-2012-1823)**
  - Indicates vulnerable PHP CGI configuration

### Medium Risk
- **Cross-Site Scripting (XSS)**
  - User input not properly sanitized

### Low Risk
- Missing Content Security Policy (CSP)
- Cookies missing `HttpOnly` and `Secure` flags
- Server version disclosure

### Informational
- Authentication request identified
- Session management observations

---

## OWASP Top 10 Mapping

| Finding | OWASP Category |
|-------|---------------|
| Remote Code Execution | A03: Injection |
| Cross-Site Scripting | A03: Injection |
| Missing Security Headers | A05: Security Misconfiguration |
| Insecure Cookies | A02: Cryptographic Failures |

---

## Conclusion
This lab demonstrated how OWASP ZAP is used in real-world web application security testing to identify vulnerabilities early in the assessment lifecycle. By combining manual interaction, passive analysis, spidering, and active scanning, security analysts can effectively assess application risk and support remediation efforts aligned with OWASP standards.

---

## Key Takeaways
- OWASP ZAP is an effective and accessible web application security testing tool
- Passive and active scans serve complementary purposes
- Findings must be reviewed, validated, and contextualized
- Security testing must always be authorized and controlled
