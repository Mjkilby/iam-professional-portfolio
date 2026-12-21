# Project 01: Active Directory Identity & Access Management

**Portfolio:** Enterprise IAM Engineering | **Author:** Mason Kilby  
**Status:** Planned / rebuilding lab. Implementation and outcomes will be updated after validation.

## 1. Project Overview

This project designs and documents an Active Directory Domain Services (AD DS) environment for a fictional organization, **Kiltech Solutions**. The lab focuses on centralized identity administration, organizational units (OUs), security groups, role-based access control (RBAC), and repeatable user-management operations. The proposed design will be implemented and tested in a new lab environment.

## 2. Business Scenario

Kiltech Solutions is a fictional organization with approximately **150 simulated employees** across Information Technology, Human Resources, Finance, Sales, and Operations. The organization needs a centralized way to provision accounts, organize directory objects, delegate appropriate access, and remove access when employees change roles or leave. The employee count is scenario context, not a claim that 150 accounts have been provisioned.

**Business requirements:**
- Maintain centralized identities and authentication.
- Separate directory administration by department where appropriate.
- Assign resource permissions to security groups rather than directly to individual users.
- Apply least-privilege access and document administrative responsibilities.
- Support repeatable onboarding, transfers, and offboarding.
- Capture evidence of configuration and tests for an auditable portfolio.

## 3. Project Objectives

- [ ] Deploy a Windows Server domain controller with AD DS and DNS.
- [ ] Create a lab forest/domain and verify domain health.
- [ ] Create departmental OUs and an administrative OU structure.
- [ ] Create sample users with realistic, fictional attributes.
- [ ] Create role-based security groups and document group membership rules.
- [ ] Join a Windows 11 Pro workstation to the domain, if the lab networking and edition support the planned configuration.
- [ ] Apply and test scoped Group Policy settings.
- [ ] Automate selected user and group tasks with PowerShell.
- [ ] Validate authentication, authorization, account disablement, and group-based resource access.
- [ ] Publish sanitized screenshots and testing evidence.

## 4. Technologies Used

| Technology | Intended role | Current status |
| --- | --- | --- |
| Windows Server / AD DS | Domain controller and directory | To be redeployed |
| DNS | Domain name resolution | Planned |
| Windows 11 Pro VM in UTM | Administrative/test workstation | Available; domain join not yet tested |
| PowerShell + ActiveDirectory module | Identity administration and automation | Planned |
| Group Policy Management | Configuration and policy management | Planned |
| Azure | Optional lab hosting, subject to account/subscription availability | Previous lab no longer in use |
| Microsoft Entra ID | Possible future cloud/hybrid extension | Separate future project |
| Ubuntu Server VM | Available for later IAM projects, not required for this AD DS phase | Running |
| GitHub | Documentation and evidence | Account available |

> **Deployment decision pending:** This README describes a logical AD DS architecture. Actual hosting (Azure VM or another compatible environment), domain name, addressing, and connectivity will be documented after selection. Do not assume a Windows Server VM can run in the current ARM-based UTM setup without confirming compatibility.

## 5. Proposed Architecture Diagram

```mermaid
flowchart TB
    Admin[Administrator / PowerShell]
    Client[Windows 11 Pro Test Workstation]
    DC[Windows Server Domain Controller\nAD DS + DNS]
    OU[Organizational Units\nIT / HR / Finance / Sales / Operations]
    Groups[Role-Based Security Groups]
    Resource[Lab File Share / Protected Resource]
    Admin -->|Manage directory| DC
    Client -->|DNS and domain authentication| DC
    DC --> OU
    OU -->|Contain user and computer objects| Groups
    Groups -->|Assigned permissions| Resource
    Client -->|Request authorized access| Resource
```

**Diagram note:** This is a conceptual design, not an as-built network diagram. OU containers and group memberships are distinct AD constructs; the diagram summarizes their administrative relationship rather than implying that groups must be nested inside OUs.

## 6. Architecture Components

| Component | Purpose |
| --- | --- |
| AD DS forest/domain | Logical security and identity boundary for the lab |
| Domain controller | Stores directory objects and handles domain authentication |
| DNS | Supports discovery of domain services |
| Organizational units | Organize objects and scope administration/Group Policy |
| User accounts | Represent fictional employees and administrators |
| Security groups | Aggregate identities for access assignment |
| Group Policy Objects | Apply scoped Windows configuration controls |
| Test workstation | Verify domain sign-in and applied access policies |
| Protected test resource | Demonstrate authorization based on group membership |

## 7. User Management

### Planned OU structure

```text
Kiltech Lab Domain
├── OU=Departments
│   ├── OU=IT
│   ├── OU=HR
│   ├── OU=Finance
│   ├── OU=Sales
│   └── OU=Operations
├── OU=Workstations
├── OU=ServiceAccounts
└── OU=Administration
```

### Identity lifecycle test cases

| Scenario | Planned action | Expected validation |
| --- | --- | --- |
| Joiner | Create fictional employee with department and title | User appears in correct OU and required groups |
| Mover | Transfer employee from Sales to Finance | Old access removed and new approved access assigned |
| Leaver | Disable user and remove unnecessary memberships | Account cannot authenticate and resource access is revoked |
| Password reset | Reset test user's password | Sign-in works with new credential according to policy |

No real employee records or passwords will be committed to this repository.

## 8. Group-Based Access Control

**Proposed model:** Assign users to role groups, then assign those groups access to resources. This is a simplified RBAC design; a future iteration may use the AD **AGDLP** pattern (Accounts → Global groups → Domain Local groups → Permissions).

| Security group | Intended members | Example resource entitlement |
| --- | --- | --- |
| `GG_IT_Staff` | IT personnel | IT team share |
| `GG_HR_Staff` | HR personnel | HR share |
| `GG_Finance_Staff` | Finance personnel | Finance share |
| `GG_Sales_Staff` | Sales personnel | Sales share |
| `GG_Operations_Staff` | Operations personnel | Operations share |

**Control principles:** least privilege, group-based authorization, separation of privileged accounts, documented approval for access changes, and periodic membership review.

**Validation plan:** For each protected resource, test an authorized user and an unauthorized user. Record expected versus observed access without exposing credentials or sensitive identifiers.

## 9. Project Outcomes

### Intended outcomes (not yet verified)

- Centralized administration of fictional user and group identities.
- Consistent departmental OU and security group structure.
- Demonstrated group-based access to a protected test resource.
- Repeatable PowerShell-based identity operations.
- Evidence of successful and denied access tests.
- Reusable technical documentation suitable for GitHub and interviews.

### Validation results

| Test | Expected result | Actual result | Status |
| --- | --- | --- | --- |
| Domain controller health | AD DS/DNS operational | Not tested | Pending |
| Domain workstation join | Workstation joins domain | Not tested | Pending |
| User provisioning | User and attributes created | Not tested | Pending |
| Group membership | Correct role group assigned | Not tested | Pending |
| Authorized resource access | Access granted | Not tested | Pending |
| Unauthorized resource access | Access denied | Not tested | Pending |
| User disablement | Authentication blocked | Not tested | Pending |

## 10. Screenshots and Evidence

Add **real, sanitized lab screenshots** after completing each milestone. Recommended paths:

| Evidence | File path | Status |
| --- | --- | --- |
| Server roles / AD DS installation | `screenshots/01-ad-ds-role.png` | Pending |
| Domain and OU hierarchy | `screenshots/02-ou-structure.png` | Pending |
| Fictional user properties | `screenshots/03-user-account.png` | Pending |
| Security group membership | `screenshots/04-security-groups.png` | Pending |
| Group Policy configuration | `screenshots/05-group-policy.png` | Pending |
| PowerShell automation output | `screenshots/06-powershell-results.png` | Pending |
| Access allowed / denied tests | `screenshots/07-access-validation.png` | Pending |

> Screenshots are intentionally not embedded yet: no evidence should be represented as completed before the lab has been rebuilt and tested. Before publishing, remove credentials, tokens, public IPs if sensitive, tenant identifiers, and personal data.

## 11. Next Steps

1. Select a supported Windows Server hosting option and document costs/prerequisites.
2. Deploy AD DS and DNS; capture baseline evidence.
3. Create the OU/group structure and sample identities.
4. Test permissions and lifecycle scenarios.
5. Add PowerShell scripts, actual results, and screenshots.
6. Update the project status to **Completed** only after verification.

## References

- [Microsoft Learn: Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Microsoft Learn: Understanding the AD logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [GitHub Docs: Creating Mermaid diagrams](https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)

---

**Portfolio owner:** Mason Kilby  
**Project classification:** Personal learning lab using fictional organizational data.
