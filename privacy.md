# Privacy Notice — JamFinder Ltd

**Last Updated:** 26 December 2026

## 1. Who We Are (Data Controller)
JamFinder Ltd ("we", "us", "our") is a company registered in England and Wales (Company No. `17512445`), with a registered office at `Unit 2 Villiers Court 40 Upper Mulgrave Road, Cheam, Sutton, England, SM2 7AJ`.

For the purposes of the UK General Data Protection Regulation (UK GDPR) and the Data Protection Act 2018, JamFinder Ltd is the **Data Controller** responsible for your personal data. We are registered with the UK Information Commissioner's Office (ICO) under registration number `ZC335213`.

If you have any questions about this privacy notice or how we handle your data, please contact us at [privacy@jamfinder.co.uk](mailto:privacy@jamfinder.co.uk) (or [support@jamfinder.co.uk](mailto:support@jamfinder.co.uk)).

---

## 2. What Data We Collect and How
When you register an account on our ThingsBoard Cloud portal (`devices.jamfinder.co.uk`) and connect a JamFinder USB security device, we collect and process the following categories of data:

* **Account & Identity Data:** Your full name, email address, phone number, and encrypted account credentials provided during self-registration.
* **Device & Hardware Telemetry:** Unique device identifiers (e.g., serial/hardware IDs), firmware version, connection status, diagnostic health metrics, and configuration attributes.
* **RF Environment & Alarm Logs:** Output from the device’s onboard processing algorithms, specifically events indicating anomalous 125 kHz low-frequency (LF) near-field passive keyless entry (PKE) activity or 433.92 MHz ISM-band radio frequency jamming/interference, along with timestamps and resulting alarm states. *(Note: The JamFinder device analyses local RF signal characteristics and does not record audio, video, or GPS location data unless explicitly entered by you in device naming/labels).*
* **Technical & Usage Data:** IP addresses, browser metadata, and security logs generated when you authenticate with or interact with the ThingsBoard portal (including Google reCAPTCHA verification tokens used to prevent automated abuse during sign-up).

---

## 3. Why We Use Your Data & Our Lawful Bases
Under UK GDPR, we must have a valid lawful basis for processing your personal data:

| Purpose of Processing | Data Used | Lawful Basis |
| :--- | :--- | :--- |
| **Provisioning & Service Delivery:** Creating your portal account, linking your JamFinder device, displaying algorithm outputs, and triggering alarm notifications. | Account Data, Device Telemetry, Alarm Logs | **Performance of a Contract** (Article 6(1)(b)) — necessary to provide the monitoring service you signed up for. |
| **Account Security & Fraud Prevention:** Authenticating logins, preventing bot registrations via reCAPTCHA, and securing device-to-cloud MQTT/TLS communications. | Account Data, Technical & Usage Data | **Legitimate Interests** (Article 6(1)(f)) — protecting our platform, devices, and users from unauthorised access. |
| **Customer Support & Diagnostics:** Investigating hardware faults, delivering over-the-air (OTA) firmware updates, and responding to your inquiries. | Account Data, Device Telemetry, Alarm Logs | **Performance of a Contract** / **Legitimate Interests** (Article 6(1)(b) & (f)). |
| **Legal & Regulatory Compliance:** Maintaining statutory business records and complying with UK product/cybersecurity laws. | Account Data, System Logs | **Legal Obligation** (Article 6(1)(c)). |

---

## 4. Who We Share Your Data With (Data Processors & International Transfers)
We do not sell, rent, or trade your personal data. We share data only with trusted third-party service providers (**Data Processors**) who host and operate our infrastructure under strict Data Processing Agreements:

* **ThingsBoard, Inc. (Cloud IoT Platform):** Hosts our user portal, device management, telemetry database, and dashboard infrastructure. Data is stored in ThingsBoard’s EU cloud region (`eu.thingsboard.cloud` on AWS infrastructure), which is covered by UK adequacy regulations.
* **Google LLC (reCAPTCHA):** Used on the sign-up page to protect against spam and automated abuse. Where data is processed in the United States, transfers are safeguarded under the UK-US Data Bridge (EU-US Data Privacy Framework UK Extension) or Standard Contractual Clauses.
* **Email / SMS Notification Providers:** `[Insert Provider, e.g., Zoho Mail / Twilio]` solely to deliver account verification, renewal notices, and alarm notifications to you.

---

## 5. Data Security and Retention
* **Security:** All communications between your JamFinder device, your web browser, and ThingsBoard Cloud are encrypted in transit using TLS/MQTTS. Passwords are stored using industry-standard cryptographic hashing (BCrypt), and access to tenant administrative views is strictly restricted to authorised JamFinder Ltd personnel.
* **Retention:**
  * **Account Data** is retained for as long as your account remains active. If you close your account, we will delete your personal profile within 30 days, except where retention is required for tax or legal compliance.
  * **Telemetry & Alarm History** is retained on a rolling basis for `[Insert Retention Period, e.g., 90 days / 12 months]` to allow you to review historical security events, after which it is automatically purged.

---

## 6. Your Rights Under UK GDPR
You have the following legal rights regarding your personal data:

* **Right of Access:** Request a copy of the personal data and telemetry logs we hold about you.
* **Right to Rectification:** Ask us to correct inaccurate or incomplete contact details.
* **Right to Erasure ("Right to be Forgotten"):** Request deletion of your account and associated personal data.
* **Right to Restriction & Objection:** Object to processing based on legitimate interests or request temporary suspension of processing.
* **Right to Data Portability:** Export your telemetry and alarm history in a structured, machine-readable format (available via the ThingsBoard dashboard or upon request).

To exercise any of these rights, email [privacy@jamfinder.co.uk](mailto:privacy@jamfinder.co.uk). We will respond within one calendar month.

If you are dissatisfied with how we handle your data, you have the right to lodge a complaint with the **Information Commissioner's Office (ICO)** at [ico.org.uk](https://ico.org.uk) or by calling **0303 123 1113**.
