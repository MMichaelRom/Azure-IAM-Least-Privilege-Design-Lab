# Azure IAM & Least-Privilege Design Lab

## Project Overview

Designed and implemented an Identity and Access Management
(IAM) environment in Microsoft Azure to enforce the
Principle of Least Privilege.

This personal homelab simulates a corporate environment
with IT, Finance, and Marketing departments helping to
ensure employees only receive permissions necessary
for their job responsibilities.

## Technologies Used

- Microsoft Azure
- Microsoft Entra ID
- Azure Role-Based Access Control (RBAC)
- Azure Resource Manager
- Security Groups
- Identity and Access Management (IAM)

## Project Objectives

- Implement the Principle of Least Privilege.
- Centralize user access management through security groups.
- Enforce departmental access restrictions.
- Validate authorization and access controls.
- Simulate employee offboarding and access revocation.

## RBAC Permission Matrix

| Department | Azure Role | Resource Scope |
|---|---|---|
| IT | Virtual Machine Contributor | rg-it |
| Finance | Reader | rg-finance |
| Marketing | Reader | rg-marketing |

## Project Implementation

### 1. User Provisioning

Created test user accounts in Microsoft Entra ID
representing employees across three departments.

<img width="1278" height="500" alt="png1" src="https://github.com/user-attachments/assets/949619bf-d4e1-49d6-a10b-5b8afb631fab" />

### 2. Security Group Configuration

Created departmental security groups and assigned
employees to their respective groups to centralize
permission management.

<img width="1268" height="583" alt="png2" src="https://github.com/user-attachments/assets/ad4b698e-4556-4696-ae6e-2fd8f123a907" />

### 3. Azure Resource Groups

Created three separate Azure resource groups to establish
department-level resource isolation.

<img width="1278" height="457" alt="png4" src="https://github.com/user-attachments/assets/b984fbde-385a-4247-9b1e-c3bc09a57a5f" />

### 4. Role-Based Access Control

Configured Azure RBAC permissions at the resource group
level rather than granting subscription-wide privileges.

<img width="1278" height="575" alt="png5" src="https://github.com/user-attachments/assets/266b7038-0b77-452c-8f5b-9375f45902a6" />

### 5. Access Validation

Signed in using a non-administrative Finance account
to validate departmental access restrictions.

The Finance account could only view its assigned
resource group.

<img width="1280" height="527" alt="png6" src="https://github.com/user-attachments/assets/eae47011-610b-4608-8e94-94d21d398e53" />

### 6. Unauthorized Modification Testing

Attempted to modify resource group tags using the
Finance account.

Azure returned an AuthorizationFailed error,
demonstrating that the Reader role successfully
prevented unauthorized modifications.

<img width="1271" height="664" alt="png7" src="https://github.com/user-attachments/assets/d486bb35-e7b8-4d9c-859c-c87111b6f1fb" />

### 7. Employee Offboarding

Simulated employee offboarding by removing the Finance
Employee from the departmental security group to
revoke inherited access.

<img width="1272" height="667" alt="png8" src="https://github.com/user-attachments/assets/a59a32cc-1dc9-413b-9b3a-131ebb795fa1" />

## Security Test Results

| Test | Result |
|---|---|
| Finance resource group visibility | Passed |
| IT resources hidden from Finance | Passed |
| Marketing resources hidden from Finance | Passed |
| Unauthorized tag modification | Denied as expected |

## Skills Demonstrated

- Cloud Identity and Access Management
- Microsoft Entra ID Administration
- Role-Based Access Control
- Least-Privilege Security Design
- Resource Group-Level Authorization
- Security Control Validation
- Identity Lifecycle Management

## Lessons Learned

This project empowered my understanding of cloud
identity management, security groups, permission
inheritance, and resource-level authorization.

It also demonstrated how least-privilege access
controls can reduce unauthorized access and support
secure employee onboarding and offboarding.
