# Project 08 – Microsoft Entra ID: Multi-Policy Conditional Access

**Author:** Corey Howell  
**Platform:** Microsoft Entra ID  
**License:** Microsoft Entra ID P2  
**Category:** Identity and Access Management (IAM)  
**Completed:** December 2026  
**Validation Method:** Report-only mode and What If simulation

---

## Project Overview

This hands-on IAM project demonstrates how multiple Microsoft Entra ID Conditional Access policies can work together to satisfy organizational security requirements.

The project focuses on securing SharePoint Online access for Warehouse employees through multifactor authentication (MFA), group-based policy assignments, and location-based access restrictions.

Rather than combining all security requirements into a single policy, two separate Conditional Access policies were created to provide distinct security controls and simplify policy management and troubleshooting.

---

## Business Scenario

An organization requires Warehouse employees to access SharePoint Online exclusively from an approved Warehouse network.

Management has established the following security requirements:

- Warehouse employees must satisfy MFA when accessing SharePoint Online.
- Access from outside the approved Warehouse network must be blocked.
- Employees from other departments must not be affected by the Warehouse policies.
- Emergency access administrators must be explicitly excluded to reduce administrative lockout risk.
- Policies must be evaluated before enforcement.

---

## Project Objectives

- Provision test identities in Microsoft Entra ID.
- Assign Microsoft Entra ID P2 licenses.
- Configure group-based access assignments.
- Create an IP-based named location.
- Configure multiple Conditional Access policies.
- Implement MFA and location-based blocking controls.
- Configure emergency access account exclusions.
- Validate saved policy configurations using JSON.
- Perform positive and negative What If simulations.
- Understand policy scope, exclusions, and policy precedence.

---

## 1. Warehouse User Provisioning

Four fictional Warehouse employees were created in the Microsoft Entra ID lab environment.

| Employee | Department | Job Title |
|---|---|---|
| Brandon Miller | Warehouse | Warehouse Associate |
| Ashley Carter | Warehouse | Warehouse Associate |
| Kevin Thompson | Warehouse | Warehouse Associate |
| Rachel Wilson | Warehouse | Warehouse Supervisor |

Microsoft Entra ID P2 licenses were assigned to support Conditional Access testing.

---

## 2. Security Group Configuration

A dedicated security group was created to simplify Conditional Access assignments and support group-based identity management.

| Configuration | Value |
|---|---|
| Group Name | SG-Warehouse-Employees |
| Group Type | Security |
| Membership Type | Assigned |
| Membership Count | 4 |
| Identity Source | Cloud |

Using a security group instead of individual user assignments improves scalability, consistency, and administrative efficiency.

---

## 3. Named Location Configuration

A named location was created to represent the organization's approved Warehouse network.

| Configuration | Value |
|---|---|
| Named Location | NL-Warehouse-Trusted-Network |
| Location Type | IP ranges |
| IP Range | 198.51.100.0/24 |
| Mark as Trusted | Yes |

### IP Address Range

- Beginning: 198.51.100.0
- Ending: 198.51.100.255
- Subnet Mask: 255.255.255.0

The IP range is reserved for documentation and was used exclusively for simulated lab testing.

---

## 4. Conditional Access Policy Architecture

Two independent policies were configured.

| Policy | Security Objective |
|---|---|
| CA-06 | Require MFA for Warehouse employees accessing SharePoint Online |
| CA-07 | Block Warehouse employees accessing SharePoint Online from unauthorized networks |

Separating the policies allows each security requirement to be independently evaluated, maintained, and troubleshot.

---

## 5. CA-06 – Require Multifactor Authentication

**Policy Name:** CA-06-Warehouse-SharePoint-RequireMFA

### Policy Configuration

| Setting | Configuration |
|---|---|
| Included Group | SG-Warehouse-Employees |
| Excluded User | Emergency Access Administrator |
| Target Resource | Office 365 SharePoint Online |
| Network | Not configured – all locations |
| Device Platforms | Not configured |
| Client Apps | All |
| User Risk | Not configured |
| Sign-in Risk | Not configured |
| Grant Control | Require multifactor authentication |
| Session Controls | None |
| Policy State | Report-only |

### Security Rationale

This policy is designed to require MFA regardless of the user's network location, device platform, or client application.

Additional network and device conditions were intentionally removed because they were unnecessary for the policy's primary security objective.

---

## 6. CA-07 – Block Untrusted Locations

**Policy Name:** CA-07-Warehouse-SharePoint-Block-Untrusted-Locations

### Policy Configuration

| Setting | Configuration |
|---|---|
| Included Group | SG-Warehouse-Employees |
| Excluded User | Emergency Access Administrator |
| Target Resource | Office 365 SharePoint Online |
| Network Include | Any network or location |
| Network Exclude | NL-Warehouse-Trusted-Network |
| Device Platforms | Not configured |
| Client Apps | All |
| User Risk | Not configured |
| Sign-in Risk | Not configured |
| Grant Control | Block access |
| Session Controls | None |
| Policy State | Report-only |

### Security Rationale

The policy includes all network locations and explicitly excludes the approved Warehouse network.

When enforced, Warehouse employees attempting to access SharePoint Online from outside the approved network would be blocked.

The Warehouse network exclusion removes the approved location from the scope of this blocking policy. It does not automatically grant access or override other applicable security requirements.

---

## 7. Understanding Include, Exclude, and Grant

One of the most valuable learning experiences during this project was developing a deeper understanding of Conditional Access policy evaluation.

| Component | Purpose |
|---|---|
| Include | Determines what is within the policy scope |
| Exclude | Removes specified assignments from the policy scope |
| Grant | Determines the access control applied when the policy matches |

### Important Policy Evaluation Principles

- An exclusion takes precedence over an inclusion within the same policy.
- Multiple Conditional Access policies can apply to the same sign-in.
- An exclusion from one policy does not override another applicable policy.
- An applicable, enforced blocking policy takes precedence over grant access requirements.
- Successfully satisfying MFA does not override an applicable blocking policy.

---

## 8. Policy Evaluation Workflow

```mermaid
flowchart TD
    A[User requests SharePoint Online access] --> B{Warehouse group member?}
    B -->|No| C[Warehouse policies do not apply]
    B -->|Yes| D{Emergency account excluded?}
    D -->|Yes| E[Warehouse policies do not apply]
    D -->|No| F{Approved Warehouse network?}
    F -->|Yes| G[CA-06 applies: Require MFA]
    F -->|No| H[CA-06 and CA-07 apply]
    H --> I[Access blocked if enforced]
    G --> J{MFA requirement satisfied?}
    J -->|Yes| K[Access subject to other requirements]
    J -->|No| L[Access requirement not satisfied]
```

The diagram illustrates the intended behavior if both policies were enforced. Actual Conditional Access policies are evaluated together rather than as a sequential execution process.

---

## 9. JSON Configuration Validation

The underlying Conditional Access policy JSON was reviewed to verify that the intended configurations were successfully saved.

### CA-06 – MFA Policy

Selected configuration properties:

```json
{
  "state": "enabledForReportingButNotEnforced",
  "conditions": {
    "clientAppTypes": ["all"],
    "platforms": null,
    "locations": null
  }
}
```

This confirms that the policy does not contain unnecessary network or device platform restrictions.

### CA-07 – Location-Based Blocking Policy

Selected configuration properties:

```json
{
  "state": "enabledForReportingButNotEnforced",
  "conditions": {
    "clientAppTypes": ["all"],
    "platforms": null,
    "locations": {
      "includeLocations": ["All"],
      "excludeLocations": ["REDACTED-NAMED-LOCATION-ID"]
    }
  },
  "grantControls": {
    "operator": "OR",
    "builtInControls": ["block"]
  }
}
```

The JSON confirms that all locations are included, the approved named location is excluded, and the configured access control is Block.

Tenant-specific object identifiers have been omitted from these examples.

---

## 10. What If Testing and Validation

The Microsoft Entra ID What If tool was used to evaluate policy applicability under four simulated sign-in scenarios.

Both Warehouse policies remained in Report-only mode throughout testing.

### Test 1 – Approved Warehouse Location

| Setting | Value |
|---|---|
| User | Ashley Carter |
| Department | Warehouse |
| Resource | SharePoint Online |
| IP Address | 198.51.100.10 |
| CA-06 | Applies |
| CA-07 | Does not apply |
| Result | PASS |

The simulated IP address falls within the approved Warehouse network.

If enforced, CA-06 would require MFA, while CA-07 would not block access.

### Test 2 – Unauthorized Network Location

| Setting | Value |
|---|---|
| User | Ashley Carter |
| Department | Warehouse |
| Resource | SharePoint Online |
| IP Address | 198.51.113.10 |
| CA-06 | Applies |
| CA-07 | Applies |
| Result | PASS |

The simulated IP address falls outside the approved Warehouse network.

Both policies appeared in the applicable policy results. If enforced, the blocking policy would take precedence over the MFA requirement.

### Test 3 – Non-Warehouse Employee

| Setting | Value |
|---|---|
| User | Taylor Brooks |
| Department | Finance |
| Resource | SharePoint Online |
| IP Address | 198.51.113.10 |
| CA-06 | Does not apply |
| CA-07 | Does not apply |
| Result | PASS |

Neither Warehouse policy appeared in the applicable policy results.

However, the previously configured Finance Conditional Access policy, CA-03-Finance-SharePoint-MFA-CompliantDevice, appeared as applicable.

This demonstrates how department-specific Conditional Access policies can coexist without unnecessarily affecting other departments.

### Test 4 – Emergency Access Administrator

| Setting | Value |
|---|---|
| User | Emergency Access Administrator |
| Resource | SharePoint Online |
| IP Address | 198.51.113.10 |
| CA-06 | Does not apply |
| CA-07 | Does not apply |
| Result | PASS |

The simulation returned zero applicable policies.

The emergency administrator was outside the Warehouse group scope and was intended to be explicitly excluded from both policies. The simulation confirms non-applicability but does not independently isolate the explicit exclusion as the reason.

---

## 11. Testing Summary

| Test Scenario | CA-06 MFA | CA-07 Block | Result |
|---|---|---|---|
| Approved Warehouse network | Applies | Does not apply | PASS |
| Unauthorized network | Applies | Applies | PASS |
| Finance employee | Does not apply | Does not apply | PASS |
| Emergency administrator | Does not apply | Does not apply | PASS |

**Overall Result: 4 of 4 expected simulation outcomes achieved.**

These results validate simulated policy applicability. They do not represent live MFA challenges, successful SharePoint access, or actual access denial.

---

## 12. Emergency Access and Lockout Prevention

Emergency access account exclusions were incorporated as a precautionary measure to reduce the risk of administrative lockouts.

In an enterprise environment, properly secured emergency access accounts provide a recovery mechanism if Conditional Access policies are misconfigured.

Additional production safeguards should include:

- Multiple independently protected emergency access accounts.
- Phishing-resistant authentication.
- Monitoring and alerting for emergency account usage.
- Periodic emergency access testing.
- Documented recovery procedures.
- Phased policy deployment and rollback planning.

---

## 13. Troubleshooting and Lessons Learned

### Avoiding Unnecessary Conditions

During the initial MFA policy configuration, additional network, client application, and device compliance restrictions were selected.

After reviewing the business requirements, these restrictions were removed to ensure that the policy focused exclusively on requiring MFA.

This reinforced the importance of designing policies around specific security objectives rather than adding unnecessary complexity.

### Understanding Policy Scope

Initially, I associated network inclusion with allowing access and network exclusion with denying access.

Through repetition and testing, I developed a clearer understanding that Include and Exclude determine policy applicability, while Grant determines the access control.

### Recreating the Policy

Recreating the location-based blocking policy provided additional hands-on practice and reinforced my understanding of the configuration process.

### Validating Saved Configurations

Reviewing the underlying JSON provided an additional layer of verification beyond the administrative interface.

One of my key takeaways:

**Do not just verify what you configured. Verify what the system actually saved.**

### Multiple Policy Evaluation

The What If results demonstrated how independent MFA and blocking policies can apply simultaneously to the same simulated sign-in.

This reinforced the importance of evaluating all applicable Conditional Access policies when troubleshooting access issues.

---

## 14. Skills Demonstrated

- Microsoft Entra ID administration
- Identity and Access Management
- User provisioning
- Security group management
- Group-based access control
- Conditional Access policy design
- Multifactor authentication
- Named location configuration
- Location-based access restrictions
- Emergency access safeguards
- JSON configuration analysis
- Policy precedence
- Positive and negative testing
- Security troubleshooting
- Technical documentation

---

## 15. Project Screenshots

The following 28 screenshots provide visual evidence of the lab configuration, policy assignments, JSON validation, and What If simulation results.

### User Provisioning and Security Groups

| Screenshot | Description |
|---|---|
| [01](Screenshots/Project8-01-Warehouse-Associates.png) | Warehouse user accounts |
| [02](Screenshots/Project8-02-User%20properties%20showing%20department%20and%20job%20title.png) | Department and job title properties |
| [03](Screenshots/Project8-03-Entra%20ID%20P2%20license%20assignments.png) | Entra ID P2 license assignments |
| [04](Screenshots/Project8-04-Warehouse-Security-Group.png) | Warehouse security group |
| [05](Screenshots/Project8-05-Warehouse-Group-Members.png) | Security group membership |

### Named Location Configuration

| Screenshot | Description |
|---|---|
| [06](Screenshots/Project8-06-Warehouse-Named-Location.png) | Warehouse named location |
| [07](Screenshots/Project8-07-Warehouse-Trusted-IP-Range.png) | Approved Warehouse IP range |

### CA-06 – Require Multifactor Authentication

| Screenshot | Description |
|---|---|
| [08](Screenshots/Project8-08-MFA-Group-Assignment.png) | Warehouse group assignment |
| [09](Screenshots/Project8-09-MFA-Admin-Exclusion.png) | Emergency administrator exclusion |
| [10](Screenshots/Project8-10-MFA-Target-Resource.png) | SharePoint Online target resource |
| [11](Screenshots/Project8-11-MFA-Grant-Control.png) | Require MFA grant control |
| [12](Screenshots/Project8-12-MFA-Policy-Overview.png) | MFA policy overview |
| [12A](Screenshots/Project8-12A-MFA-JSON-Validation.png) | MFA policy JSON validation |

### CA-07 – Block Untrusted Locations

| Screenshot | Description |
|---|---|
| [13](Screenshots/Project8-13-Block-Group-Assignment.png) | Warehouse group assignment |
| [13A](Screenshots/Project8-13A-Block-Admin-Exclusion.png) | Emergency administrator exclusion |
| [14](Screenshots/Project8-14-Block-Target-Resource.png) | SharePoint Online target resource |
| [15B](Screenshots/Project8-15B-Block-Network-Include.png) | Include all network locations |
| [15C](Screenshots/Project8-15C-Block-Network-Exclude.png) | Exclude approved Warehouse network |
| [15D](Screenshots/Project8-15D-Block-Conditions.png) | Conditional Access conditions |
| [16](Screenshots/Project8-16-Block-Grant-Control.png) | Block access grant control |
| [17](Screenshots/Project8-17-Block-Policy-Overview.png) | Blocking policy overview |
| [17A](Screenshots/Project8-17A-Block-JSON-Validation.png) | Blocking policy JSON validation |

### What If Testing and Validation

| Screenshot | Description |
|---|---|
| [18](Screenshots/Project8-18-WhatIf-Approved-Warehouse-Location.png) | Approved Warehouse location – MFA policy applies |
| [18A](Screenshots/Project8-18A-WhatIf-Warehouse-Location-Exclusion.png) | Warehouse location exclusion |
| [19](Screenshots/Project8-19-WhatIf-Unauthorized-Location.png) | Unauthorized location – both policies apply |
| [20](Screenshots/Project8-20-WhatIf-Non-Warehouse-Employee.png) | Non-Warehouse employee policy evaluation |
| [21](Screenshots/Project8-21-WhatIf-Emergency-Admin-Exclusion.png) | Emergency administrator policy evaluation |

### Final Policy Configuration

| Screenshot | Description |
|---|---|
| [22](Screenshots/Project8-22-Final-Conditional-Access-Overview.png) | Both Conditional Access policies in Report-only mode |

[View all project screenshots](Screenshots/)

---

## 16. Project Conclusion

This project strengthened my practical understanding of Microsoft Entra ID Conditional Access and how multiple security policies can work together to satisfy organizational access requirements.

By combining group-based assignments, MFA, named locations, emergency access safeguards, and structured policy validation, I gained valuable experience designing and troubleshooting identity security controls.

The project also reinforced the importance of understanding policy scope, validating saved configurations, and testing expected outcomes before enforcement.

Both policies remain in Report-only mode. Live enforcement was outside the scope of this project.

---

## About Me

I am a Senior IT Service Desk Specialist with 28 years of IT experience and a CompTIA Security+ certification.

My professional interests include Identity and Access Management, Microsoft Entra ID, identity governance, Conditional Access, Privileged Identity Management, and identity security.

I am continuing to expand my hands-on IAM experience through practical lab projects, technical documentation, and continuous learning as I pursue a dedicated Identity and Access Management role.

**Never stop learning.**
