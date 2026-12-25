<div align="center">

# Botium Toys: IT Audit

**Checking user access, devices and data handling at a small retail business against PCI DSS, GDPR and SOC 1/2, completed as part of the Google Cybersecurity Professional Certificate**

![Audit](https://img.shields.io/badge/Audit-Internal_IT-1F3A5F?style=for-the-badge&logo=checkmarx&logoColor=white)
![PCI DSS](https://img.shields.io/badge/PCI_DSS-Payments-E34F26?style=for-the-badge&logo=visa&logoColor=white)
![GDPR](https://img.shields.io/badge/GDPR-EU_data-4285F4?style=for-the-badge&logo=gdpr&logoColor=white)
![SOC](https://img.shields.io/badge/SOC-1_%2F_2-6A5ACD?style=for-the-badge)
![Google](https://img.shields.io/badge/Google-Cybersecurity_Certificate-34A853?style=for-the-badge&logo=google&logoColor=white)

---

</div>

## The Scenario

Botium Toys is a small fictional U.S. toy business with a single physical site that acts as office, storefront and warehouse. Its online presence has grown internationally, so the IT manager commissioned an internal audit to secure the infrastructure, identify risks to critical assets and check compliance obligations around online payments and doing business in the E.U.

**Scope:** the entire security programme, covering company equipment and devices, the internal network and systems.

**Goals:** review current controls against expectations, carry out a risk assessment, complete control and compliance assessments, and communicate the results.

---

## Key Findings

| | Finding | Why it matters |
|---|---|---|
| ❌ | **No separation of duties or least privilege.** Every employee could access cardholder data and PII/SPII | Raises the likelihood and impact of an internal threat |
| ❌ | **Card data stored unencrypted** in plain text | A direct PCI DSS violation with financial and reputational consequences |
| ✅ | **Firewall** with appropriately defined rules, **antivirus** and active **IT monitoring** | Controls already in place to build on |

---

## Compliance Checklist Highlights

| Framework | Control | Status |
|---|---|---|
| PCI DSS | Authorised access control | ❌ Not satisfactory |
| PCI DSS | Data encryption procedures | ❌ Absent |
| GDPR | Breach notification within 72 hours | ✅ Adequate |
| GDPR | Data classification and inventory | ⚠️ Incomplete |
| SOC 1/2 | User access policies | ❌ Absent |
| SOC 1/2 | Data integrity | ✅ Adequate |

---

## Recommendations

| Priority | Type | Recommendation |
|---|---|---|
| **HIGH** | Technical | Deploy an IDS and encrypt sensitive data |
| **HIGH** | Administrative | Implement least privilege and a robust password policy |
| **MEDIUM** | Administrative | Establish an incident response plan |

---

## How This Relates to IT Support

Support teams look after the basics this audit checks: who can access what, password rules, antivirus, equipment lists and how customer data is stored. It also shows I can put fixes in priority order and explain them plainly.

---

## Skills Demonstrated

![Skill](https://img.shields.io/badge/Control_Assessment-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Compliance_Checklists-informational?style=flat-square)
![Skill](https://img.shields.io/badge/PCI_DSS-informational?style=flat-square)
![Skill](https://img.shields.io/badge/GDPR-informational?style=flat-square)
![Skill](https://img.shields.io/badge/SOC_1_%26_2-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Risk_Assessment-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Audit_Reporting-informational?style=flat-square)

---

## Full Report

The full audit report will be added to this repository.

---

<div align="center">

Part of my portfolio: **[ugartificalg8djpg.github.io](https://ugartificalg8djpg.github.io/)**

</div>
