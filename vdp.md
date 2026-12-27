# Vulnerability Disclosure Policy

**Last updated:** December 2026  
**Applies to:** JamFinder hardware, firmware, and associated cloud/documentation services (`jamfinder.co.uk`, `devices.jamfinder.co.uk`, `docs.jamfinder.co.uk`)

JamFinder Ltd takes the security of our products and our users seriously. If you are a security researcher, customer, or member of the public who has discovered a potential security vulnerability in a JamFinder product or service, we welcome your report and ask that you notify us privately so we can investigate and remediate the issue promptly.

## 1. How to Report a Vulnerability

Please email your report to: **security@jamfinder.co.uk**

To help us investigate quickly, please include:
* A clear description of the vulnerability and the affected product, firmware version, or URL.
* Steps to reproduce the issue (or a proof-of-concept, if available).
* Any potential impact you have identified.
* Your preferred contact details for follow-up questions (optional if you wish to remain anonymous).

## 2. What You Can Expect From Us

Once we receive your report:
* **Acknowledgement:** We will acknowledge receipt of your report within **5 business days**.
* **Assessment & Status Updates:** We will triage the report, validate the issue, and provide you with a status update at least every **14 calendar days** until the issue is resolved.
* **Resolution:** If a vulnerability is confirmed, we will develop and deploy a fix (such as a signed Over-the-Air firmware update or cloud configuration change) as soon as reasonably practicable and notify you when the fix is released.
* **Coordinated Disclosure:** We ask that you give us a reasonable opportunity to investigate and fix the issue before disclosing it publicly. Once resolved, we are happy to credit you for the discovery if you wish.

## 3. Scope

This policy covers:
* JamFinder hardware devices and embedded firmware.
* Device provisioning and cloud portal services at `devices.jamfinder.co.uk`.
* Official documentation and web pages at `docs.jamfinder.co.uk`.

**Out of scope:**
* Third-party infrastructure not operated by JamFinder Ltd (e.g., Twilio, GitHub Pages, or ThingsBoard Cloud core platform issues—please report those directly to the respective vendor).
* Physical tampering that requires destructive disassembly of hardware you do not own.
* Denial-of-service (DoS/DDoS) attacks, spam, or social engineering.

## 4. Good-Faith Research Guidelines

When conducting security research, we ask that you:
* Only test against devices and accounts you own or have explicit permission to test.
* Avoid accessing, modifying, or deleting other users' data.
* Do not disrupt our services or degrade performance for other customers.

Please note that JamFinder Ltd does not operate a paid bug bounty programme at this time.

## 5. Minimum Security Support Period

JamFinder Ltd commits to providing security updates for the JamFinder device for a minimum of **12 months** from the date of purchase.
