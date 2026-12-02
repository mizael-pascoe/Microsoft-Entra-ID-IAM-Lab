# Project 03 – Security Groups & Membership Management

## Objective

Design and implement a Microsoft Entra security-group structure for the simulated Northstar Home Furnishings environment.

This project focuses on organizing cloud identities into purpose-based security groups, establishing consistent group naming standards, managing assigned membership, distinguishing group ownership from resource membership, and validating membership changes through a controlled lifecycle scenario.

---

## Business Scenario

Following the provisioning of the Northstar workforce, users need to be organized into logical access populations based on business function and location.

The group structure was designed around the existing Northstar locations:

- **CORP** – Corporate Operations
- **DC100** – Distribution Center
- **ST200** – Retail Showroom
- **ST300** – Retail Showroom

Security groups were used to represent both location-specific business functions and a cross-location Sales population.

No permissions to production resources are represented in this lab. The groups provide an identity and access-management foundation for later application, device, and policy scenarios.

---

## Group Design Standard

A consistent naming convention was established for Northstar security groups:

`SG-<Location>-<Function>`

The `SG` prefix identifies the object as a security group, while the remaining components describe its intended organizational scope.

Examples include:

- `SG-CORP-IT`
- `SG-DC100-Inventory`
- `SG-ST200-Sales`

A cross-location group was also created using the same convention:

`SG-All-Sales`

This group represents a business function spanning multiple Northstar showroom locations rather than a single physical site.

---

## Implemented Security Groups

Eight cloud-based security groups were created using **Assigned** membership.

### Corporate Operations

- `SG-CORP-IT`
- `SG-CORP-Finance`

### Distribution Center

- `SG-DC100-Inventory`
- `SG-DC100-Receiving`
- `SG-DC100-ShopTech`

### Retail Showrooms

- `SG-ST200-Sales`
- `SG-ST300-Sales`

### Cross-Location

- `SG-All-Sales`

The group design separates location-specific access populations from broader functional populations.

For example, showroom Sales identities can belong to their respective location group while also participating in the broader `SG-All-Sales` group.

---

## Assigned Membership

Assigned membership was used throughout the project so that group membership could be explicitly administered and validated.

The permanent membership structure included:

### `SG-CORP-IT`

- Logan Howlett

### `SG-CORP-Finance`

- Jubilation Lee

### `SG-DC100-Inventory`

- Jim Lyons
- Manuel Perez

### `SG-DC100-Receiving`

- Mike Beavers

### `SG-DC100-ShopTech`

- Edgar Villaruel

### `SG-ST200-Sales`

- Scott Summers

### `SG-ST300-Sales`

- Rina Patel

### `SG-All-Sales`

- Scott Summers
- Rina Patel

This structure demonstrates that a user can participate in multiple security groups when business requirements overlap.

---

## Group Ownership and Delegated Management

Object-level group ownership was evaluated separately from group membership (and kept distinct from directory-wide Entra RBAC roles, which are covered in a separate RBAC project).

The distinction used throughout this project was:

- **Group Ownership:** Represents delegated administrative control over a specific group object, such as managing its membership.
- **Group Membership:** Represents participation in the access population represented by the group.

The `SG-DC100-Inventory` group was configured with:

**Owner:** Jim Lyons

**Members:**
- Jim Lyons
- Manuel Perez

Jim Lyons was intentionally configured as both an owner and a member because the simulated business role requires both management responsibility and participation in the Inventory access population.

This demonstrates that ownership and membership are separate relationships even when the same identity holds both.

During group administration, an additional ownership scenario was encountered with `SG-DC100-ShopTech`. Edgar Villaruel was initially configured as both an owner and member. Because the intended design did not require Edgar to administer the group, group ownership was adjusted while Edgar remained a member.

This reinforced the distinction between responsibility for managing a group and membership in the group itself.

---

## Membership Lifecycle Validation

A temporary membership scenario was used to validate ongoing group administration after the initial group structure had been established.

Rina Patel normally belongs to the ST300 Sales population.

A temporary business scenario was simulated in which Rina required membership in the ST200 Sales group while supporting the ST200 showroom.

The workflow was:

**Baseline Membership → Add Temporary Member → Validate Membership → Remove Temporary Member → Validate Restored State**

### Baseline State

`SG-ST200-Sales` contained:

- Scott Summers

### Temporary State

Rina Patel was added to `SG-ST200-Sales`, producing:

- Scott Summers
- Rina Patel

The change was validated after the membership update.

### Restored State

Rina Patel was then removed from `SG-ST200-Sales`.

The group was reviewed again and confirmed to have returned to its intended permanent configuration:

- Scott Summers

This exercise validated both membership addition and membership removal while ensuring that the temporary administrative change did not remain in the production-style lab configuration.

---

## Dynamic Membership Assessment

Dynamic membership was reviewed as a potential automation option.

The existing user attributes created during Project 02, such as department and office location, could support attribute-driven group designs in a suitably licensed environment.

For example, a future dynamic Sales group could evaluate organizational attributes rather than requiring administrators to maintain every membership manually.

Dynamic membership was not implemented in this project because the current lab uses Microsoft Entra ID Free. Premium-dependent dynamic membership functionality will be revisited if appropriate licensing is introduced later in the lab.

Assigned membership was therefore retained for the Project 03 implementation.

---

## Validation

Post-configuration checks confirmed the following baseline and lifecycle states:

- **Group Configuration:** Verified that all eight security groups are cloud-native, security-enabled, and configured with `Assigned` membership under the `SG-<Location>-<Function>` naming standard.
- **Permanent Membership:** Confirmed each user was mapped to the intended location-specific groups and, where applicable, the cross-location `SG-All-Sales` group.
- **Ownership Boundaries:** Verified Jim Lyons as both owner and member of `SG-DC100-Inventory`, and confirmed Edgar Villaruel was removed as owner of `SG-DC100-ShopTech` while remaining a member.
- **Lifecycle Cleanup:** Verified Rina Patel's temporary addition to `SG-ST200-Sales`, then confirmed that removal restored Scott Summers as the sole permanent member.

---

## Security and Documentation Considerations

The following practices were used throughout the project:

- Groups were created for specific organizational purposes rather than as generic test objects.
- Group names identify the intended location and business function.
- Ownership and membership were treated as separate administrative concepts.
- Temporary membership changes were removed after validation.
- Object IDs and unnecessary tenant-specific identifiers were excluded from published evidence.
- No permissions were assigned to fictional production resources that do not exist in the lab.
- Dynamic membership was evaluated but not implemented without the appropriate licensing.
- Group nesting was intentionally deferred until a future access scenario provides a specific requirement for it.

---

## Evidence

### Exhibit 1 – Northstar Security Group Architecture

![Northstar security groups](images/p3-01-northstar-security-groups.png)

The Microsoft Entra group directory shows the eight cloud-based Northstar security groups created for corporate, distribution-center, showroom, and cross-location access populations.

The exhibit demonstrates the consistent naming standard as well as Security group type, Assigned membership, cloud source, and security-enabled status.

### Exhibit 2 – Group Ownership and Membership

![Group ownership and membership](images/p3-02-group-ownership-membership.png)

The `SG-DC100-Inventory` security group demonstrates the distinction between group ownership and group membership.

Jim Lyons is shown as the designated owner and also participates as a member of the Inventory access population, while Manuel Perez participates as a group member without ownership.

### Exhibit 3 – Membership Lifecycle

![Group membership lifecycle](images/p3-03-membership-lifecycle.png)

A temporary cross-location assignment was tested by adding Rina Patel to `SG-ST200-Sales`.

The captured sequence documents the membership addition, validates the temporary expanded membership, confirms Rina Patel's removal, and verifies that the group returned to its intended steady state with Scott Summers as the sole member.

---

## Outcome

Project 03 established a structured Microsoft Entra security-group model for the Northstar Home Furnishings environment.

The project demonstrated:

- Purpose-based security-group design
- Consistent group naming conventions
- Assigned membership administration
- Location-specific and cross-location grouping
- Group ownership and delegated management concepts
- Separation of ownership from resource membership
- Membership addition and removal
- Post-change validation and cleanup
- Evaluation of dynamic membership for future premium-enabled scenarios

The resulting groups provide an access-management foundation for later Northstar projects involving applications, authentication policies, devices, and other Microsoft Entra controls.

The next project focuses on:

**Project 04 – Authentication & MFA**