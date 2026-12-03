# Project 04 – Authentication & MFA

## Objective

Implement and validate multifactor authentication (MFA) within the **Northstar Home Furnishings** Microsoft Entra ID environment.

This project focuses on establishing the tenant's authentication baseline, evaluating Security Defaults, registering Microsoft Authenticator for a workforce identity, validating number-matching MFA during sign-in, and confirming the resulting authentication method from the administrator perspective.

---

## Business Scenario

Northstar Home Furnishings has established its cloud identity directory, workforce accounts, and security-group structure.

The next phase is to strengthen authentication beyond password-only access.

Because the lab currently operates with **Microsoft Entra ID Free**, the project uses **Security Defaults** as the tenant's baseline MFA enforcement mechanism rather than implementing custom Conditional Access policies.

The fictional `CORP` IT identity **Logan Howlett** was selected as the test identity for the authentication workflow.

---

## Authentication Baseline

Before modifying user authentication, the tenant's authentication-method policy and baseline enforcement settings were reviewed.

The **Authentication methods** policy showed several methods enabled in the tenant baseline, including **Microsoft Authenticator**, **Passkey (FIDO2)**, **Temporary Access Pass**, **Software OATH tokens**, **Password**, and **Email OTP**. Other methods, including SMS, voice calling, certificate-based authentication, hardware OATH tokens, Verified ID, and QR code authentication, were not enabled.

In this lab, the **Authentication methods** policy defines which authentication methods are available, while **Security Defaults** provides the tenant's baseline MFA protections under **Microsoft Entra ID Free**.

---

## Security Defaults

Tenant properties were reviewed to determine how MFA was currently enforced.

**Security Defaults** was confirmed as:

`Enabled (recommended)`

The tenant therefore already had Microsoft's baseline identity protections enabled before the test identity was enrolled in Microsoft Authenticator.

Security Defaults was retained rather than disabled or replaced during this project.

Granular Conditional Access policy design is deferred to a later project because Conditional Access requires Microsoft Entra ID P1 or higher licensing.

---

## Authentication Registration Scenario

### Administrative Password Reset

The original temporary credential for Logan Howlett was no longer available.

To begin controlled authentication testing, an administrator reset the cloud identity's password and generated a new temporary credential.

The temporary credential was used only to initiate the test identity's first interactive sign-in.

At sign-in, Microsoft Entra required the temporary password to be replaced with a new password before the authentication workflow could continue.

No passwords or temporary credentials were captured in published evidence.

### MFA Registration Prompt

After the password-change requirement was completed, the test identity was prompted to configure additional verification.

The sign-in experience presented the **"Let's keep your account secure"** registration workflow and directed the user toward Microsoft Authenticator configuration.

This confirmed that the test identity was being brought into the tenant's additional-verification registration process rather than being allowed to continue with password-only authentication.

---

## Microsoft Authenticator Registration

Microsoft Authenticator was registered as an authentication method for Logan Howlett.

The registration workflow included:

1. Initiating Microsoft Authenticator setup from the interactive sign-in flow
2. Adding the Northstar work or school identity to Microsoft Authenticator
3. Completing the device-registration challenge
4. Performing number-matching verification
5. Approving the authentication request on the registered mobile device
6. Confirming successful Microsoft Authenticator registration

After registration, Microsoft reported:

- **Authenticator Added**
- Microsoft Authenticator could be used to approve sign-ins and generate one-time codes
- Microsoft Authenticator was established as the identity's default sign-in method

QR codes, one-time passwords, temporary challenge numbers, and other active authentication material were excluded from portfolio evidence.

---

## Functional MFA Validation

Registration success was not treated as sufficient proof that MFA was functioning.

A new isolated browser session was opened and Logan Howlett performed a fresh interactive sign-in.

The subsequent authentication event required:

**Password → Microsoft Authenticator → Number Matching → Local Device Approval**

The number displayed by the sign-in experience was matched within Microsoft Authenticator, and the approval was authorized on the registered mobile device.

The authentication completed successfully and the test identity reached the Northstar Microsoft Entra environment.

This confirmed that the registered Microsoft Authenticator method was operational during a new authentication event rather than existing only as a successfully enrolled method.

---

## Administrative Authentication-Method Validation

Following successful end-user authentication, the identity was reviewed from the Microsoft Entra administrator perspective.

Under:

**Logan Howlett → Authentication methods**

the tenant reported:

- **Default sign-in method:** Microsoft Authenticator notification
- **Usable authentication method:** Microsoft Authenticator
- **System-preferred MFA method:** `PhoneAppNotification`
- **System-preferred MFA status:** Enabled

The registered Microsoft Authenticator device was also visible in the identity's authentication-method configuration.

This provided administrator-side validation that the authentication method created during the end-user registration workflow was associated with the intended cloud identity.

---

## Licensing Boundaries

The project also identified boundaries between the current Microsoft Entra ID Free environment and premium identity-management capabilities.

### Available in the Current Lab

The project successfully demonstrated:

- Security Defaults
- Microsoft Authenticator registration
- MFA number matching
- MFA-protected interactive sign-in
- Administrative review of an individual user's registered authentication method

### Premium Capability Boundary

The **User registration details** reporting interface was evaluated during authentication reconnaissance.

Access returned:

`401 – You need a Microsoft Entra ID Premium license to use this feature.`

The result was treated as a licensing boundary rather than a configuration failure.

Premium authentication reporting and granular Conditional Access policy design were therefore not represented as implemented capabilities in this project.

---

## Validation

Post-configuration checks confirmed the following authentication and lifecycle states:

- **Security Baseline:** Verified Security Defaults remained enabled as the tenant's baseline MFA enforcement mechanism.
- **Authentication Registration:** Confirmed Logan Howlett was prompted for additional security verification and successfully registered Microsoft Authenticator.
- **MFA Challenge:** Verified a fresh interactive sign-in required Microsoft Authenticator number matching and local approval before authentication completed.
- **Administrative Verification:** Confirmed Microsoft Authenticator notification as the user's default sign-in method and `PhoneAppNotification` as the system-preferred MFA method.
- **Licensing Boundary:** Confirmed premium user-registration reporting was unavailable under the current Microsoft Entra ID Free environment.

---

## Security & Documentation Considerations

The following practices were used throughout the authentication exercise:

- A fictional Northstar workforce identity was used for MFA testing rather than publishing personal administrator authentication details.
- Temporary passwords and permanent passwords were never captured in portfolio evidence.
- MFA QR registration codes were treated as sensitive and excluded from screenshots.
- One-time passwords and number-matching challenge values were not published.
- Tenant-specific identifiers and generated domain information were redacted where unnecessary.
- A successful enrollment message was independently validated through a fresh MFA-protected sign-in.
- Premium capabilities were documented as licensing boundaries rather than represented as implemented features.
- The known-good Microsoft Authenticator registration was retained after validation rather than removed solely to repeat the enrollment process.

---

## Evidence

### Exhibit 1 – MFA Registration Requirement

![MFA registration prompt](images/p4-01-mfa-registration-prompt.png)

The interactive sign-in flow prompts the Northstar test identity to configure an additional verification method.

The exhibit establishes the transition from password authentication into the tenant's security-information registration workflow.

Sensitive tenant-specific identity information was redacted before publication.

### Exhibit 2 – Microsoft Authenticator Registration

![Microsoft Authenticator registration success](images/p4-02-authenticator-registration-success.png)

The registration workflow confirms that Microsoft Authenticator was successfully added and established as the test identity's default sign-in method.

Active QR codes, one-time passwords, and number-matching challenge values were excluded from published evidence.

### Exhibit 3 – Administrative Authentication-Method Validation

![Authentication method validation](images/p4-03-authentication-method-validation.png)

The Microsoft Entra administrator view confirms Microsoft Authenticator as a usable authentication method for Logan Howlett and identifies Microsoft Authenticator notification as the default sign-in method.

The same administrative view reports `PhoneAppNotification` as the system-preferred MFA method with system-preferred MFA enabled.

---

## Outcome

Project 04 established and validated multifactor authentication for a Northstar cloud identity using Microsoft Authenticator and the protections currently available through the Microsoft Entra ID Free tenant.

The project demonstrated:

- Authentication-method reconnaissance
- Security Defaults validation
- Administrative password reset and first-sign-in password change
- MFA security-information registration
- Microsoft Authenticator enrollment
- Number-matching verification
- Functional MFA testing through a fresh interactive sign-in
- Administrator-side authentication-method verification
- Identification of Free versus Premium authentication-management boundaries
- Secure handling of authentication evidence

The resulting authentication configuration provides a stronger identity-security baseline for subsequent Northstar access-management projects.

The next project focuses on:

**Project 05 – Administrative Roles & RBAC**