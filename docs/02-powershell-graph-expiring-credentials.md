# Part 5: PowerShell and Microsoft Graph, report on expiring app secrets

[Back to the lab overview](../README.md)

> **Author:** Rodrigo Arcia Espinoza  
> **Date:** December 22, 2026  
> **Script:** [`Get-ExpiringAppCredentials.ps1`](https://github.com/rodrigoarcia/graph-automation)

---

## Goal

Build a **read-only** script that finds app registration secrets and certificates that are expired or about to expire in my lab tenant.

Why it matters: when an app secret or certificate expires, the integration that uses it stops working, often without warning. A regular report lets an admin rotate credentials before something breaks.

## What I used

| Tool | Details |
|---|---|
| PowerShell | PowerShell 7 (Windows still ships 5.1, so I installed 7 side by side) |
| Microsoft Graph PowerShell SDK | `Microsoft.Graph.Authentication` and `Microsoft.Graph.Applications`, version 2.42.0 |
| Permission | `Application.Read.All`, delegated, read-only |
| Sign-in | Interactive, as the lab admin, in the lab tenant only |

## Steps

### 1. Install PowerShell 7

Windows PowerShell 5.1 is the old version. I installed PowerShell 7 with `winget install --id Microsoft.PowerShell -e` and confirmed the version.

![PowerShell 7 version](../images/21-powershell7-version.png)

### 2. Install the Graph modules

I installed only the two modules I need, for my user only, with no admin rights:

```powershell
Install-Module Microsoft.Graph.Authentication, Microsoft.Graph.Applications -Scope CurrentUser
```

![Graph modules installed](../images/22-graph-modules-installed.png)

### 3. Connect with the least privilege

I pinned the sign-in to the lab tenant with `-TenantId`, so I cannot connect to another tenant by mistake, and asked only for the read-only scope:

```powershell
Connect-MgGraph -TenantId "<lab-tenant>.onmicrosoft.com" -Scopes "Application.Read.All" -NoWelcome
(Get-MgContext).Scopes
```

The result shows `Application.Read.All` plus the standard sign-in scopes (`openid`, `profile`, `email`). Nothing that can change data.

![Connected with read-only scope](../images/23-graph-connect-readonly-scopes.png)

### 4. Create test data

A new lab tenant has no app registrations, so I created three with client secrets that expire on different dates. I did not copy the secret values: the script only needs the expiration dates.

| App | Secret expires |
|---|---|
| `lab-app-expiring-soon` | January 1, 2027 |
| `lab-app-expiring-medium` | February 20, 2027 |
| `lab-app-healthy` | June 30, 2027 |

![App registration overview, IDs hidden](../images/24-app-registration-overview.png)

![Client secret that expires soon, value hidden](../images/25-app-secret-expiring-soon.png)

### 5. Run the script

The script reads every app registration, checks both secrets and certificates, counts the days left in UTC, and gives each credential a status:

| Status | Rule |
|---|---|
| Expired | already expired |
| Critical | 30 days or fewer |
| Warning | 90 days or fewer |
| OK | more than 90 days |

![Script output](../images/26-expiry-script-output.png)

## Results

| App | Days left | Status | Expected? |
|---|---|---|---|
| `lab-app-expiring-soon` | 9 | Critical | Yes |
| `lab-app-expiring-medium` | 59 | Warning | Yes |
| `lab-app-healthy` | 189 | OK | Yes |

The three apps landed in the three different statuses I designed them for.

## Design decisions

- **Read-only scope.** The script cannot change apps, users or policies.
- **No stored credentials.** It signs in interactively. There is no client secret, certificate or token in the code or the repository.
- **Dates, not values.** Graph does not return secret values after creation, and the script does not need them.
- **No identifiers in the report.** No app IDs or tenant IDs, so the output is safe to share.
- **UTC and whole days.** The time of day does not change the result.
- **Secrets and certificates together.** Graph stores secrets in `PasswordCredentials` and certificates in `KeyCredentials`. The script checks both.

## Troubleshooting notes

| Problem | Cause | Fix |
|---|---|---|
| Windows showed "Account added to this device" after the first sign-in | Graph used the Windows account broker (WAM), which saved the lab admin account on the PC | Removed it in Settings, Accounts, Access work or school, and switched Graph to browser sign-in with `Set-MgGraphOption -DisableLoginByWAM $true` |
| `Get-MgApplication` returned nothing | New tenant with no app registrations | Created three test apps |
| The hour differs between rows when Graph shows dates (6 AM and 7 AM) | Dates are shown in local time, and daylight saving time changes the offset | The script compares in UTC |

## What I learned

- How to connect to Microsoft Graph with the minimum permission, and how to check which scopes I actually have.
- The difference between secrets and certificates in an app registration, and why a report must check both.
- Why an expiring credential is an operational risk, not just a security detail.
- I drafted the script with AI assistance. Reading, testing and explaining it myself is the part that matters.

## Next

- Add an option to save the report as a Markdown file.
- Part 6: a Joiner / Mover / Leaver script for the lab tenant.
