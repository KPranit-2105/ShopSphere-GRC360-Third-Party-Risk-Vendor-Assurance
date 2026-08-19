# Company Profile — ShopSphere India Pvt. Ltd.

> **Portfolio Case Study Notice:** *This project represents a simulated portfolio case study for ShopSphere India Pvt. Ltd., designed to demonstrate practical expertise in Third-Party Risk Management (TPRM), Information Security GRC, Audit Management, and ServiceNow GRC implementation.*

---

## 1. Executive Summary

**ShopSphere India Pvt. Ltd.** is one of India's leading hyper-growth e-commerce marketplace platforms, serving over **15 million active customers** and processing over **500,000 orders daily**. Headquartered in Bengaluru, Karnataka, ShopSphere operates a nationwide logistics, warehousing, and digital retail network supported by **4,500 employees** and an extensive ecosystem of **2,000+ third-party technology and business vendors**.

As an IT GRC Analyst specializing in Third-Party Risk Management (TPRM), the objective of this project is to build an enterprise-grade, risk-driven, audit-ready TPRM operating model that centralizes vendor inventory, standardizes risk scoring, automates evidence validation, enforces contractual controls, and aligns with **ISO/IEC 27001:2022, NIST CSF 2.0, SOC 2, PCI DSS v4.0, and India's Digital Personal Data Protection (DPDP) Act 2023**.

---

## 2. Company Environment & Metrics

| Attribute | Company Benchmark |
| :--- | :--- |
| **Legal Entity Name** | ShopSphere India Pvt. Ltd. |
| **Industry Sector** | E-commerce / Digital Retail / Fintech Infrastructure |
| **Headquarters** | Bengaluru, Karnataka, India |
| **Workforce Size** | 4,500 Full-Time Employees & Contractors |
| **Active Customer Base** | 15,000,000+ Registered Consumers |
| **Daily Transaction Volume** | ₹30 Crore+ Daily Gross Merchandise Value (GMV) |
| **Total Vendor Ecosystem** | 2,000+ External Suppliers, Partners & SaaS Vendors |
| **Portfolio Sample Scope** | 100 Representative Vendors (Fully Populated Dataset) |
| **Primary Regulatory Scope** | DPDP Act 2023, RBI Payment Aggregator Guidelines, PCI DSS v4.0, CERT-In Directions 2022, ISO 27001:2022 |

---

## 3. Technology & Business Architecture

ShopSphere operates a hybrid cloud architecture primarily hosted on **Amazon Web Services (AWS)** with secondary disaster recovery services on **Microsoft Azure** and ML analytics on **Google Cloud Platform (GCP)**. 

### Core Platform Architecture
```text
ShopSphere Platform Ecosystem
│
├── Frontend Interfaces: React Web Portal, iOS App, Android Mobile App
├── Perimeter Security: Cloudflare CDN, WAF, DDoS Protection, Rate Limiting
├── API Gateway & Microservices: AWS EKS (Kubernetes), Docker Containers
├── Primary Data Layer: AWS RDS PostgreSQL, MongoDB Atlas Cloud
├── Enterprise Analytics: Snowflake Data Warehouse, GCP BigQuery
└── Identity & Access: Okta Workforce IAM, Auth0 Customer Single Sign-On
```

---

## 4. Third-Party Vendor Ecosystem Breakdown

ShopSphere depends heavily on external vendors to deliver core platform services. The ecosystem is categorized into eight critical operational domains:

```text
ShopSphere Vendor Ecosystem
│
├── 1. Payment Services (PayGateway, Razorpay, Cashfree, PhonePe, Paytm, Stripe)
├── 2. Logistics & Delivery (Delhivery, BlueDart, Shadowfax, Ecom Express, Shiprocket)
├── 3. Cloud Infrastructure (AWS India, Azure India, GCP, MongoDB Atlas, Snowflake)
├── 4. Communication & Messaging (Twilio, Gupshup, SendGrid, CleverTap)
├── 5. Customer Operations (Freshworks, Salesforce India, Zendesk, Exotel)
├── 6. Identity & KYC (Auth0, Signzy, Digio e-Sign, Okta)
├── 7. Data & Analytics (Segment CDP, Mixpanel, Google Analytics 360, Datadog)
└── 8. Marketing & Attribution (MoEngage, AppsFlyer, Meta Ads, Google Marketing)
```

---

## 5. Current GRC Problem Statement

Management initiated this TPRM overhaul following an internal GRC audit observation:

> *"ShopSphere manages over 2,000 vendors across technology, payments, logistics, and customer support. However, third-party security assessments are inconsistent. Vendor onboarding lacks centralized risk tiering; expired SOC reports and ISO certificates remain unmonitored; high-risk vendors operate without formal risk acceptance; and vendor security incidents are managed informally over email without executive visibility."*

### Key Identified Operational Gaps:
1. **No Centralized Inventory:** Vendor records scattered across Procurement, IT, and Finance spreadsheets.
2. **Inconsistent Risk Tiering:** Tier 1 payment vendors evaluated with the same questionnaire as Tier 4 SaaS tools.
3. **Evidence Expiry Gaps:** 25%+ of active vendor SOC 2 reports and ISO 27001 certificates were expired or unverified.
4. **Untracked Remediation:** Security findings raised during due diligence were rarely tracked to retest or closure.
5. **Lack of ServiceNow Alignment:** Manual processes prevented seamless migration to ServiceNow GRC / TPRM modules.

This project delivers a complete, executable TPRM solution addressing every gap identified above.
