# web-security-labs-writeups
PortSwigger Web Security Academy — SQL Injection Labs

Maintained by: Kudakwashe Pondani
Focus: Web Application Security, Vulnerability Analysis & Defensive Remediation
Hands-on write-ups documenting the detection, exploitation, and remediation of SQL Injection vulnerabilities completed on PortSwigger Web Security Academy using Burp Suite.

📂 Solved SQL Injection Labs


Lab #	Lab Title	Technique	Defensive Takeaway
LAB-01
	SQL injection vulnerability in WHERE clause allowing retrieval of hidden data	Boolean OR 1=1-- injection	Parameterized queries (Prepared Statements)
LAB-02
	SQL injection vulnerability allowing login bypass	Authentication query comment injection (administrator'--)	Prepared statements & strict auth checks
LAB-03
	Blind SQL injection with conditional responses	Boolean-based inference (TrackingId cookie)	Parameterize cookie/header inputs


🛠️ Tools Used

• Burp Suite Community / Professional (Proxy, Repeater, Intruder)
• Browser Developer Tools

📜 Related Certifications

CompTIA PenTest+ | CompTIA Security+ | Microsoft SC-200

# LAB-01: SQL Injection in WHERE Clause Allowing Retrieval of Hidden Data

**Difficulty:** Apprentice | **Category:** In-Band SQL Injection  
**Tools:** Burp Suite Proxy, Burp Repeater 
