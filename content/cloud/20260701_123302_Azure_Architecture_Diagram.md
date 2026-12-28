---
title: "Azure architecture diagram"
EntryId: "20260701_123302_Azure_Architecture_Diagram"
BatchId: "26-07_e2e"
Section: "cloud"
Topic: "cloud_architecture"
Tags: ["cloud", "aiops", "architecture", "data", "devops", "security"]
Headline: "Azure architecture diagram"
PresenterName: "Sukhen Tiwari"
PresenterKey: "in/sukhen-tiwari-48022916"
PresenterUrl: "https://www.linkedin.com/in/sukhen-tiwari-48022916"
AttributionStatus: "partial"
date: "2026-06-24T15:09:18Z"
DatePublished: "2026-06-24T15:09:18Z"
OriginalPostUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_azure-architecture-diagram-share-7475565726691688450-GCvV/"
articleUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_azure-architecture-diagram-share-7475565726691688450-GCvV/"
CanonicalUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_azure-architecture-diagram-share-7475565726691688450-GCvV/"
LinkedInUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_azure-architecture-diagram-share-7475565726691688450-GCvV/"
Images:
  - "https://media.licdn.com/dms/image/v2/D5622AQF-o3QxkwGBRQ/feedshare-shrink_800/B56Z76LaoJKcAg-/0/1782313757863?e=2147483647&v=beta&t=ZZdjRNMmZM9OJi4fb5tsDoJ9GxSHJu0-i7kwaeOnQag"
aliases:
  - "/articles/cloud/20260701_123302_azure_architecture_diagram/"
---

## Content

Azure architecture diagram
=================
1. Entry from internet
User request from Internet
What happens: A user hits your app using a public URL (HTTPS).
Azure Load Balancer (optional for multi‑VM / multi‑gateway setups)
Role: Distributes incoming traffic across multiple frontends (e.g., multiple Application Gateways or VM scale sets).
Application Gateway (WAF)
Role:
Terminates SSL (HTTPS).
Applies Web Application Firewall (WAF) rules.
Routes traffic to the correct backend (App Service, API, etc.) based on URL/path/host rules.
2. Network and security layer
Virtual Network (VNET)
Role:
Provides an isolated, private network for your application.
Contains subnets for App Service integration, databases, and other services.
Network Security Group (NSG)
Role:
Acts like a firewall at subnet/NIC level.
Controls inbound/outbound traffic (e.g., only allow App Gateway subnet to talk to App Service subnet, SQL, etc.).
3. Application layer
App Service (Web Apps & APIs)
Role:
Hosts your web application / APIs.
Integrated with VNET (VNet Integration / Private Endpoint) so it can securely talk to SQL, Storage, Key Vault.
Flow:
Receives HTTP(S) traffic from Application Gateway.
Processes business logic and calls backend services (SQL, Storage, etc.).
4. Data and secrets
Azure SQL Database
Role:
Stores relational data (transactions, users, configs, etc.).
Security:
Access restricted via VNET / Private Endpoint / firewall rules.
Only App Service (and allowed services) can connect.
Azure Storage (Blobs & Files)
Role:
Stores files, documents, images, logs, backups, etc.
Access:
Accessed from App Service using managed identity + Key Vault‑stored connection strings/keys or SAS tokens.
Azure Key Vault
Role:
Stores secrets, keys, certificates (DB connection strings, API keys, etc.).
Flow:
App Service uses Managed Identity to authenticate to Key Vault.
Retrieves secrets at runtime without hard‑coding anything.
5. Observability and monitoring
Azure Monitor (Logs, Metrics & Alerts)
Role:
Collects metrics (CPU, memory, requests), logs (App Service logs, SQL logs, diagnostics), and traces.
Drives alerts (e.g., high error rate, high latency, CPU spikes).
Flow:
App Service, SQL, Storage, Gateway, etc. send telemetry to Azure Monitor / Log Analytics.
Dashboards and alerts are configured for SRE/DevOps teams.
6. High‑level request journey (summary)
User → Internet → Load Balancer → Application Gateway (WAF)
Application Gateway → App Service (inside / integrated with VNET, protected by NSG)
App Service → Azure SQL / Azure Storage (via VNET + NSG + private endpoints)
App Service → Azure Key Vault (via Managed Identity) to fetch secrets
All components → Azure Monitor for logs, metrics, and alerts

Original post: [View on LinkedIn](https://www.linkedin.com/posts/sukhen-tiwari-48022916_azure-architecture-diagram-share-7475565726691688450-GCvV/)

Presenter: [Sukhen Tiwari](https://www.linkedin.com/in/sukhen-tiwari-48022916)

## Media

![Article image](https://media.licdn.com/dms/image/v2/D5622AQF-o3QxkwGBRQ/feedshare-shrink_800/B56Z76LaoJKcAg-/0/1782313757863?e=2147483647&v=beta&t=ZZdjRNMmZM9OJi4fb5tsDoJ9GxSHJu0-i7kwaeOnQag)

