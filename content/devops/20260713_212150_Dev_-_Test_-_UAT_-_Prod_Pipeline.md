---
title: "In our development process, we follow a structured pipeline from Dev to Prod to ensure quality and efficiency."
EntryId: "20260713_212150_Dev_-_Test_-_UAT_-_Prod_Pipeline"
BatchId: "26-07_e2e"
Section: "devops"
Topic: "devops_practices"
Tags: ["cloud", "devops", "leadership", "product"]
Headline: "In our development process, we follow a structured pipeline from Dev to Prod to ensure quality and efficiency."
PresenterName: "Sukhen Tiwari"
PresenterKey: "in/sukhen-tiwari-48022916"
PresenterUrl: "https://www.linkedin.com/in/sukhen-tiwari-48022916"
AttributionStatus: "partial"
date: "2026-07-04T22:40:54Z"
DatePublished: "2026-07-04T22:40:54Z"
OriginalPostUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_in-our-development-process-we-follow-a-structured-share-7479303254489726976-76aw/"
articleUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_in-our-development-process-we-follow-a-structured-share-7479303254489726976-76aw/"
CanonicalUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_in-our-development-process-we-follow-a-structured-share-7479303254489726976-76aw/"
LinkedInUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_in-our-development-process-we-follow-a-structured-share-7479303254489726976-76aw/"
Images:
  - "https://media.licdn.com/dms/image/v2/D5622AQGNpklLAF75Bg/feedshare-shrink_800/B56Z8vSriKHYAg-/0/1783204854208?e=2147483647&v=beta&t=eCRU0YziZIz3Q5D3fhtUXUqBqMRJ6rPFALsk6quXWk4"
aliases:
  - "/articles/devops/20260713_212150_dev_-_test_-_uat_-_prod_pipeline/"
---

## Content

In our development process, we follow a structured pipeline from Dev to Prod to ensure quality and efficiency. Here’s a step-by-step breakdown:

1. **DEV – Unmanaged Development**  
   - **Code Commit & PR:** Developers build features in the Dev environment, commit code, and raise Pull Requests.  
   - **Export Unmanaged Solution:** Once changes are approved, the unmanaged solution is exported from Dev (Power Platform/D365).  
   - **Build Managed Solution:** An Azure DevOps pipeline converts the unmanaged solution into a managed solution (build artifact).  
   - **Store in Artifacts:** The managed solution is versioned and stored in Azure DevOps Artifacts (or a similar repository).  

2. **TEST – Automated Testing**  
   - **Import Managed Solution:** The pipeline deploys the managed solution into the Test environment.  
   - **Config: Env Variables & Connections:** Environment variables, connection references, and service principals are applied for Test.  
   - **Automated Tests:** API tests, unit tests, regression tests, and smoke tests run automatically.  
   - **Validation & Quality Checks:** If tests or quality checks fail, the pipeline stops and does not promote further.  

3. **UAT – User Acceptance**  
   - **Approval Gate:** Manual approval (Product Owner/Business) is required before promoting to UAT.  
   - **Change Ticket:** Deployment is linked to a change ticket (e.g., Jira/ServiceNow/CAB record).  
   - **UAT Smoke Tests:** Basic functional checks run in UAT to ensure the solution works in near-prod conditions.  
   - **User Validation:** Business users perform UAT, validate features, and sign off.  

4. **PROD – Secure Release**  
   - **CAB Approval:** Final approval from Change Advisory Board / Release Manager before production deployment.  
   - **Pre-Deployment Backup:** Backup of key components or previous solution version is taken for rollback safety.  
   - **Prod Deployment:** The pipeline imports the managed solution into Prod with correct env variables and connections.  
   - **Rollback if Needed:** If issues occur, the previous managed solution version or backup is restored.  

5. **Cross-Cutting Practices**  
   - **Versioned Builds:** Every solution build is versioned for traceability and rollback.  
   - **Approvals & Gates:** Manual approvals and automated gates control promotion between environments.  
   - **Audit & Traceability:** All deployments are logged, linked to work items/change tickets, and auditable.  
   - **Rollback Strategy:** Clear rollback plan using previous solution versions and backups.

Original post: [View on LinkedIn](https://www.linkedin.com/posts/sukhen-tiwari-48022916_in-our-development-process-we-follow-a-structured-share-7479303254489726976-76aw/)

Presenter: [Sukhen Tiwari](https://www.linkedin.com/in/sukhen-tiwari-48022916)

## Media

![Article image](https://media.licdn.com/dms/image/v2/D5622AQGNpklLAF75Bg/feedshare-shrink_800/B56Z8vSriKHYAg-/0/1783204854208?e=2147483647&v=beta&t=eCRU0YziZIz3Q5D3fhtUXUqBqMRJ6rPFALsk6quXWk4)

