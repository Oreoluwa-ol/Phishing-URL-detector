# Phishing URL Detector 🔐

A Python-based cybersecurity tool that analyzes URLs for common indicators associated with phishing attempts.

## 📌 Project Overview

Phishing attacks often use deceptive URLs to trick users into visiting malicious websites or revealing sensitive information.

This project was built to explore how simple security heuristics can be implemented in Python to identify potentially suspicious URLs.

The tool analyzes a URL against multiple indicators and provides warnings when suspicious characteristics are detected.

## 🚀 Features

The detector checks for:

- 🔗 HTTP/HTTPS URL format
- 🌐 IP addresses used instead of domain names
- ⚠️ Suspicious keywords such as `login`, `verify`, `account`, `secure`, and `banking`
- 🔢 Numbers within URLs
- 📏 Unusually long URLs
- 🚨 Suspicious `@` symbols

## ⚙️ How It Works

The user enters a URL, and the program evaluates it against several predefined security checks.

If a suspicious characteristic is detected, the tool displays a warning explaining what was identified.

The detector uses **heuristic-based analysis**, meaning that a warning indicates that a URL has suspicious characteristics — it does not guarantee that the URL is malicious.

## 🛠️ Technologies Used

- Python
- `ipaddress` module
- Conditional statements
- Lists
- Loops
- String methods
- Exception handling

## ▶️ How to Run

1. Clone the repository:

```bash
git clone https://github.com/Oreoluwa-ol/phishing-url-detector.git

2. Navigate into the project directory:
cd "PHISHING URL DETECTOR"

3.Run the program:
py phishing_url_detector.py

Enter a URL when prompted.
💡 Example
Enter a URL: http://192.168.1.25/account

This is a valid URL.
Warning: URL uses an IP address instead of a domain.
Warning: This URL may be a phishing attempt.
Warning: This URL contains numbers, which may indicate a phishing attempt.

What I Learned

Building this project helped me strengthen my understanding of:

Python conditional logic
String manipulation and methods
Lists and iteration
Exception handling with try and except
URL analysis
Basic phishing detection concepts
Debugging and testing security logic
Using Git and GitHub to manage and document projects
⚠️ Disclaimer

This tool is an educational project and should not be treated as a definitive phishing detection system. A URL being flagged does not necessarily mean it is malicious, and an unflagged URL is not guaranteed to be safe.

👩🏽‍💻 Author
OREOLUWA 
