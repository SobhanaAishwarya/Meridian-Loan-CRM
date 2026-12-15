# Problem Statement: Meridian Loan CRM

## 1. Project Title

**Meridian Loan CRM: Personal Loan Origination on Salesforce**

## 2. Project Overview

Meridian National Bank (a fictional retail bank) sells unsecured personal loans through its branches. Today a loan moves from enquiry to disbursement through email, Excel sheets and paper files. Meridian Loan CRM replaces that with one Salesforce application covering the whole loan life cycle:

**Enquiry → Draft → Documents Pending → Under Review → Approved / Rejected → Disbursed**

The application captures the applicant and the loan request once. It then checks eligibility against the bank's credit policy, builds the document checklist, sends the file to the right approver, and chases or escalates files that stall. Managers get live pipeline and turnaround reports.

The solution is built on the Salesforce platform with custom objects, validation rules, Flows, Apex (triggers, batch and scheduled jobs), a Lightning Web Component, an approval process, the role hierarchy with sharing rules, and reports and dashboards.

## 3. Problem Statement

The bank's personal loan process is manual and spread across several tools, which causes four business problems:

| # | Problem | Business impact |
|---|---|---|
| 1 | Approval takes 7 to 15 days and nobody can see where an application is | Customers move to fintech apps that approve in hours; branch staff spend time answering status calls |
| 2 | Credit policy (credit score, income, age, EMI-to-income ratio) is checked by hand, and officers sometimes approve loans above their authority | Bad loans, policy breaches and audit findings |
| 3 | Missing KYC and income documents are chased by phone, with no reminders or escalation | Applications stall without anyone noticing, and customers drop out |
| 4 | There is no central data on pipeline, turnaround time or rejection reasons | Management cannot see where business is lost or which branches are slow |

The bank needs a single system that records every application, applies credit policy the same way every time, routes approvals to the right authority, follows up on documents automatically, and reports on the whole pipeline.

## 4. Objectives

1. **One record per loan:** keep the applicant, loan request, documents, co-applicants and approval history in one place, with a clear stage at every step.
2. **Automatic, consistent eligibility:** calculate EMI and the EMI-to-income ratio, and score each application against configurable policy rules for salaried and self-employed customers.
3. **Configuration over code:** keep credit thresholds in Custom Metadata so the risk team can change policy without a deployment.
4. **Correct approval authority:** a Credit Officer approves every loan, and loans above ₹10 lakh also need Branch Manager approval.
5. **Document control:** create the right document checklist per customer segment, record verification dates, and send reminders on day 3 and day 5.
6. **SLA enforcement:** flag and escalate applications that stay in one stage for 7 days or more, using a nightly batch job.
7. **Data quality:** validate PAN, mobile number, age, credit score range and product limits, and prevent duplicate applicants.
8. **Secure, need-to-know access:** private sharing, role hierarchy, permission sets and sharing rules so each role sees only what it should.
9. **Management visibility:** reports and a dashboard for pipeline by stage and branch, disbursements, turnaround time and rejection reasons.
10. **Quality:** Apex test coverage above 90%, with positive, negative, bulk and security tests.

## 5. Users (Personas)

| Role | Responsibility |
|---|---|
| Loan Sales Agent | Captures enquiries, creates applicants and applications, collects documents |
| Credit Officer | Verifies documents, reviews eligibility, approves or rejects loans |
| Branch Manager | Second-level approval for high-value loans, monitors branch pipeline and SLAs |
| Risk Analyst | Reviews high-value and borderline loans, maintains credit policy |
| Loan Product Manager | Maintains loan products, interest rates, limits and fees |
| Head of Retail Lending | Views performance across all branches |
| CRM Administrator | Manages users, security and automation settings |

## 6. Epics and User Stories

### Epic 1: Loan Product Management

| ID | User story | Acceptance criteria |
|---|---|---|
| US-1.1 | As a **Loan Product Manager**, I want to set up loan products with interest rate, minimum and maximum amount, maximum tenure and processing fee, so that every branch sells the same approved products. | A product has a unique Product Code; only active products can be selected on new applications. |
| US-1.2 | As a **Loan Product Manager**, I want to revise interest rates in bulk from a file, so that rate changes go live on the same day across all products. | Rates can be updated with Data Import Wizard / Data Loader using the product code as the key. |
| US-1.3 | As a **Customer**, I want my interest rate fixed on the day I apply, so that a later rate change does not change my EMI. | The product rate is copied onto the application when it is created and does not change afterwards. |

### Epic 2: Applicant Onboarding and Enquiry

| ID | User story | Acceptance criteria |
|---|---|---|
| US-2.1 | As a **Loan Sales Agent**, I want to capture a walk-in enquiry in a short guided screen, so that I can register a customer in under two minutes. | A two-screen flow creates the applicant and a draft application together. |
| US-2.2 | As a **Loan Sales Agent**, I want to be warned when an applicant with the same mobile number or email already exists, so that we do not create duplicate customers. | A duplicate rule shows a warning and links to the existing applicant. |
| US-2.3 | As a **Credit Officer**, I want applicant data to be checked on entry, so that the loan file is valid from the start. | PAN must match ABCDE1234F; mobile must be 10 digits starting with 6-9; applicant must be 18 or older; credit score must be between 300 and 900. |
| US-2.4 | As a **Loan Sales Agent**, I want separate forms for salaried and self-employed customers, so that I only fill in the fields that apply. | Record types with different layouts; Business Name and Years in Business are mandatory for self-employed applicants. |
| US-2.5 | As a **Loan Sales Agent**, I want to add co-applicants and guarantors to a loan, so that joint income and guarantees are recorded. | A Loan Party junction object links applicants to applications with a role. |

### Epic 3: Loan Application and Eligibility

| ID | User story | Acceptance criteria |
|---|---|---|
| US-3.1 | As a **Loan Sales Agent**, I want to show the customer their EMI for different amounts and tenures, so that they choose a loan they can afford. | A Lightning Web Component on the application page calculates EMI, total repayment and total interest. |
| US-3.2 | As a **Credit Officer**, I want each application to be scored against credit policy automatically, so that every loan is judged by the same rules. | On save, the system calculates EMI and EMI-to-income ratio and sets Eligibility Status to Eligible, Review or Not Eligible with notes. |
| US-3.3 | As a **Risk Analyst**, I want salaried and self-employed customers to follow different rules, so that policy reflects the risk of each segment. | Salaried: score 750 (review from 650), EMI ratio up to 50%, age 21-60, income from ₹25,000. Self-employed: score 750 (review from 680), EMI ratio up to 40%, age 25-65, income from ₹40,000, 3+ years in business. |
| US-3.4 | As a **Risk Analyst**, I want to change these thresholds without asking a developer, so that policy changes take effect immediately. | Thresholds are stored in Custom Metadata (Loan Eligibility Rule) and read at run time. |
| US-3.5 | As a **Credit Officer**, I want the loan amount and tenure to be checked against the product, so that no one books a loan outside product limits. | Validation rules block amounts outside min/max and tenure outside 6 months to the product maximum. |

### Epic 4: Document Collection and Verification

| ID | User story | Acceptance criteria |
|---|---|---|
| US-4.1 | As a **Loan Sales Agent**, I want the required document checklist created automatically, so that I know exactly what to collect. | A record-triggered flow creates PAN, Aadhaar and a 6-month bank statement for everyone, plus 3 months' salary slips for salaried customers, or 2 years' ITR and GST registration for self-employed customers. |
| US-4.2 | As a **Credit Officer**, I want the verification date stamped when I mark a document Verified, so that there is an audit trail. | A before-save flow fills Verified On. |
| US-4.3 | As a **Credit Officer**, I want to give a reason when I reject a document, so that the customer knows what to resubmit. | Remarks are mandatory when a document is rejected. |
| US-4.4 | As a **Loan Sales Agent**, I want reminders when documents are still pending on day 3 and day 5, so that files do not stall. | A scheduled flow creates a follow-up task for the application owner showing how many documents are verified. |
| US-4.5 | As a **Credit Officer**, I want to see how many documents are verified out of the total, so that I know when the file is complete. | Roll-up summary fields show Total and Verified documents and a Documents Complete flag. |

### Epic 5: Approval and Disbursement

| ID | User story | Acceptance criteria |
|---|---|---|
| US-5.1 | As a **Credit Officer**, I want applications submitted to me for approval, so that every loan is reviewed before money is released. | An approval process routes the application to the Credit Officers queue. |
| US-5.2 | As a **Branch Manager**, I want to approve every loan above ₹10 lakh as a second step, so that large exposures get senior review. | A second approval step applies when the loan amount is over ₹10,00,000. |
| US-5.3 | As a **Head of Retail Lending**, I want a reason captured on every rejection, so that we can analyse why business is lost. | A rejection cannot be saved without a Rejection Reason. |
| US-5.4 | As a **Branch Manager**, I want loans to be disbursed only after approval and with a disbursement date, so that no money goes out early. | Validation rules block Disbursed unless the previous stage was Approved and a Disbursement Date is entered. |
| US-5.5 | As a **Loan Sales Agent**, I want a path with guidance on the application, so that I know what to do at each stage. | Lightning Path on Stage with guidance text for each stage. |

### Epic 6: SLA Monitoring and Escalation

| ID | User story | Acceptance criteria |
|---|---|---|
| US-6.1 | As a **Branch Manager**, I want applications stuck in Documents Pending or Under Review for 7 days or more to be flagged and escalated, so that customers are not kept waiting. | A nightly scheduled Batch Apex job sets Is Stale and creates a high-priority escalation task for the application owner; the Escalated list view shows them to managers. |
| US-6.2 | As a **Branch Manager**, I want to see who an application is pending with and for how many days, so that I can follow up with the right person. | Pending With and Days In Stage fields, and an Escalated list view. |
| US-6.3 | As a **CRM Administrator**, I want to switch off triggers, flows and validation rules during data migration, so that bulk loads do not fail or send emails. | A hierarchy custom setting (Automation Settings) controls bypass flags. |

### Epic 7: Security and Access

| ID | User story | Acceptance criteria |
|---|---|---|
| US-7.1 | As a **CRM Administrator**, I want each role to see only the applications it needs, so that customer financial data stays confidential. | Private OWD on Applicant and Loan Application, with a role hierarchy from Sales Agent up to Head of Retail Lending. |
| US-7.2 | As a **Risk Analyst**, I want access to all high-value loans in every branch, so that I can review large exposures. | A criteria-based sharing rule on the High Value Loan flag shares these records with Risk Analysts. |
| US-7.3 | As a **CRM Administrator**, I want to grant access through permission sets and a permission set group, so that access is easy to manage as people change roles. | Permission sets for each persona and a Branch Manager permission set group. |

### Epic 8: Reporting and Analytics

| ID | User story | Acceptance criteria |
|---|---|---|
| US-8.1 | As a **Branch Manager**, I want a dashboard of my branch's pipeline by stage, so that I can see where applications are waiting. | Dashboard with pipeline by branch and stage, high-value open loans and awaiting-documents charts. |
| US-8.2 | As a **Head of Retail Lending**, I want monthly disbursement and loans-by-product reports, so that I can track business growth. | Reports for monthly disbursements, loans by product and loans by purpose. |
| US-8.3 | As a **Head of Retail Lending**, I want decision turnaround time and rejection analysis, so that I can find and fix bottlenecks. | Reports on days to decision and rejections grouped by reason. |
| US-8.4 | As a **Risk Analyst**, I want to see the mix of Eligible, Review and Not Eligible applications, so that I can judge whether policy is too strict or too loose. | Eligibility mix report. |

## 7. Scope

**In scope:** personal loan origination from enquiry to disbursement, for salaried and self-employed customers, across branches.

**Out of scope:** loan repayment and collections, integration with a real credit bureau or core banking system, and a customer self-service portal.
