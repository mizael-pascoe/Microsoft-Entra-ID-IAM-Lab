# Project 02 – User Identity Administration

## Objective

Implement and document cloud-based user identity administration in Microsoft Entra ID for the simulated Northstar Home Furnishings environment.

This project focuses on provisioning organizational identities, applying consistent naming and profile standards, representing users across multiple business locations, updating existing identity information, establishing a manager relationship, and validating user deletion and recovery.

---

## Business Scenario

Following the initial Microsoft Entra tenant configuration, Northstar Home Furnishings requires cloud identities for employees working across corporate, distribution, and retail showroom operations.

The identity structure was designed to represent users from multiple business functions and locations while maintaining consistent administrative standards.

The following location codes were used:

- **CORP** – Corporate Operations
- **DC100** – Distribution Center
- **ST200** – Retail Showroom
- **ST300** – Retail Showroom

All identities and organizational scenarios in this lab are fictional.

---

## Identity Naming Standard

A consistent naming convention was established for cloud identities.

### Display Name

`First Last`

### User Principal Name

`first.last@<tenant>.onmicrosoft.com`

The Microsoft-provided tenant domain is intentionally omitted from public documentation.

User principal names were designed to remain person-based rather than embedding department or location information directly into the username.

Organizational context was instead represented through Microsoft Entra user attributes.

---

## Organizational Identity Attributes

Each Northstar workforce identity was configured with relevant organizational information, including:

- First name
- Last name
- Display name
- User type
- Job title
- Department
- Office location

This separates the identity itself from organizational metadata and allows users to retain consistent identity names while their business attributes describe their role and placement within the organization.

---

## Provisioned Workforce

Eight fictional workforce identities were provisioned across the Northstar environment.

### Corporate Operations

- **Logan Howlett**
  - Job Title: IT Support Specialist
  - Department: IT
  - Office Location: CORP

- **Jubilation Lee**
  - Job Title: Financial Analyst
  - Department: Finance
  - Office Location: CORP

### Distribution Center

- **Manuel Perez**
  - Job Title: Inventory Specialist
  - Department: Inventory
  - Office Location: DC100

- **Jim Lyons**
  - Job Title: Inventory Manager
  - Department: Inventory
  - Office Location: DC100

- **Mike Beavers**
  - Job Title: Receiving Associate
  - Department: Receiving
  - Office Location: DC100

- **Edgar Villaruel**
  - Job Title: Shop Technician
  - Department: Shop Tech
  - Office Location: DC100

### Retail Showrooms

- **Scott Summers**
  - Job Title: Sales Associate
  - Department: Sales
  - Office Location: ST200

- **Rina Patel**
  - Job Title: Sales Associate
  - Department: Sales
  - Office Location: ST300

No security groups, administrative roles, or application assignments were configured as part of this project. These access-management components are reserved for later projects.

---

## Identity Profile Management

User administration was extended beyond initial account provisioning by modifying an existing identity after creation.

A manager relationship was established for the Inventory function:

**Jim Lyons – Inventory Manager**  
↓  
**Manuel Perez – Inventory Specialist**

Manuel Perez's Microsoft Entra profile was updated to identify Jim Lyons as the manager.

The updated profile was then reviewed to verify that the organizational relationship was successfully reflected in the identity record.

This exercise demonstrates modification of an existing cloud identity rather than limiting administration to initial account creation.

---

## User Lifecycle Validation

A temporary identity named **Lifecycle Test User** was created to validate user deletion and recovery without affecting the operational Northstar workforce.

The following lifecycle workflow was tested:

**Create User → Verify Active Identity → Delete User → Verify Deleted User State → Restore User → Validate Restored Identity**

After deletion, the temporary identity was verified under the Microsoft Entra **Deleted users** area.

The identity was then restored and returned to the active user directory.

Following restoration, the user metadata was reviewed and confirmed to have survived the deletion and recovery process.

The test identity was used only for lifecycle validation and was kept separate from the fictional Northstar operational workforce.

---

## Validation

Post-configuration checks confirmed the following identity and lifecycle states:

- **Identity & Attributes:** Verified all eight fictional workforce accounts as cloud-native `Member` identities with the intended first name, last name, display name, job title, department, and office location attributes across `CORP`, `DC100`, `ST200`, and `ST300`.
- **Manager Assignment:** Confirmed Manuel Perez's profile reflects Jim Lyons, Inventory Manager, as his manager.
- **Lifecycle & Recovery:** Verified `Lifecycle Test User` moved into **Deleted users** upon deletion and returned to the active directory with its metadata intact after restoration.

---

## Security and Documentation Considerations

The following practices were used throughout the project:

- Auto-generated initial passwords were not exposed in screenshots or public documentation.
- The tenant-specific `.onmicrosoft.com` domain value was excluded from published exhibits where unnecessary.
- Tenant identifiers and object identifiers were excluded from portfolio evidence.
- The personal tenant-administration identity was kept separate from the fictional Northstar workforce shown in public evidence.
- No unnecessary personal, contact, or HR information was fabricated solely to populate optional profile fields.
- Security groups and administrative role assignments were intentionally deferred to dedicated projects.

---

## Evidence

### Exhibit 1 – Northstar User Directory

![Northstar user directory](images/p2-01-northstar-user-directory.png)

The Microsoft Entra user directory shows eight fictional Northstar workforce identities distributed across corporate, distribution-center, and showroom locations.

The exhibit highlights the use of member identities and organizational attributes including job title, department, and office location.

The tenant administration account is separate from the fictional workforce and is excluded from the visible workforce listing.

### Exhibit 2 – User Manager Relationship

![User manager relationship](images/p2-02-user-manager-relationship.png)

The user profile demonstrates an update to an existing identity by associating Manuel Perez with Jim Lyons as the Inventory Manager.

This configuration represents organizational relationship data within the Microsoft Entra identity environment.

### Exhibit 3 – User Lifecycle Recovery

![User lifecycle recovery](images/p2-03-user-lifecycle-restore.png)

A temporary lifecycle-test identity was deleted and verified within the Deleted users area before restoration.

The exhibit captures the user recovery workflow while keeping the temporary identity separate from the operational Northstar workforce.

---

## Outcome

Project 02 established the initial Northstar cloud workforce and demonstrated multiple aspects of Microsoft Entra user identity administration.

The project included:

- Consistent cloud identity provisioning
- Multi-site organizational attribute management
- User profile administration
- Manager relationship configuration
- User deletion and recovery
- Post-restoration identity validation
- Sanitized portfolio evidence

The resulting workforce identities now provide the foundation for the next project:

**Project 03 – Security Groups & Membership Management**