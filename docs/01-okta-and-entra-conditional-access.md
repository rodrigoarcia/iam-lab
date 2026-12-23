# Parts 1 to 4: Okta and Microsoft Entra ID Conditional Access

[Back to the lab overview](../README.md)

> **Author:** Rodrigo Arcia Espinoza  
> **Started:** December 15, 2026

---

## Goals

- Practice core IAM tasks with Okta and Entra ID: users, groups, authenticators, policies, SSO, Conditional Access.
- Understand how MFA policies work, and where they are weak (phishable factors).
- Later: automate with PowerShell and Microsoft Graph, run a Joiner/Mover/Leaver lifecycle, and monitor logs in Splunk.

## Environment

| Item | Detail |
|---|---|
| Okta | Okta Integrator Free Plan (cloud, no VM needed). 10 active users (admin included), expires after 90 days of inactivity |
| Microsoft Entra ID | New lab tenant with a 30-day Entra ID P2 trial (Conditional Access needs P1 or P2) |
| Admin accounts | Separate from all test users, in both platforms |
| Test data | Synthetic users only. No real company data |

---

## Part 1: Users and Groups (Okta)

**What I built**

- 3 groups: `IT`, `Finance`, `HR`
- 8 synthetic test users, named after their group so access problems are easy to read:
  - `IT`: `lab.it01`, `lab.it02`
  - `Finance`: `lab.fin01` to `lab.fin03`
  - `HR`: `lab.hr01` to `lab.hr03`
- The admin account is **not** a member of any test group, so a policy cannot lock the admin out.

**Steps**

1. Directory → Groups → Add group (`IT`, `Finance`, `HR`).
2. Directory → People → Add person. Password set by admin, activated immediately.
3. Assigned each user to a group while creating the user.
4. Checked each group under Groups → (group) → People.

**Screenshots**

![Groups and members](../images/01-groups.png)
![People list](../images/02-people.png)

---

## Part 2: MFA Enrollment Policy (Okta)

**What I built**

An **authenticator enrollment policy** called `IT-MFA-Required`, assigned only to the `IT` group:

| Authenticator | Setting |
|---|---|
| Okta Verify | Required |
| Password | Required |
| Passkey (FIDO2 WebAuthn) | Optional (planned for a later phase) |
| Email | Disabled |

A rule, `IT-allow-enroll`, allows enrollment from any network for any app that supports MFA enrollment.

**Steps**

1. Security → Authenticators: confirmed Okta Verify is active.
2. Security → Authenticators → Enrollment → Add a policy.
3. Assigned the policy to `IT` only (never to *Everyone*).
4. Added the rule `IT-allow-enroll` and confirmed the policy is **Active**.

**Screenshots**

![Enrollment policy](../images/03-enrollment-policy.png)

**Observation**

Okta shows a warning that Okta Verify push and password are **phishable**. That means an attacker could trick a user into approving a login. This is the same weakness behind MFA fatigue attacks. Phishing-resistant options, such as passkeys (FIDO2), reduce that risk. I tested this idea on the admin account in Part 4.

---

## Part 3: Authentication Policy and SSO with SAML (Okta)

**What I built**

1. An **authentication policy** called `IT-App-MFA` with two rules:

| Rule | Condition | Result |
|---|---|---|
| `IT-require-MFA` | Group `IT` (excluding `HR` and `Finance`) | Allowed with password + another factor, asked on every sign-in |
| Catch-all | Any other request | **Denied** (deny by default) |

   The "phishing resistant" constraint is off for now, because the test users only have Okta Verify.

2. A **SAML 2.0 test app**, `Lab-SAML-Test`, with placeholder service provider values (`example.com`). It is assigned to the `IT` group only, and uses the `IT-App-MFA` policy.

**Steps**

1. Applications → Create App Integration → SAML 2.0.
2. Set a placeholder Single sign-on URL and Audience URI.
3. Assignments → Assign to Groups → `IT`.
4. Sign On → User authentication → Edit → `IT-App-MFA`.
5. Security → Authentication policies: created `IT-App-MFA`, added the rule `IT-require-MFA`, and changed the catch-all rule to **Denied**.

**Test results**

| Test user | Group | Result |
|---|---|---|
| A Finance user | `Finance` | Did not see the app tile (not assigned). Least privilege worked as designed. |
| An IT user | `IT` | Enrolled Okta Verify, saw the app tile, was asked for password and a one-time code from Okta Verify, then the SAML response was posted to the placeholder URL (the "Example Domain" page). |

**Log evidence**

I exported the System Log and followed the IT user's sign-in. Times are UTC (local time is 7 hours earlier). IP addresses, device names and IDs are left out on purpose.

| Time | Event | What it shows |
|---|---|---|
| 01:29:45 | Group `IT` assigned to `Lab-SAML-Test` | Admin action: only IT members get the app |
| 01:30:13 to 01:30:19 | Protected action challenge, then policy mapping changed from "Any two factors" to `IT-App-MFA` | Okta made the admin re-authenticate before changing an authentication policy |
| 01:32:45 | Sign-on evaluation result: ENROLL (enrollment rule `IT-allow-enroll`) | The IT user had to enroll a factor first |
| 01:33:15 | Okta Verify activated on a new mobile device | Enrollment finished |
| 01:33:34 | Sign-on evaluation: CHALLENGE for `Lab-SAML-Test`, authentication rule `IT-require-MFA` | **My new policy was applied to the app** |
| 01:33:57 | MFA success with Okta Verify (one-time code), then password and Okta Verify verified | Two factors satisfied |
| 01:33:57 | User single sign on to app: SUCCESS | SSO completed in about 23 seconds after the challenge |

**Screenshots**

![SAML app](../images/04-saml-app.png)
![Authentication policy](../images/05-auth-policy.png)
![System Log](../images/06-system-log.png)
![Placeholder service provider page](../images/07-example-domain.png)

---

## Part 4: Entra ID and Conditional Access

**What I built**

A new Entra ID tenant with the P2 trial, 8 synthetic users with P2 licenses, three security groups, and two **Conditional Access (CA)** policies.

| Item | Detail |
|---|---|
| Users | `lab.it01`, `lab.it02`, `lab.fin01` to `lab.fin03`, `lab.hr01` to `lab.hr03` |
| Groups | `IT`, `FINANCE`, `HR` (assigned membership) |
| Security defaults | Turned off, because Conditional Access replaces them (both cannot be used together) |
| `CA01-AllUsers-Require-MFA` | All users, all resources, grant: **Require multifactor authentication** |
| `CA02-Admins-Phishing-Resistant-MFA` | Directory role **Global Administrator**, all resources, grant: **Require authentication strength: Phishing-resistant MFA** |
| Admin sign-in methods | Two passkeys: Windows Hello (device-bound) and a synced phone passkey |

**Steps**

1. Created a new tenant with the Entra ID P2 trial. The personal account could not use the admin center ("consumer users without business presence"), so a cloud admin account in a new tenant was needed.
2. Entra ID → Users → Bulk create: 8 users, then assigned the P2 license (usage location set to United States).
3. Entra ID → Groups: created `IT`, `FINANCE` and `HR`, and added the users.
4. Entra ID → Properties → Manage security defaults → Disabled (reason: using Conditional Access).
5. Conditional Access → New policy `CA01`: all users, all resources, require MFA. Started in **Report-only**, tested, then set to **On**.
6. Registered Microsoft Authenticator for a test user, and two passkeys for the admin account.
7. Created `CA02` for the Global Administrator role with the **Phishing-resistant MFA** authentication strength. Tested in Report-only, then set to **On**.
8. Removed the admin exclusion from `CA01`, once the admin could satisfy MFA with a passkey.

**Test results**

| Test | Policy | Result |
|---|---|---|
| IT user signs in with password only, policy in Report-only | `CA01` | **Report-only: User action required.** MFA would have been required. Nobody was blocked. |
| Same user after the policy is **On** | `CA01` | Forced to register Microsoft Authenticator. Next sign-in log: **Success**, authentication requirement **Multifactor authentication** (before: single-factor). |
| Admin signs in with the Windows Hello passkey, policy in Report-only | `CA02` | **Report-only: Success.** Grant control satisfied by "Phishing-resistant MFA". |
| Admin signs in with the synced phone passkey, both policies On | `CA02` | Backup passkey works, so the admin does not depend on one device. |
| Admin signs in after removing the exclusion from `CA01` | `CA01` and `CA02` | Both policies show **Success** in the sign-in log. |

**Log evidence**

| Time (local) | Event | What it shows |
|---|---|---|
| 8:44 PM and 8:45 PM | IT user: two interrupted sign-ins (password change and "stay signed in"), then **Success** | Authentication requirement: single-factor. No policy enforced yet |
| 9:24 PM | Same user: **Success** | Authentication requirement: **Multifactor authentication**. `CA01` result: Success |
| Later | Admin sign-in, Conditional Access tab | `CA01`: Success, `CA02`: Success |

**Design decisions**

- **MFA for everyone (`CA01`):** it is the baseline in a real organization, so it applies to all users instead of one group.
- **Stronger policy for admins (`CA02`):** a compromised admin account does the most damage, so admins must use phishing-resistant MFA. Microsoft Authenticator push is phishable, so passkeys are the only accepted method for admins.
- **Report-only first:** a new policy can lock people out. Report-only logs what *would* happen, so I could check the result before enforcing.
- **Two passkeys on different devices:** `CA02` only accepts passkeys, so losing one device must not lock out the only admin. In a real tenant I would also keep emergency ("break-glass") accounts excluded from the policies.

**Screenshots**

![Users with P2 licenses](../images/08-entra-users.png)
![Groups](../images/09-entra-groups.png)
![CA01 configuration](../images/10-ca-policy-config.png)
![CA01 report-only result](../images/11-ca-report-only-result.png)
![Sign-in log, before and after MFA](../images/13a-signin-log-before-after-mfa.png)
![CA01 is On](../images/12-ca-policy-on.png)
![CA02 configuration](../images/14-ca02-admin-policy-config.png)
![CA02 applies to Global Administrator only](../images/15-ca02-admin-users.png)
![CA02 report-only success](../images/16-ca02-report-only-success.png)
![CA02 grant satisfied](../images/16b-ca02-grant-satisfied.png)
![Admin passkeys](../images/17-labadmin-security-info-passkeys.png)
![Both policies On](../images/18-ca-policies-both-on.png)
![Both policies Success](../images/20-ca-both-success.png)

**Okta and Entra compared**

| Idea | Okta | Entra ID |
|---|---|---|
| Who gets MFA | Authentication policy rules, by group | Conditional Access policies, by user, group or role |
| Safe testing | Test with a non-admin user | **Report-only** mode plus the sign-in log |
| Phishing-resistant MFA | "Phishing resistant" constraint on a rule | **Authentication strength** in the grant control |
| Where to check results | System Log | Sign-in logs, Conditional Access and Report-only tabs |

---

## Troubleshooting Notes

Things that did not work at first, and what I learned.

| Problem | Cause or finding | Lesson |
|---|---|---|
| Test users could not use a fake email domain (Okta) | The free plan limits usernames to the domain used at sign-up | Use clearly fake, non-personal usernames so no email goes to real mailboxes |
| OIDC test app returned **400 Bad Request** on the authorize URL | No matching error in the System Log, so the request was rejected before Okta processed it. I could not confirm the cause. | Know when to pivot. I switched to SAML to test the same policy, and will revisit OIDC later |
| Sign-in worked but the new policy did not seem to run | The System Log showed the actor was **Okta Dashboard** (its own default rule), not my app | Always check the **actor** and the **rule name** in the log, not just "success" |
| The Finance user saw no app | Usernames did not match the group (`lab.it01` was really in Finance) | Name accounts after their group, and check group membership first when access fails. I renamed all users to match |
| No MFA prompt right after scanning the QR code | Enrolling a factor is not the same as authenticating with it | Enrollment policy and authentication policy do different jobs |
| Entra: **Try / Buy** was greyed out, and the admin center said to switch accounts | A personal Microsoft account cannot use the admin center | Create a separate cloud admin account in a new tenant for lab work |
| Entra: the sign-in list said **Not Applied** for a Report-only policy | The Conditional Access column and tab list only enforced policies | Open the sign-in event and use the separate **Report-only** tab |
| Entra: could not create a policy while security defaults were on | Security defaults and Conditional Access are exclusive | Turn security defaults off first, and replace them with your own policies |

---

## What I Learned So Far

- **Least privilege starts at setup:** keep the admin account separate from test users, and never assign a new policy to *Everyone* before testing it.
- **Deny by default:** the catch-all rule should deny access, so only the groups I name can get in.
- **Plan limits matter:** the Okta free plan allows 10 active users and expires after 90 days of inactivity. The Entra trial lasts 30 days.
- **Enrollment is not authentication:** an enrollment policy decides what users can set up. An authentication policy decides what they must use to sign in.
- **Not all MFA is equal:** push notifications and one-time codes are phishable. Passkeys are phishing-resistant, so the admin policy accepts only passkeys.
- **Read logs for who, what and which rule:** both the Okta System Log and the Entra sign-in logs show the actor, the policy and the factor used.
- **Test before you enforce:** Report-only mode shows the effect of a Conditional Access policy without blocking anyone.
- **Plan for lockout:** an admin policy that accepts only passkeys needs a backup passkey on another device.
- **Sensitive admin changes are protected:** editing an authentication policy made Okta ask the admin to re-authenticate (a "protected action"), and the log recorded both steps.
- **Keep raw logs private:** exported logs contain IP addresses, device models and token identifiers. I publish cleaned summaries and blurred screenshots instead.

## Next Steps

- Part 5: Automation with PowerShell and Microsoft Graph (report on app secrets and certificates that are about to expire)
- Part 6: Joiner, Mover, Leaver lifecycle
- Part 7: Send logs to Splunk and build alerts
- Revisit the Okta OIDC 400 error
