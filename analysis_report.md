Task 2: Phishing Email Analysis

1. Introduction
Phishing is a cyberattack in which attackers use fraudulent emails to trick users into revealing sensitive information such as passwords and banking details. 2. Objective
To analyze a suspicious email and identify phishing characteristics such as sender spoofing indicators, suspicious URLs, urgent language, and spelling mistakes.

3. Sample Email Details

Sender: authenticationmail@trust.ameribank7.com
Receiver: johnsmith@email.com
Subject: A new login to your bank account
Claimed Organization: Bank of America

 4. Sender Analysis

 The sender domain is not verified as an official Bank of America domain.
 The sender's authenticity cannot be confirmed.
 Further investigation of the original email headers is required.

 5. Email Header Analysis

The provided sample contains basic email fields but does not include complete original email headers.

Therefore, SPF, DKIM, and DMARC authentication could not be verified.

 6. Suspicious Link Analysis

URL: https://trust.ameribank7.com/reset-password

Observations:
 The domain is unverified.
 The URL contains a password-reset path.
 The email encourages immediate action.
 The link was not opened for safety.

Attachment Analysis: No attachments were mentioned in the sample.

 7. Email Body Analysis

 Urgent language: "Your account will be suspended today."
 Spelling mistake: "divice" instead of "device".
 Brand inconsistency: "Bank of America" and "Bank America".
 The email uses fear and urgency to influence the recipient.
 It requests password resetting through an unverified link.

 8. Phishing Indicators Identified

1. Unverified sender domain.
2. Urgent and threatening language.
3. Suspicious password-reset URL.
4. Spelling mistakes.
5. Inconsistent organization name.
6. Unverified sender authenticity.

 9. Conclusion

The analyzed email contains multiple phishing indicators. It attempts to create urgency and encourages the recipient to use an unverified password-reset link.

The email should be treated as suspicious. Users should avoid clicking the link and verify account-related alerts through the organization's official website or contact details.

 10. Tools Used

 Kali Linux
 Nano Text Editor
 MXToolbox Email Header Analyser
