# 🛡️ Software Supply Chain Audit (SCA)

This repository contains the results of a dependency audit for the OWASP Juice Shop application. The assessment focused on identifying outdated third-party libraries and Supply Chain risks (A03:2025).

## 🎯 Target Information

*   **Application:** OWASP Juice Shop (Backend & Frontend)
*   **Manifests Tested:** `package.json`
*   **Tools Used:** `npm audit` (CLI) & Manual Dependency Analysis

## 🛠 The Test

The objective was to perform a Software Composition Analysis (SCA) to identify known vulnerabilities (CVEs) in third-party dependencies and assess the risks associated with the software supply chain.

## 🚨 Key Findings

*   **Backend:** 42 vulnerabilities found (7 Critical, 14 High).
*   **Frontend:** 19 vulnerabilities found (1 Critical, 3 High).
*   **Critical Outdated Components:** `jsonwebtoken` (Auth Bypass), `crypto-js` (Weak Cryptography), `marsdb` (Command Injection).
*   **Supply Chain Risks (Transitive):** `ws` (DoS via `ethers`) and `cross-spawn` (CI/CD Injection).

## 📂 Documentation & Raw Data

To view the full details of the assessment, please refer to the following files:

*   📄 **[Full Audit Report (PDF)](./Audit_report.pdf)** — Read this for detailed analysis, screenshots, comprehensive CVE descriptions, and remediation steps.
*   📊 **[Raw Audit Logs (JSON)](./logs)** — Browse this folder to view the raw `npm audit` JSON data for both the Backend and Frontend environments.
