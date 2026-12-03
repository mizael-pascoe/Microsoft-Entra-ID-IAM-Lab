# Microsoft Entra ID IAM Lab

## Overview

This repository documents a hands-on Microsoft Entra ID identity and access management (IAM) lab built around a simulated multi-site organization.

The lab is designed to develop and demonstrate practical experience with cloud identity administration, access management, authentication, administrative roles, device identity, enterprise applications, and identity monitoring.

Rather than treating each exercise as an isolated configuration task, the projects use a consistent fictional business environment to connect technical decisions with realistic organizational requirements.

---

## Lab Scenario

The environment represents **Northstar Home Furnishings**, a fictional multi-site retail and distribution organization.

The simulated organization includes:

- **Corporate Operations**
  - IT
  - Human Resources
  - Finance
  - Customer Service

- **Distribution Center**
  - Inventory
  - Receiving
  - Shop Tech
  - Delivery Prep
  - Management

- **Retail Showrooms**
  - Sales
  - Bedding
  - Rugs
  - Upholstery
  - Case Goods

Locations and departments will be introduced throughout the lab as required by each identity and access scenario.

All organizational identities, location codes, naming conventions, and access requirements used in this repository are fictional.

---

## Lab Environment

The lab currently uses:

- Microsoft Entra ID
- Microsoft Entra ID Free
- Dedicated Azure lab tenant
- Microsoft Entra admin center
- Git and GitHub for version control and technical documentation

Existing VMware-based Windows and Active Directory lab infrastructure will remain available for future device and hybrid identity scenarios.

Sensitive tenant identifiers and personal account information are excluded or redacted from public documentation.

---

## Project Roadmap

### Completed

#### [Project 01 – Microsoft Entra ID Tenant & Environment](Project01/Project01-Entra-Tenant-Environment.md)

Established and documented the Microsoft Entra tenant baseline for Northstar Home Furnishings, including initial tenant configuration, licensing identification, directory reconnaissance, and review of core identity, device, application, administrative, and monitoring areas.

#### [Project 02 – User Identity Administration](Project02/Project02-User-Identity-Administration.md)

Provisioned and managed a fictional multi-site cloud workforce in Microsoft Entra ID using consistent identity naming and organizational attributes. The project also demonstrated profile updates, manager relationships, and user lifecycle recovery through deletion and restoration.

#### [Project 03 – Security Groups & Membership Management](Project03/Project03-Security-Groups-Membership-Management.md)

Designed and implemented a cloud security-group structure for Northstar Home Furnishings using assigned membership, location-specific and cross-location access populations, delegated group ownership, and validated membership lifecycle changes.

#### [Project 04 – Authentication & MFA](Project04/Project04-Authentication-MFA.md)

Implemented and validated multifactor authentication using Security Defaults and Microsoft Authenticator, including authentication-method reconnaissance, number matching, fresh sign-in validation, and administrator-side verification of the registered authentication method.

---

### Planned

#### Project 05 – Administrative Roles & RBAC

Explore Microsoft Entra administrative roles and implement least-privilege administrative access.

#### Project 06 – Device Identity

Introduce a lab workstation into the Microsoft Entra environment and examine its device identity and registration or join state.

#### Project 07 – Enterprise Applications & Access Management

Explore enterprise application identity, user and group assignment, and application access management.

#### Project 08 – Conditional Access

Evaluate and implement Conditional Access scenarios where available under the lab's licensing configuration.

#### Project 09 – Identity Monitoring & Sign-in Investigation

Review identity activity, sign-in information, and administrative events to practice monitoring and investigation workflows.

---

## Future Lab Expansion

Planned areas of development include:

- Integration with the existing Windows Active Directory lab
- Hybrid identity synchronization
- Hybrid device identity scenarios
- Additional Microsoft Entra licensing features where appropriate

The longer-term goal is to connect the existing on-premises Active Directory environment with the Microsoft Entra lab to demonstrate identity administration across both traditional and cloud-based environments.

---

## Documentation Approach

Each project is documented as it is built using the following workflow:

**Configure → Validate → Capture Evidence → Document → Commit**

Project documentation focuses on:

- Administrative objective
- Business context
- Configuration performed
- Validation of the implemented result
- Security considerations
- Sanitized screenshots and supporting evidence
- Project outcome

This approach keeps the repository aligned with the actual state of the lab rather than documenting unimplemented configurations.

---

## Repository Structure

```text
Microsoft-Entra-ID-IAM-Lab/
│
├── README.md
│
├── Project01/
│   ├── Project01-Entra-Tenant-Environment.md
│   └── images/
│       ├── p1-01-entra-tenant-overview.png
│       └── p1-02-entra-tenant-properties.png
│
├── Project02/
│   ├── Project02-User-Identity-Administration.md
│   └── images/
│       ├── p2-01-northstar-user-directory.png
│       ├── p2-02-user-manager-relationship.png
│       └── p2-03-user-lifecycle-restore.png
│
├── Project03/
│   ├── Project03-Security-Groups-Membership-Management.md
│   └── images/
│       ├── p3-01-northstar-security-groups.png
│       ├── p3-02-group-ownership-membership.png
│       └── p3-03-membership-lifecycle.png
│
└── Project04/
    ├── Project04-Authentication-MFA.md
    └── images/
        ├── p4-01-mfa-registration-prompt.png
        ├── p4-02-authenticator-registration-success.png
        └── p4-03-authentication-method-validation.png

---