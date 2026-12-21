# IAM Home Lab: Okta + Microsoft Entra ID

A hands-on identity and access management lab. I built it to practice the daily work of an identity administrator: single sign-on, MFA, Conditional Access, and the user lifecycle.

> **Note:** All users and data in this lab are fake. Screenshots are blurred. No secrets, tenant IDs, or real user data are stored in this repository.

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
- [ ] Groups and group-based app assignment
- [ ] SSO with a SAML 2.0 app
- [ ] SSO with an OpenID Connect app
- [ ] MFA policies in Okta and Entra ID
- [ ] Conditional Access policies (require MFA, block legacy authentication, location-based rules)
- [ ] Federation between Okta and Entra ID
- [ ] Joiner / mover / leaver workflow
- [ ] Automation with PowerShell and Microsoft Graph (see [graph-automation](https://github.com/USERNAME/graph-automation))

## Write-ups

Each part of the lab has its own page in [`docs/`](docs/) with the goal, steps, screenshots, results, and lessons learned.

| # | Topic | Status |
|---|---|---|
| 01 | Lab setup: Okta org and Entra ID tenant | In progress |

## Security practices

- Dedicated admin account with MFA; daily accounts have no admin rights
- Least privilege: users get access through groups, not one by one
- No secrets in the repository (see [`.gitignore`](.gitignore))
- Tenant IDs, domains, and emails are blurred in every screenshot

## Skills shown

SSO (SAML 2.0, OIDC) · MFA · Conditional Access · Group-based access (RBAC) · Identity lifecycle · Technical documentation

## Cost

Built only with free plans and trials.
