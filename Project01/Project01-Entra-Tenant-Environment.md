# Project 01 – Microsoft Entra ID Tenant & Environment

## Objective

Establish and document the baseline Microsoft Entra ID environment for a simulated multi-site organization. This project focuses on initial tenant configuration, licensing identification, directory structure reconnaissance, and validation of core identity and access management components before implementing users, groups, roles, applications, and device identities.

---

## Lab Scenario

This lab simulates identity and access management for **Northstar Home Furnishings**, a fictional multi-site retail and distribution organization.

The business model includes:

- Corporate operations
- Distribution and warehouse operations
- Multiple retail showroom locations
- Department-based identity and access requirements

The environment is designed to provide realistic IAM scenarios while using entirely fictional organizational identities, naming conventions, and access requirements.

---

## Environment Overview

The Microsoft Entra environment was established using a dedicated Azure lab tenant.

### Baseline Environment

- **Directory Name:** Northstar Home Furnishings
- **Microsoft Entra Edition:** Microsoft Entra ID Free
- **Initial Domain:** Microsoft-provided `.onmicrosoft.com` domain
- **Users:** Initial administrative identity only
- **Groups:** No organizational groups configured
- **Devices:** No device identities configured
- **Enterprise Applications:** No organizational enterprise applications configured

Sensitive tenant identifiers are intentionally excluded from this documentation.

---

## Initial Tenant Configuration

The default directory name was updated to:

**Northstar Home Furnishings**

This provides a recognizable organizational identity for subsequent IAM administration and establishes the fictional business environment used throughout the lab.

The Microsoft-provided `.onmicrosoft.com` domain was retained as the initial identity namespace for the environment.

No custom domain was configured for this lab.

---

## Tenant Reconnaissance

Before creating organizational identities or access controls, the existing tenant configuration was reviewed to establish a clean baseline.

The following areas were inspected:

### Tenant Properties

Reviewed tenant-level properties including:

- Organization name
- Country/region
- Data location
- Language
- Administrative contact configuration

Tenant-specific identifiers were excluded from public documentation.

### Domain Configuration

Reviewed the Microsoft-provided `.onmicrosoft.com` domain currently available to the tenant.

The existing domain will initially provide the namespace for cloud identities created during later projects.

### Users

Verified that the tenant initially contained only the administrative identity used to establish and manage the lab environment.

No fictional business users were created during the baseline assessment.

### Groups

Verified that no organizational groups were configured.

Group structure and membership will be implemented separately as part of the identity and access management design.

### Administrative Roles

Reviewed the available Microsoft Entra administrative roles and confirmed the administrative context used to establish the lab.

Role assignments and least-privilege administration will be explored in a dedicated RBAC project.

### Device Identities

Reviewed the device identity environment and confirmed that no lab devices had yet been introduced into Microsoft Entra ID.

Device registration and join scenarios will be implemented and validated separately.

### Enterprise Applications

Reviewed the Enterprise Applications environment and confirmed that no organizational enterprise applications had yet been configured.

Application access management will be implemented in a later project.

### Monitoring and Audit Logs

Reviewed Microsoft Entra audit logging to become familiar with the tenant's administrative activity and monitoring capabilities.

A dedicated monitoring project will later examine sign-in and identity activity in greater detail.

---

## Licensing Assessment

The tenant currently uses **Microsoft Entra ID Free**.

The initial lab projects will focus on functionality available within the current environment. Features requiring additional Microsoft Entra licensing will be evaluated separately before implementation.

This approach allows the core identity environment to be built and documented before introducing premium IAM capabilities.

---

## Security and Documentation Considerations

The lab follows several documentation practices intended to keep the public portfolio environment safe and professional:

- Tenant IDs and other unnecessary unique identifiers are excluded or redacted from published evidence.
- Personal account information is excluded from portfolio screenshots.
- All organizational users, departments, locations, and access scenarios are fictional.
- The lab does not reproduce or claim to represent the actual identity infrastructure of any previous employer.
- Configuration changes are validated before being documented as completed.

---

## Evidence

### Exhibit 1 – Microsoft Entra Tenant Baseline

![Microsoft Entra tenant baseline](images/p1-01-entra-tenant-overview.png)

The Microsoft Entra tenant overview establishes the initial Northstar Home Furnishings cloud identity environment. At this stage, the tenant contained one administrative identity with no organizational groups, registered devices, or enterprise applications configured.

Sensitive tenant information has been redacted from the public exhibit.

### Exhibit 2 – Tenant Properties

![Microsoft Entra tenant properties](images/p1-02-entra-tenant-properties.png)

The tenant properties confirm the Northstar Home Furnishings organization name and baseline regional, data location, and notification language configuration.

Sensitive tenant identifiers were intentionally excluded from the captured exhibit.

---

## Outcome

A dedicated Microsoft Entra ID lab environment was established and reviewed before implementing production-style identity objects.

The tenant now provides a clean baseline for subsequent projects involving:

- User identity administration
- Security groups and membership management
- Administrative roles and RBAC
- Authentication and MFA
- Device identity
- Enterprise application access
- Conditional Access, subject to licensing
- Identity monitoring and sign-in investigation
- Future hybrid identity integration with the existing Active Directory lab


