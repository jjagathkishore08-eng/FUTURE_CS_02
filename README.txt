Phishing Email Detection & Awareness System

Future Interns — Cyber Security Task 2 (2026)

📌 Project Overview

This project focuses on defensive phishing email analysis and employee awareness. Three email samples (Phishing, Suspicious, and Safe) were analysed by examining raw email headers, authentication results (SPF, DKIM, and DMARC), sender alignment, and email body indicators.

The project helps identify phishing attempts and understand how to distinguish malicious emails from suspicious and legitimate communications.

🎯 Objectives

- Analyse three email samples safely.
- Inspect raw email headers using online header analysis tools.
- Examine SPF, DKIM, and DMARC authentication results.
- Identify phishing indicators such as domain spoofing, urgency, mismatched Reply-To addresses, and risky links or attachments.
- Classify emails into Safe, Suspicious, and Phishing categories.
- Prepare an employee awareness report with security guidelines and prevention tips.

🛠️ Tools Used

- Google Admin Toolbox – Messageheader: Analyse email headers and authentication results.
- Notepad: Create and store sanitized email sample files.
- Canva: Design the final employee awareness report.
- GitHub: Store project documentation and evidence.

🛡️ Ethical & Safety Approach

- Performed passive, read-only email analysis.
- Did not click suspicious links.
- Did not open suspicious attachments.
- Defanged URLs using "hxxp://" and "[.]" to prevent accidental access.
- No exploitation, credential harvesting, or unauthorized testing was performed.

🔍 Analysis Summary & Findings

1. Sample 1 — Phishing (High Risk 🔴)

Sender: "security-alert@secure-account-verify.com"

Return-Path: "bounce@mailer-relay-9921.ru"

Email Authentication Results:

- SPF: Fail
- DKIM: None
- DMARC: Fail

Identified Red Flags:

- Suspicious sender domain.
- Return-Path mismatch.
- Urgent and threatening language ("within 24 hours").
- Generic greeting ("Dear User").
- Suspicious login link.

Final Classification: 🔴 PHISHING

Evidence Files:

- "evidence/sample1-phishing.txt"
- "evidence/screenshots/sample1-header.png"

2. Sample 2 — Suspicious (Medium Risk 🟠)

Sender: "billing@company-portal-secure.net"

Reply-To: "finance.dept@gmail.com"

Email Authentication Results:

- SPF: Softfail
- DKIM: None
- DMARC: None

Identified Red Flags:

- Reply-To address does not match the sender's domain.
- Urgent payment-related language.
- Suspicious ZIP invoice attachment.

Final Classification: 🟠 SUSPICIOUS

Evidence Files:

- "evidence/sample2-suspicious.txt"
- "evidence/screenshots/sample2-header.png"

3. Sample 3 — Safe (Low Risk 🟢)

Sender: "notifications@acmebank.com"

Return-Path: "bounce-12345@acmebank.com"

Email Authentication Results:

- SPF: Pass
- DKIM: Pass
- DMARC: Pass

Positive Indicators:

- Sender and Return-Path domains are aligned.
- Personalized greeting ("Hello Alex").
- No threatening or urgent language.
- Directs users to the official app or website.

Final Classification: 🟢 SAFE

Evidence Files:

- "evidence/sample3-safe.txt"
- "evidence/screenshots/sample3-header.png"

📊 Final Classification Summary

Email Sample| Risk Level| Classification
Sample 1| High 🔴| Phishing
Sample 2| Medium 🟠| Suspicious
Sample 3| Low 🟢| Safe

📂 Repository Structure

cyber-task2/
│
├── README.md
│
├── report/
│   └── Phishing-Detection-Awareness-Report.pdf
│
└── evidence/
    ├── sample1-phishing.txt
    ├── sample2-suspicious.txt
    ├── sample3-safe.txt
    │
    └── screenshots/
        ├── sample1-header.png
        ├── sample2-header.png
        └── sample3-header.png

📚 Employee Awareness & Prevention Guidelines

Do's

- Verify the sender's email address.
- Check email authentication and domain alignment.
- Report suspicious emails to the security team.
- Use multi-factor authentication.
- Visit official websites directly instead of following suspicious links.

Don'ts

- Do not click unknown or suspicious links.
- Do not download unexpected attachments.
- Do not share passwords or OTPs.
- Do not respond to suspicious requests for financial information.
- Do not trust emails only because they appear urgent.

📝 Conclusion

This project demonstrates how phishing emails can be identified through passive header inspection, authentication checks, and email content analysis.

By analysing three different email samples, the project highlights common phishing indicators and provides practical awareness guidelines to help employees recognize and avoid email-based cyber threats.

👩‍💻 Internship Details

- Organization: Future Interns
- Domain: Cyber Security
- Task: Task 02 – Phishing Email Detection & Awareness System
- Year: 2026