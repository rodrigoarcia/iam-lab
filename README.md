# IAM Home Lab: Okta + Microsoft Entra ID

A hands-on identity and access management lab. I built it to practice the daily work of an identity administrator: single sign-on, MFA, Conditional Access, and the user lifecycle.

> **Note:** All users and data in this lab are fake. Sensitive details in screenshots (domain, tenant and object IDs, IP addresses, emails) are covered with black boxes. No secrets, tenant IDs, or real user data are stored in this repository.

## Architecture

```mermaid
flowchart LR
    U["Test users<br/>IT · Finance · HR"] --> O["Okta<br/>Integrator Free Plan"]
    U --> E["Microsoft Entra ID<br/>Lab tenant (P2 trial)"]
    O -- "SSO (SAML / OIDC)" --> A["Test applications"]
    E -- "Conditional Access + MFA" --> A
    O <-. "Federation / provisioning (planned)" .-> E
```

## Environment

| Component | Details |
|---|---|
| Okta | Integrator Free Plan org |
| Microsoft Entra ID | Separate lab tenant with Entra ID P2 trial (needed for Conditional Access) |
| Admin access | Dedicated lab admin account, separate from daily-use accounts |

## Test users

Users follow a department naming pattern, so access rules are easy to test.

| Department | Users | Used for |
|---|---|---|
| IT | `lab.it01`, `lab.it02` | Admin and helpdesk scenarios |
| Finance | `lab.fin01` – `lab.fin03` | Restricted finance app access |
| HR | `lab.hr01` – `lab.hr03` | HR app access, joiner and leaver tests |

## Progress

- [x] Okta org created
- [x] Entra ID lab tenant with P2 trial and a dedicated admin account
- [x] Test users by department in Okta and Entra ID
- [x] Groups and group-based app assignment (Okta)
- [x] SSO with a SAML 2.0 app (Okta)
- [ ] SSO with an OpenID Connect app (blocked by a 400 error, see [troubleshooting](docs/01-okta-and-entra-conditional-access.md#troubleshooting-notes))
- [x] MFA policies in Okta (enrollment and authentication policies)
- [x] Conditional Access in Entra ID: MFA for all users, phishing-resistant MFA for admins
- [ ] Federation between Okta and Entra ID
- [x] Joiner / mover / leaver scripts with PowerShell and Microsoft Graph (`-WhatIf`, logging, audit log check)
- [x] Automation with PowerShell and Microsoft Graph: read-only report on expiring app secrets and certificates
- [ ] Log monitoring with Splunk

## Write-ups

Each part of the lab has its own page in [`docs/`](docs/) with the goal, steps, screenshots, results, and lessons learned.

| # | Topic | Status |
|---|---|---|
| 01 | [Okta users, groups, MFA and SAML SSO, plus Entra ID Conditional Access](docs/01-okta-and-entra-conditional-access.md) | Done |
| 02 | [PowerShell and Microsoft Graph: report on expiring app secrets](docs/02-powershell-graph-expiring-credentials.md) | Done (script in [graph-automation](https://github.com/rodrigoarcia/graph-automation)) |
| 03 | [PowerShell and Microsoft Graph: Joiner, Mover and Leaver scripts](docs/03-powershell-graph-joiner-mover-leaver.md) | Done (scripts in [graph-automation](https://github.com/rodrigoarcia/graph-automation)) |

## Security practices

- Dedicated admin account with MFA; daily accounts have no admin rights
- Least privilege: users get access through groups, not one by one
- No secrets in the repository (see [`.gitignore`](.gitignore))
- Tenant IDs, domains, and emails are covered in every screenshot
- Scripts that change data run only as the lab admin, support `-WhatIf`, and write a log

## Skills shown

SSO (SAML 2.0) · MFA · Conditional Access · Authentication strengths and passkeys · Group-based access (RBAC) · User lifecycle (Joiner, Mover, Leaver) · PowerShell and Microsoft Graph · Audit log analysis · Technical documentation

## Cost

Built only with free plans and trials.
