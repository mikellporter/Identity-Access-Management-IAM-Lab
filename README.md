# Identity & Access Management (IAM) Lab: Automated RBAC & Joiner Provisioning in Microsoft Entra ID

## 📋 Project Overview
This lab simulates an enterprise Identity and Access Management (IAM) environment for a 25-user organization spanning 6 departments (**Finance, Sales, HR, Marketing, IT, and Logistics**). 

Instead of manually assigning licenses and application permissions to individual employees, this project implements **Attribute-Based Access Control (ABAC)** and **Role-Based Access Control (RBAC)** in **Microsoft Entra ID** and **SharePoint Online**. User onboarding ("Joiner" provisioning), software licensing, and departmental file access are driven automatically by user attributes.

---

## 🛠️ Tech Stack & Licensing
* **Identity Provider:** Microsoft Entra ID (P1 / P2)
* **Target Applications ("Tools"):** SharePoint Online (Private Team Sites)
* **Licensing Model:** Microsoft 365 Business Premium (Group-Based Licensing)
* **Provisioning Method:** Bulk CSV User Import + Dynamic Security Group Rules

---

## 🏗️ Architecture & Workflow
```text
[Bulk CSV Import (25 Users)] 
       │  (Department Attribute: Finance, Sales, HR, Marketing, IT, Logistics)
       ▼
[Entra ID Dynamic Security Groups]
       ├──► [Group-Based Licensing] ──► Assigns M365 Business Premium (SharePoint Online)
       └──► [SharePoint Site Permissions] ──► Grants/Denies access to Departmental Sites
```

---

## ⚙️ Implementation Steps

### 1. Dynamic Security Groups (Automated Sorting)
Created 6 dynamic security groups in Microsoft Entra ID (`SG-Finance`, `SG-Sales`, `SG-HR`, `SG-Marketing`, `SG-IT`, `SG-Logistics`) configured to evaluate the `department` attribute automatically:
```text
(user.department -eq "Finance") (user.department -eq "Sales") (user.department -eq "HR")

```

### 2. Group-Based Licensing (Automated Entitlements)
Assigned **Microsoft 365 Business Premium** licenses directly to all six dynamic security groups in the Microsoft 365 admin center. When a user matches a department rule, SharePoint Online and core M365 services are provisioned automatically without manual admin intervention.

### 3. SharePoint Online Target Applications (Least-Privilege RBAC)
* Provisioned isolated **Private** SharePoint sites for **Finance** and **Sales** containing departmental test files (`Q1-Budget-Forecast.xlsx` and `Enterprise-Pipeline-Tracker.xlsx`).
* Nested `SG-Finance` into **Finance Members** and `SG-Sales` into **Sales Members**, enforcing strict least-privilege boundaries.

### 4. Bulk "Joiner" Onboarding
Imported 25 simulated employee accounts via Entra ID **Bulk Create** (`.csv`) with populated `Department` and `UsageLocation` attributes, triggering automatic group assignment and license inheritance.

---

## 📸 Proof of Work & Verification

### 1. Dynamic Membership Rule Configuration
*Automated group membership rule evaluating the user's `department` attribute.*
![Dynamic Membership Rule](images/01-dynamic-rule.png)

### 2. Group-Based License Assignment
*Microsoft 365 Business Premium licenses assigned at the group level across all six departments.*
![Group-Based Licensing](images/02-group-licensing.png)

### 3. SharePoint Least-Privilege Permissions
*Entra ID security group nested directly into the SharePoint site's Members permissions group.*
![SharePoint Permissions](images/03-sharepoint-permissions.png)

### 4. End-to-End Verification: Authorized Access (Allowed)
*InPrivate session signed in as a Finance user successfully accessing the Finance SharePoint site and test document.*
![Authorized Access](images/04-finance-access-allowed.png)

### 5. End-to-End Verification: Cross-Department Isolation (Blocked)
*Same Finance user attempting to navigate to the Sales SharePoint URL and receiving an Access Denied prompt, validating RBAC isolation.*
![Unauthorized Access Blocked](images/05-sales-access-denied.png)

---

## 🚀 Next Lab Phases (In Progress)
* [ ] **Mover Workflow:** Simulate a departmental transfer (Finance → Sales) and verify automated revocation/re-provisioning.
* [ ] **Access Reviews:** Configure an Entra ID Access Review requiring periodic manager certification for Finance site access.
* [ ] **Leaver Offboarding:** Automate account disablement and license reclamation upon employee termination.
