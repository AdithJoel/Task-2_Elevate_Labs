# Task-2_Elevate_Labs
CYBER SECURITY INTERNSHIP – TASK 2
Phishing Email Analysis
Task Objective

The goal of this task is to analyze a phishing email and identify common phishing characteristics such as spoofed sender address, suspicious links, urgent language, and email header issues.

Tools Used

Email client (phishing email screenshot)

Mailtower Email Header Analyzer (free online tool)

No paid tools were used.

Phishing Email Sample

A suspicious email pretending to be from Microsoft Office 365 was analyzed.
The email claimed a high-severity security alert and asked the user to click a button to view alert details.

Steps Followed 
1. Sample Phishing Email

A fake Office 365 security alert email was selected for analysis.

2. Sender Email Check

The sender name showed Microsoft, but the email address came from a non-Microsoft domain.
This shows email spoofing.

3. Email Header Analysis

Using the online header analyzer, the following results were found:

SPF: Failed

DKIM: Failed

DMARC: Failed (policy reject)

This proves the email was not sent from an authorized server.

4. Suspicious Links

The email included a “View alert details” button which is suspicious.
Real Microsoft alerts are viewed by logging into the official Microsoft portal, not via email links.

5. Urgent or Threatening Language

The email used words like:

High-severity alert

Immediate action required

This is done to pressure the user into clicking quickly.

6. Mismatched Domains

Different domains were used in:

From address

Reply-To address

Message ID

Legitimate emails usually use one official domain.

7. Spelling or Grammar

The email looked professional but lacked proper personalization, which is common in phishing emails.

Phishing Indicators Summary

Fake sender email address

Brand impersonation (Microsoft Office 365)

Urgent and fear-based language

Suspicious button/link

SPF, DKIM, DMARC failures

Domain mismatches

Conclusion:
This email is a phishing attempt designed to trick users into clicking malicious links and stealing credentials.

Actions on Phishing Emails

Do not click links or attachments

Report the email as phishing

Delete the email

Inform the IT/security team
