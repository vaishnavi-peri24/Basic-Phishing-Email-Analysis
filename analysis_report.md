# Phishing Email Analysis Report

## 1. Objective
The objective of this analysis is to examine a suspicious email and determine whether it is a phishing attempt by analyzing the sender details, email content, and embedded URLs using basic threat analysis techniques and open-source tools.

## 2. Email Overview
The analyzed email claimed to be from a legitimate organization and requested immediate action from the recipient. The email contained urgent language and included a link prompting the user to verify account information.

Observed characteristics:
- Urgent and threatening tone
- Request for immediate action
- Embedded link directing the user to an external website

## 3. Initial Manual Analysis

### Sender Analysis
1. The sender email address did not match the official domain of the organization it claimed to represent.
2. The domain name closely resembled a legitimate brand but contained slight variations, indicating possible spoofing.

### Content Analysis
1. The email used social-engineering techniques such as urgency and fear (e.g., account suspension warnings).
2. The message attempted to pressure the user into clicking a link without providing proper verification details.
3. These indicators raised initial suspicion of a phishing attempt.

## 4. URL Analysis
Suspicious URL: http://amazon.verify-login[.]ru

## 5. VirusTotal Analysis
**Tool used:** VirusTotal

- The URL did not show significant existing community comments or widespread detections.
- The lack of prior detection suggests the URL may be newly created or low-volume.
- Despite limited reputation data, the domain structure, unusual top-level domain, and context within the email indicate potential risk.
- VirusTotal results alone were not sufficient to consider the URL safe.

## 6. URLScan Analysis
**Tool used:** URLScan.io

- URLScan returned an HTTP 400 DNS error indicating that the domain could not be resolved to a valid IP address at the time of analysis.
- This suggests that the domain may be newly created, inactive, or already taken down after use. In the context of a phishing email, non-resolving or short-lived domains are commonly associated with phishing campaigns attempting to evade detection.
- The inability to resolve the domain further supports the suspicion that the link is malicious rather than legitimate.

## 7. Indicators of Compromise (IOCs)
The following Indicators of Compromise were identified during the analysis:
- Malicious URL: http://amazon.verify-login[.]ru
- Suspicious domain: verify-login.ru
- Spoofed sender email address: support@amaz0n-secure.com

## 8. Final Verdict
Based on the analysis of sender details, social-engineering language, and embedded URL behavior using VirusTotal and URLScan, the email is classified as a phishing email. The spoofed sender domain, urgent messaging, brand impersonation, and use of a suspicious, non-resolving URL indicate an attempt to deceive users into providing sensitive information. Multiple indicators collectively support the phishing classification.

## 9. Key Learnings
- Phishing emails often rely on urgency and brand impersonation rather than technical sophistication.
- Newly created malicious URLs may not yet have strong reputation data.
- Combining manual inspection with multiple tools provides a more reliable assessment than relying on a single detection source.
