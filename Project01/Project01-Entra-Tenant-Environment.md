# Project 01 – Microsoft Entra ID Tenant & Environment

## Objective

Establish and document a clean baseline **Microsoft Entra ID** environment for a simulated multi-site organization.

This project covers initial tenant configuration, licensing identification, directory reconnaissance, and baseline validation before creating users, groups, roles, applications, and device identities.

---

## Lab Scenario

This lab models identity and access management (IAM) for **Northstar Home Furnishings**, a fictional multi-site retail and distribution organization operating across:

- **CORP** – Corporate operations
- **DC100** – Distribution and warehouse operations
- **ST200 & ST300** – Retail showroom locations
- Department-based identity and access boundaries

All organizations, users, locations, and access scenarios in this repository are fictional and do not represent any real employer or production environment.

---

## Baseline Environment

The Microsoft Entra environment was established using a dedicated Azure lab tenant.

The directory began in the following baseline state:

| Component | Baseline State |
| :--- | :--- |
| **Directory Name** | Northstar Home Furnishings |
| **Entra Edition** | Microsoft Entra ID Free |
| **Initial Domain** | Microsoft-provided `.onmicrosoft.com` domain |
| **Users** | 1 initial administrative identity |
| **Groups** | 0 organizational groups |
| **Devices** | 0 device identities |
| **Enterprise Applications** | 0 organizational enterprise applications |

No custom domain was configured for this lab.

---

## Tenant Configuration & Reconnaissance

Before introducing additional IAM objects or access controls, the tenant was inspected to confirm its initial configuration and establish a known baseline.

- **Directory & Domain:** Updated the directory display name to **Northstar Home Furnishings** and retained the Microsoft-provided `.onmicrosoft.com` domain as the initial cloud identity namespace.
- **Tenant Properties:** Reviewed organization name, country/region, primary data location, notification language, and administrative contact configuration.
- **Core Directory Objects:** Confirmed only the initial administrative identity existed, with no organizational groups, device identities, or enterprise applications configured.
- **Administrative Roles & Monitoring:** Reviewed available Microsoft Entra administrative roles and inspected audit logging capabilities ahead of dedicated RBAC and monitoring projects.
- **Licensing Scope:** Confirmed the tenant uses **Microsoft Entra ID Free**. Premium-dependent capabilities will be evaluated separately before implementation.

---

## Validation

Post-configuration checks confirmed the following baseline tenant states:

- **Directory Configuration:** Verified the directory display name as **Northstar Home Furnishings** and confirmed the Microsoft-provided `.onmicrosoft.com` domain remained the initial cloud identity namespace.
- **Licensing:** Confirmed the environment operates with **Microsoft Entra ID Free**.
- **Directory Baseline:** Confirmed the tenant initially contained one administrative identity with no organizational groups, device identities, or enterprise applications configured.
- **Tenant Properties:** Verified the configured country/region, primary data location, and notification language before beginning identity administration.

---

## Security & Redaction Standards

The following practices were established for public portfolio documentation:

- Tenant IDs, Object IDs, and other unnecessary unique identifiers are excluded or redacted from published evidence.
- Personal administrative-account details are excluded from portfolio screenshots where unnecessary.
- All organizational identities, departments, locations, and access scenarios are fictional.
- The lab does not reproduce or claim to represent the identity infrastructure of any previous employer.
- Configuration changes are validated before being documented as complete.

---

## Evidence

### Exhibit 1 – Microsoft Entra Tenant Baseline

![Microsoft Entra tenant baseline](images/p1-01-entra-tenant-overview.png)

The Microsoft Entra tenant overview establishes the initial **Northstar Home Furnishings** cloud identity environment with one administrative identity and no organizational groups, device identities, or enterprise applications configured.

Sensitive tenant identifiers and the unique Microsoft-provided domain prefix were redacted from the public exhibit.

### Exhibit 2 – Tenant Properties

![Microsoft Entra tenant properties](images/p1-02-entra-tenant-properties.png)

The tenant properties confirm the **Northstar Home Furnishings** organization name and baseline regional, data-location, and notification-language configuration.

Sensitive tenant identifiers were intentionally excluded from the captured exhibit.

---

## Outcome & Next Steps

Project 01 established and validated the baseline Microsoft Entra ID environment that supports the remaining Northstar IAM projects.

The project demonstrated:

- Initial tenant configuration
- Microsoft Entra ID Free licensing identification
- Directory and identity-namespace reconnaissance
- Baseline directory-object validation
- Administrative-role and monitoring reconnaissance
- Security-conscious evidence sanitization

The validated tenant provides the foundation for:

- **Project 02:** User Identity Administration
- **Project 03:** Security Groups & Membership Management
- **Project 04:** Authentication & MFA
- **Project 05:** Administrative Roles & RBAC
- **Project 06:** Device Identity
- **Project 07:** Enterprise Applications & Access Management
- **Project 08:** Conditional Access, subject to licensing
- **Project 09:** Identity Monitoring & Sign-in Investigation
- **Future Expansion:** Hybrid identity integration with the existing Active Directory lab
