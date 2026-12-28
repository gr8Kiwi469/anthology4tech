---
title: "Understanding Zero Trust architecture is crucial for modern security strategies."
EntryId: "20260702_154459_Zero_Trust_Security"
BatchId: "26-07_e2e"
Section: "security"
Topic: "zero_trust"
Tags: ["security", "architecture"]
Headline: "Understanding Zero Trust architecture is crucial for modern security strategies."
PresenterName: "Sukhen Tiwari"
PresenterKey: "in/sukhen-tiwari-48022916"
PresenterUrl: "https://www.linkedin.com/in/sukhen-tiwari-48022916"
AttributionStatus: "partial"
date: "2026-06-30T23:27:35Z"
DatePublished: "2026-06-30T23:27:35Z"
OriginalPostUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_understanding-zero-trust-architecture-is-share-7477865445807509504-RQD8/"
articleUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_understanding-zero-trust-architecture-is-share-7477865445807509504-RQD8/"
CanonicalUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_understanding-zero-trust-architecture-is-share-7477865445807509504-RQD8/"
LinkedInUrl: "https://www.linkedin.com/posts/sukhen-tiwari-48022916_understanding-zero-trust-architecture-is-share-7477865445807509504-RQD8/"
Images:
  - "https://media.licdn.com/dms/image/v2/D5622AQH8iXuSxL_mLw/feedshare-shrink_800/B56Z8a2_1rHYAc-/0/1782862052998?e=2147483647&v=beta&t=rZyHPxLHa6WI2w5bZ3A4Xv29UTkczmb9oC1qpvMH9vI"
aliases:
  - "/articles/security/20260702_154459_zero_trust_security/"
---

## Content

Understanding Zero Trust architecture is crucial for modern security strategies. Here’s a step-by-step walkthrough of the Zero Trust diagram, following the layers exactly as shown:

1. **Identity layer – verify who is accessing**  
   - Enforce Multi-Factor Authentication (MFA) for all users. Every sign-in requires at least two factors (password + app, FIDO2 key, etc.).  
   - Use Privileged Identity Management (PIM) for admin roles. Admins are not permanently privileged; they must request just-in-time access with approval + MFA + time-bound elevation.  
   - Apply risk-based policies using sign-in risk and user risk signals (e.g., unfamiliar location, impossible travel). High-risk sign-ins require extra verification or are blocked.  
   - Admins must use: Compliant device + MFA + PIM + phishing-resistant authentication (e.g., FIDO2, WHfB).

2. **Device layer – verify what is accessing**  
   - Require compliant or hybrid-joined devices. Devices must be Intune-compliant or hybrid-joined to the directory. Non-compliant or unmanaged devices get blocked or restricted.

3. **Access layer – control how access is granted**  
   - Block legacy authentication by disabling protocols like POP, IMAP, SMTP AUTH, basic auth, etc. Only modern auth (OAuth2/OIDC) is allowed.  
   - Apply Conditional Access policies that combine user, device, location, app, and risk conditions. Example: "If user is admin AND device is not compliant → block."

4. **Network layer – control where access comes from**  
   - Use geolocation & named locations to define trusted countries, corporate IP ranges, VPN ranges. Block or challenge sign-ins from high-risk or unknown regions.

5. **Application layer – control what they can do in apps**  
   - Enable SSO & session controls by centralizing authentication via IdP (Entra ID/Okta). Use session controls to limit actions (e.g., no download on unmanaged devices).  
   - Apply limited access restrictions, allowing web-only access, view-only mode, or blocking downloads for sensitive apps.

6. **Monitoring layer – continuously watch and adjust**  
   - Monitor sign-in risk & user risk by continuously evaluating behavior, anomalies, and threat signals. Auto-remediate (force password reset, require MFA, block).  
   - Audit & logs: Log all admin actions, sign-ins, Conditional Access decisions. Feed logs into SIEM for alerting, investigations, and compliance reporting.

Original post: [View on LinkedIn](https://www.linkedin.com/posts/sukhen-tiwari-48022916_understanding-zero-trust-architecture-is-share-7477865445807509504-RQD8/)

Presenter: [Sukhen Tiwari](https://www.linkedin.com/in/sukhen-tiwari-48022916)

## Media

![Article image](https://media.licdn.com/dms/image/v2/D5622AQH8iXuSxL_mLw/feedshare-shrink_800/B56Z8a2_1rHYAc-/0/1782862052998?e=2147483647&v=beta&t=rZyHPxLHa6WI2w5bZ3A4Xv29UTkczmb9oC1qpvMH9vI)

