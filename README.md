# Assignment 3 - Intrusion Detection System

This is a Node.js application that analyzes login logs to detect suspicious behavior such as brute force attacks and IP hopping.

## Installation

1. Ensure Node.js is installed.
2. Run `npm install` to install dependencies (none required for this project).

## Running the Application

Run the application with:

```bash
npm start
```

or

```bash
node app.js
```

The application will output log analysis, suspicious user detection, risk scores, and a security report to the console.

## Features

- Log Analysis: Count successful and failed logins, per-user attempts.
- Suspicious Behavior Detection: Identify brute force and IP hopping suspects.
- Risk Score Calculation: Assign scores based on failed logins and IP diversity.
- Security Report: Generate a comprehensive report with recommendations.

## Author

[Your Name]