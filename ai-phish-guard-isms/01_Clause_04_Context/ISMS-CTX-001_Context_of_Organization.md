# AI PHISH GUARD
# Context of the Organization Report

| Document Information | Details |
|---|---|
| Document ID | ISMS-CTX-001 |
| Version | 0.1 |
| Status | Draft |
| Standard | ISO/IEC 27001:2022 |
| Amendment | 1:2024 |
| Document Owner | ISMS Manager |
| Approver | Top Management |
| Classification | Internal |
| Review Frequency | At least annually and upon significant changes |

## 1. Purpose

This document identifies the internal and external issues relevant to the purpose and strategic direction of AI Phish Guard that may affect the achievement of intended Information Security Management System (ISMS) outcomes.

## 2. Organization and Product Overview

AI Phish Guard is a publicly distributed Chrome browser extension designed to identify potentially malicious URLs using a self-hosted machine learning model.

The current technology profile includes:

- Frontend: JavaScript Chrome Extension.
- Backend: Node.js.
- Detection engine: Self-hosted Machine Learning Model.
- Data collection: URL only, as currently reported.
- Distribution: Public users.
- Deployment status: Published.

## 3. Internal Issues

The following issues have been identified as candidates for assessment:

| ID | Internal Issue | Relevance |
|---|---|---|
| INT-01 | JavaScript extension security | Code integrity and browser permissions |
| INT-02 | Node.js backend security | API security and service availability |
| INT-03 | ML model integrity | Detection reliability and model protection |
| INT-04 | URL processing | Confidentiality and privacy |
| INT-05 | Public distribution | Increased attack surface |
| INT-06 | Software maintenance | Patch and vulnerability management |
| INT-07 | Developer access | Source code protection |
| INT-08 | Deployment management | Release integrity |

These issues must be validated against actual operations.

## 4. External Issues

| ID | External Issue | Relevance |
|---|---|---|
| EXT-01 | Evolving phishing techniques | Detection effectiveness |
| EXT-02 | Malicious API requests | Backend protection |
| EXT-03 | Chrome platform changes | Compatibility and security |
| EXT-04 | Third-party package vulnerabilities | Supply-chain security |
| EXT-05 | Applicable privacy regulations | Legal compliance |
| EXT-06 | Hosting provider dependency | Availability and resilience |
| EXT-07 | Emerging cybersecurity threats | Security monitoring |

## 5. Climate Change Consideration

In accordance with ISO/IEC 27001:2022 Amendment 1:2024, the organization shall determine whether climate change is a relevant issue.

Potential considerations include:

- Climate-related power outages affecting hosting infrastructure.
- Extreme weather affecting infrastructure availability.
- Cloud provider resilience and disaster recovery.
- Customer requirements concerning environmental resilience.

The relevance assessment shall be documented and reviewed by management.

## 6. Monitoring and Review

The organization shall periodically review internal and external issues and update this document when significant changes occur.

Review triggers include:

- Major application architecture changes.
- New infrastructure or hosting providers.
- Significant security incidents.
- Changes in applicable laws or regulations.
- New business services.
- Significant changes in the threat environment.

## 7. Responsibilities

| Role | Responsibility |
|---|---|
| Top Management | Review and approve organizational context |
| ISMS Manager | Maintain this document |
| Development Lead | Identify development-related issues |
| Infrastructure Owner | Identify infrastructure-related issues |
| Security Lead | Monitor cybersecurity developments |

Roles are proposed and must be assigned formally.

## 8. Supporting Evidence

The following evidence should be maintained:

1. Application architecture diagram.
2. Infrastructure inventory.
3. Software development lifecycle documentation.
4. Interested Parties Register.
5. Legal and Regulatory Requirements Register.
6. Risk Assessment Report.
7. Management review records.

## 9. Approval

Prepared by: Madhav Pathak

Reviewed by: Pranav Aggarwal

Approved by: Pranav Aggarwal

Approval Date: 12-28-2026

Effective Date: 12-28-2026

## 10. Revision History

| Version | Date | Description | Approval |
|---|---|---|---|
| 0.1 | [12-28-2026] | Initial draft | Pending |