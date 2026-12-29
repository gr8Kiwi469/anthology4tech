---
title: "Application Load Balancer ALB Architecture Diagram"
EntryId: "20260721_132411_Application_Load_Balancer_(ALB)_Architecture_Diagram"
BatchId: "26-07_e2e"
Section: "cloud"
Topic: "serverless"
Tags: ["cloud", "architecture", "security"]
Headline: "ALB architecture diagram"
PresenterName: "Sukhen Tiwari"
PresenterKey: "in/sukhen-tiwari-48022916"
PresenterUrl: "https://www.linkedin.com/in/sukhen-tiwari-48022916"
AttributionStatus: "partial"
date: "2026-07-13T03:42:56Z"
DatePublished: "2026-07-13T03:42:56Z"
OriginalPostUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_alb-architecture-diagram-stepbystep-flow-share-7482278365538963456-o8kl/"
articleUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_alb-architecture-diagram-stepbystep-flow-share-7482278365538963456-o8kl/"
CanonicalUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_alb-architecture-diagram-stepbystep-flow-share-7482278365538963456-o8kl/"
LinkedInUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_alb-architecture-diagram-stepbystep-flow-share-7482278365538963456-o8kl/"
Images:
  - "https://media.licdn.com/dms/image/v2/D5622AQHcfJ7jjOpXYw/feedshare-shrink_800/B56Z9ZkhxaIgAg-/0/1783914175833?e=2147483647&v=beta&t=dU__AfWrOj57xBP3cFT7hIrbyRyW6ITF1eUkv2pnjr4"
aliases:
  - "/articles/cloud/20260721_132411_application_load_balancer__alb__architecture_diagram/"
---

## Content

ALB architecture diagram
Step‑by‑step flow of the ALB architecture
Clients send requests
User (web browser), Mobile App, and IoT Device all send requests over
HTTPS or WebSockets.
These requests are addressed to a domain like example.com.
Traffic reaches the Application Load Balancer (ALB)
The ALB sits at the edge of your AWS environment.
It terminates HTTP/HTTPS at Layer 7, so it can inspect:
Host (domain)
Path (URL)
Headers, cookies, User-Agent, etc.
Host‑based routing
ALB checks the Host header, e.g.:
example.com
Based on the host, it decides which target group should receive the request.
Useful when you host multiple applications or tenants on the same ALB.
Path‑based routing
ALB looks at the URL path, e.g.:
/api/orders
Different paths can go to different backends:
/api/orders → Orders microservice
/api/payments → Payments microservice
This is key for microservices and modular APIs.
Content‑based routing (headers/cookies/User-Agent)
ALB inspects request headers, cookies, or User-Agent.
Example in the diagram:
User-Agent: Mobile
You can route:
Mobile users to a mobile‑optimized backend
Specific clients to dedicated infrastructure
This enables smart, context‑aware routing.
Routing rules map to target groups
All these routing decisions (host, path, content) are defined as rules.
Each rule points to a Target Group:
Target Group 1 – Web Servers
Traditional EC2 web servers (e.g., Nginx/Apache/IIS).
Target Group 2 – Microservices / Containers
ECS, EKS, or other containerized workloads.
Target Group 3 – AWS Lambda Functions
Serverless functions invoked via ALB.
Target groups perform health checks
ALB continuously runs health checks on targets:
Example: HTTP /health every few seconds.
If a target becomes unhealthy, ALB:
Stops sending traffic to it.
Only routes to healthy instances/functions.
This keeps the application resilient and highly available.
Auto Scaling behind the ALB
Target groups (especially EC2 or containers) are usually attached to Auto Scaling.
When load increases:
Auto Scaling adds more instances/containers.
When load decreases:
Auto Scaling removes excess capacity.
ALB automatically starts sending traffic to new healthy targets.
Backend services and databases
Targets in each group talk to:
Application services
Databases (e.g., RDS, DynamoDB)
ALB doesn’t talk to the DB directly—it just routes to the compute layer that does.
TLS offloading
ALB can terminate TLS/SSL:
Clients connect via HTTPS to ALB.
ALB decrypts traffic, then forwards to targets over HTTP or HTTPS.
This offloads certificate management and encryption work from backend servers.
gRPC support
ALB supports gRPC over HTTP/2.
This is useful for modern microservices that use gRPC for efficient communication.
Short recap
Clients → ALB over HTTPS/WebSockets
ALB inspects host, path, and content
Routing rules → Target Groups (Web, Containers, Lambda)
Health checks, Auto Scaling, TLS offloading, and gRPC make the system
scalable, resilient, and modern.

Original post: [View on LinkedIn](https://www.linkedin.com/posts/sukhen-tiwari-48022916_alb-architecture-diagram-stepbystep-flow-share-7482278365538963456-o8kl/)

Presenter: [Sukhen Tiwari](https://www.linkedin.com/in/sukhen-tiwari-48022916)

## Media

![Article image](https://media.licdn.com/dms/image/v2/D5622AQHcfJ7jjOpXYw/feedshare-shrink_800/B56Z9ZkhxaIgAg-/0/1783914175833?e=2147483647&v=beta&t=dU__AfWrOj57xBP3cFT7hIrbyRyW6ITF1eUkv2pnjr4)

