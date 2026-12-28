# ISMS-SCP-003 – ISMS Scope Statement

| Document Information | Details |
|---|---|
| Document ID | ISMS-SCP-003 |
| Project | AI Phish Guard |
| Standard | ISO/IEC 27001:2022 |
| Version | 0.1 |
| Status | Draft – Pending Review and Approval |
| Classification | Internal |
| Document Owner | Phish Guard ISMS Team |
| Approval Authority | Phish Guard Team Lead / Management Representative |

## 1. Purpose

This document defines the boundaries and applicability of the Information Security Management System (ISMS) established for AI Phish Guard.

The scope is defined considering the organization's context, interested parties, information security requirements, and interfaces and dependencies with external organizations.

## 2. ISMS Scope Statement

The Information Security Management System of **Phish Guard** covers the design, development, deployment, operation, maintenance and security management of **AI Phish Guard**, a publicly available Chrome browser extension that identifies potentially malicious URLs using a machine learning model.

The scope includes the JavaScript-based Chrome extension, Node.js backend deployed on Vercel, Python machine learning model hosted on Render, associated source code, development and deployment processes, access management, security monitoring, vulnerability management and incident response.

The scope also addresses relevant external service dependencies, including Vercel, Render and the Google Chrome platform.

The ISMS applies to the Phish Guard team members and operational activities responsible for these services.

Legal ownership and the formal certification entity remain subject to confirmation.

## 3. Organizational Boundaries

The ISMS applies to the personnel and roles responsible for developing, administering, maintaining and securing AI Phish Guard.

The following organizational details must be confirmed:

- Legal organization or individual responsible for AI Phish Guard: [TBD]
- Operating location(s): [TBD]
- Development personnel: [TBD]
- System administrators: [TBD]
- Other relevant operational roles: [TBD]

## 4. Technological Boundaries

| Component | Technology / Provider | Scope Treatment |
|---|---|---|
| Browser extension | JavaScript / Chrome | Included |
| Backend | Node.js / Vercel | Included |
| ML model | Python / Render | Included |
| Source code | [GitHub or other repository – confirm] | Included if used for project development |
| Cloud infrastructure | Vercel | External service dependency; applicable interfaces and responsibilities addressed |
| Model hosting infrastructure | Render | External service dependency; applicable interfaces and responsibilities addressed |

## 5. Interfaces and Dependencies

AI Phish Guard depends on external services and platforms, including:

- Vercel for backend hosting and deployment.
- Render for Python ML model hosting.
- Google Chrome and the Chrome Web Store for extension distribution and execution.
- Source code hosting and version control services, if applicable.
- Internet connectivity and other supporting infrastructure.

Security responsibilities, service availability, access controls and relevant contractual obligations associated with these dependencies shall be evaluated.

## 6. Information Assets

The following information assets are potentially relevant to the ISMS:

- Application source code.
- Backend configuration and deployment information.
- ML model files and related configuration.
- URLs processed by the application.
- Authentication credentials, API keys and secrets.
- Security logs and operational records.
- Documentation and risk management records.

Actual data collection, transmission, storage, logging, retention and deletion practices shall be verified.

## 7. Exclusions

No organizational, technological or process exclusions are approved at this draft stage.

Any proposed exclusion shall be documented with its justification and evaluated for its effect on the ISMS and the organization's ability to provide information security.

## 8. Scope Review

The scope shall be reviewed:
- At least annually.
- When significant architectural or organizational changes occur.
- When hosting providers or third-party dependencies change.
- When new services or data-processing activities are introduced.
- Following significant security incidents or audit findings.

## 9. Approval

| Role | Name | Signature / Approval | Date |
|---|---|---|---|
| Document Owner | Madhav Pathak | [Pending] | 12-28-2026 |
| Management Approver | Pranav Aggarwal | [Pending] | 12-28-2026 |

## 10. Revision History

| Version | Date | Description | Author |
|---|---|---|---|
| 0.1 | 12-28-2026 | Initial draft | Madhav Pathak |