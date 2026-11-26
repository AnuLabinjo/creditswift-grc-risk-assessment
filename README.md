# Creditswift GRC Risk Assessment Case Study
Cybersecurity GRC audit and quantitative risk register for a micro-lending fintech platform, evaluating cloud, database, and access controls against NDPA 2023, CBN guidelines, NIST SP 800-53, and ISO 27001:2022.

# CrediSwift Cybersecurity Risk & Compliance Assessment

**Project Type:** Governance, Risk & Compliance (GRC) Case Study  
**Assessment Domain:** Data Privacy and Cloud Infrastructure  
**Assessment Methodology:** NIST SP 800-30 Rev. 1  
**Organization:** CrediSwift Micro-Lending Platform  
**Location:** Ikeja, Lagos, Nigeria

---

## 1. Project Overview
This project presents a cybersecurity risk and compliance assessment of CrediSwift, a digital micro-lending platform specializing in instant consumer loans and credit scoring for underbanked individuals across West Africa.

The assessment evaluates the organization's information security posture, focusing on customer data protection, access management, cloud infrastructure security, and regulatory compliance.

The objective is to identify security weaknesses, evaluate associated business risks, map identified vulnerabilities to applicable regulatory and security frameworks, and recommend appropriate mitigation controls.

## 2. Project Objectives
- Identify and classify critical information assets.
- Define the scope and boundaries of the security assessment.
- Identify vulnerabilities within the organization's technical environment.
- Evaluate risks based on likelihood and business impact.
- Map security findings to relevant regulatory requirements and security frameworks.
- Recommend appropriate security controls and remediation measures.

## 3. Assessment Scope
The assessment was conducted across selected components of CrediSwift's technical environment.

### 3.1 In-Scope
- Internal loan officer web dashboard and its authentication/session mechanisms.
- GCP MySQL database containing customer BVNs, bank statements, and credit histories.
- GCP Cloud Storage buckets holding historical backup files.
- Mobile application API endpoints used for loan applications and payment processing.

### 3.2 Out-of-Scope
- Physical office infrastructure in Ikeja, Lagos.
- External third-party credit bureau APIs and payment processor internal networks, restricted to CrediSwift's API integration boundaries.

## 4. Information Asset Identification
The assessment identified three (3) core information assets within CrediSwift's technical environment. Each asset was documented and classified based on its function, data sensitivity, hosting environment, and associated security exposure.

### 4.1 AST-01: Primary Core Database
- **Asset Type:** Database/Data Storage
- **Data Classification:** Sensitive
- **Hosting Environment:** Google Cloud Platform (GCP)
- **Description:** MySQL database storing customer bank statements and Bank Verification Number (BVN) records.
- **Associated Security Exposure:** Unrestricted and unlogged access to customer records, creating a risk to data confidentiality.

### 4.2 AST-02: Internal Staff Web Dashboard
- **Asset Type:** Web Application
- **Data Classification:** Critical
- **Hosting Environment:** Internal Web Server
- **Description:** Web-based administrative portal utilized by loan officers to review, approve, and manage customer loan applications.
- **Associated Security Exposure:** Unencrypted HTTP transmission, missing session timeout controls, and lack of Multi-Factor Authentication (MFA).

### 4.3 AST-03: Cloud Storage Backups
- **Asset Type:** Cloud Object Storage
- **Data Classification:** Sensitive
- **Hosting Environment:** Google Cloud Infrastructure
- **Description:** Google Cloud Platform (GCP) storage containing customer financial transaction records and loan application logs.
- **Associated Security Exposure:** Customer financial transaction records and loan application logs are stored indefinitely in unencrypted legacy backup files on GCP Cloud Storage.

## 5. Regulatory and Compliance Baseline
The assessment considers five principal regulatory, industry, and security framework layers governing CrediSwift's operations.

### 5.1 National Data Privacy Legislation
**Framework:** Nigeria Data Protection Act (NDPA) 2023 / NDPR
Governs the processing, handling, and confidentiality of customer data, including bank statements and BVN records. It establishes statutory security obligations and applicable breach-related requirements.

### 5.2 Regional Data Privacy Framework
**Framework:** ECOWAS Supplementary Act on Personal Data Protection
Establishes regional legal principles governing cross-border data flows, confidentiality controls, and data protection across West African jurisdictions.

### 5.3 Financial and Payment Security Standards
**Frameworks:**
- PCI DSS v4.0.1
- Central Bank of Nigeria (CBN) cybersecurity directives and guidelines.
These frameworks address security requirements relating to payment transaction environments, financial data protection, access controls, encryption, and authentication.

### 5.4 Information Security Management Systems
**Framework:** ISO/IEC 27001:2022
Provides an organizational baseline for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS).

Relevant areas include access control, asset management, and operational security.

### 5.5 Risk Assessment Methodology
**Framework:** NIST SP 800-30 Rev. 1
Serves as the primary risk assessment methodology for identifying threat sources, evaluating vulnerabilities, assessing likelihood and impact, and determining appropriate risk responses.

## 6. Key Security Findings
The assessment identified three major security weaknesses across CrediSwift's technical environment.

### 6.1 Finding 1: Unrestricted Database Access
**Affected Asset:** AST-01 – Primary Core Database
**Observation:**
Loan officers have unrestricted and unlogged access to customer bank statements and BVN records stored in the primary MySQL database.
**Identified Vulnerability:** Unrestricted and unlogged access.

**Risk Assessment:**
- Likelihood: 4 – Likely
- Impact: 5 – Catastrophic
- Risk Score: 20/25
- Risk Classification: Critical

**Recommended Controls:**
1. Enforce Role-Based Access Control (RBAC) and the Principle of Least Privilege.
2. Implement data masking and tokenization to protect sensitive information, including BVN and account numbers.
3. Configure database audit logging or dedicated database monitoring tools to capture queries, reads, and exports.

### 6.2 Finding 2: Insecure Internal Web Dashboard
**Affected Asset:** AST-02 – Internal Staff Web Dashboard
**Observation:**
The internal dashboard operates over unencrypted HTTP, lacks session timeout controls, and is accessible from any network without Multi-Factor Authentication (MFA).
**Identified Vulnerabilities:**
- Unencrypted HTTP transmission.
- Lack of Multi-Factor Authentication (MFA).
- Absence of session timeout controls.

**Risk Assessment:**
- Likelihood: 4 – Likely
- Impact: 4 – Major
- Risk Score: 16/25
- Risk Classification: High

**Recommended Controls:**
1. Implement HTTPS/TLS encryption to secure data transmission.
2. Implement session timeout controls and re-authentication mechanisms.
3. Enforce Multi-Factor Authentication (MFA) for all non-console access.

### 6.3 Finding 3: Unencrypted Cloud Storage Backups
**Affected Asset:** AST-03 – Cloud Storage Backups

**Observation:**
Customer financial transaction records and loan application logs are stored indefinitely in unencrypted legacy backup files on GCP Cloud Storage.

**Identified Vulnerabilities:**
- Indefinite retention of customer financial transaction records and loan application data.
- Unencrypted backup files stored in GCP Cloud Storage buckets.

**Risk Assessment:**
- Likelihood: 4 – Likely
- Impact: 5 – Catastrophic
- Risk Score: 20/25
- Risk Classification: Critical

**Recommended Controls:**
1. Implement customer-managed encryption keys through Google Cloud Key Management Service (KMS).
2. Establish cloud storage lifecycle policies to enforce approved retention periods and automatically delete expired backups.
3. Restrict bucket access to authorized users and service accounts, and enable Public Access Prevention.

## 7. Risk Assessment Methodology
The assessment applies a 5 × 5 risk scoring methodology to evaluate identified security risks based on their likelihood of occurrence and potential business impact.

**Risk Score = Likelihood × Impact**

### 7.1 Likelihood Classification

- **1 – Rare:** The event is highly unlikely to occur.
- **2 – Unlikely:** The event is not expected to occur frequently.
- **3 – Possible:** The event could occur under certain circumstances.
- **4 – Likely:** The event has a high probability of occurring.
- **5 – Almost Certain:** The event is expected to occur in most circumstances.

### 7.2 Impact Classification

- **1 – Negligible:** Minimal business impact.
- **2 – Minor:** Limited operational or business impact.
- **3 – Moderate:** Noticeable business or operational disruption.
- **4 – Major:** Significant business impact.
- **5 – Catastrophic:** Severe impact on business operations, financial stability, or organizational reputation.

### 7.3 Risk Classification

The calculated risk scores are grouped into the following categories:
1. **Low Risk (1–4):** Represents a relatively low level of risk.
2. **Medium Risk (5–9):** Indicates a moderate level of risk requiring attention.
3. **High Risk (10–16):** Represents significant exposure requiring mitigation.
4. **Critical Risk (17–25):** Indicates severe exposure requiring urgent attention and remediation.

## 8. Compliance Mapping and Control Recommendations
The identified security weaknesses were mapped against applicable regulatory requirements and security frameworks to establish relevant compliance obligations and recommended controls.

The assessment references:
- Nigeria Data Protection Act (NDPA) 2023.
- ECOWAS Supplementary Act on Personal Data Protection.
- PCI DSS v4.0.1.
- Central Bank of Nigeria (CBN) cybersecurity frameworks and guidelines.
- NIST SP 800-53 Rev. 5.
- ISO/IEC 27001:2022 Annex A controls.

The mapping connects identified vulnerabilities to applicable regulatory provisions and security controls, supporting a structured approach to risk mitigation and compliance improvement.

## 9. Key Deliverables
The project produced the following assessment documentation:

- Pre-Assessment and Scoping Brief.
- Information Asset Inventory and Classification.
- Regulatory and Compliance Baseline.
- Compliance Mapping and Risk Register.
- Risk Ratings and Control Recommendations.
- Proposed Remediation Measures.

## 10. Expected Security Improvements
The recommended controls are intended to strengthen CrediSwift's overall security and compliance posture through:

- Improved customer data confidentiality and protection.
- Stronger identity and access management.
- Secure communication and authentication mechanisms.
- Improved cloud storage security and data retention practices.
- Better regulatory compliance and accountability.
- Improved enterprise risk management.

## 11. Project Documentation
The detailed assessment documents are available in this repository:

- CrediSwift Cybersecurity Risk & Compliance Assessment Case Study.
- CrediSwift Pre-Assessment and Scoping Brief.

## 12. Disclaimer
This project is a case-study assessment developed for educational and professional portfolio purposes. CrediSwift is a fictional organization, and the assessment does not represent an independently conducted audit or a certification of an organization's compliance.


**Author:** Labinjo Anuoluwapo
**Area of Interest:** Governance, Risk & Compliance (GRC)
