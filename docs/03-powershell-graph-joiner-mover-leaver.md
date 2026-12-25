# Part 6: Joiner, Mover and Leaver with PowerShell and Microsoft Graph

[Back to the lab overview](../README.md)

> **Author:** Rodrigo Arcia Espinoza  
> **Date:** December 23, 2026  
> **Scripts:** [`New-LabUser.ps1`](https://github.com/rodrigoarcia/graph-automation/blob/main/New-LabUser.ps1), [`Move-LabUser.ps1`](https://github.com/rodrigoarcia/graph-automation/blob/main/Move-LabUser.ps1), [`Disable-LabUser.ps1`](https://github.com/rodrigoarcia/graph-automation/blob/main/Disable-LabUser.ps1)

---

## Goal

Build three scripts that cover the identity lifecycle of a user in my lab tenant, and prove with tests and the audit log that each one does what it says:

| Stage | Script | What it does |
|---|---|---|
| **Joiner** | `New-LabUser.ps1` | Creates a user and adds the user to the department group |
| **Mover** | `Move-LabUser.ps1` | Changes the department and fixes the group membership |
| **Leaver** | `Disable-LabUser.ps1` | Turns off the access without deleting the user |

## Why it matters

Joiner, Mover and Leaver (JML) is the standard way to talk about the identity lifecycle.

- **Joiner:** a new person needs the right access on day one, and no more.
- **Mover:** a person changes role. This is the risky one. If the old access is not removed, the person collects permissions over time. This is called *privilege creep*.
- **Leaver:** a person leaves. Access must stop quickly, and the company still needs to know what the person had.

Done by hand in the portal, these steps are slow and easy to forget. A script makes them the same every time, lets me test first with `-WhatIf`, and leaves a log.

## What I used

| Tool | Details |
|---|---|
| PowerShell | PowerShell 7 |
| Microsoft Graph PowerShell SDK | Version 2.42.0 |
| Permissions (delegated) | `User.ReadWrite.All`, `GroupMember.ReadWrite.All`, `Group.Read.All`, and `User-PasswordProfile.ReadWrite.All` (only the Leaver needs this one) |
| Sign-in | Interactive, as the lab admin, in the lab tenant only |

## Safety rules in every script

- **Lab only.** Each script stops unless the signed-in account is the lab admin. The Mover and the Leaver also accept only user names that start with `lab.`.
- **`-WhatIf` first.** Every script can show what it would do without changing anything.
- **A log for every action.** One line per step, saved in a `logs` folder that git ignores. The log is still written when I use `-WhatIf`.
- **Checks before changes.** The scripts check that the permissions are there. The Joiner and the Mover also check that each group name matches exactly one group.
- **No domain in the code.** The domain is read from the signed-in account, so the repository never contains it.
- **Passwords stay in memory.** A random password is generated for the Joiner and the Leaver. It is never printed and never saved.
- **Nothing is deleted.** The Leaver turns access off. Deleting is a separate decision for whoever owns the retention rules.

## Steps

### 1. Ask for write permissions

Part 5 was read-only. This part changes data, so I connected again with the scopes I need and nothing else. `Application.Read.All` is still in the list from Part 5.

```powershell
Set-MgGraphOption -DisableLoginByWAM $true
Connect-MgGraph -TenantId "<lab-tenant>.onmicrosoft.com" `
    -Scopes "User.ReadWrite.All","GroupMember.ReadWrite.All","Group.Read.All" -NoWelcome
(Get-MgContext).Scopes
```

![Scopes of the new connection](../images/27-graph-write-scopes.png)

### 2. Prepare the data

The Mover has to know a user's *current* department, so the `Department` field must be filled. In my tenant it was empty for every user.

I looked at the users and the groups in the portal first (the groups are named `IT`, `HR` and `FINANCE`):

![Entra users before the change](../images/28-entra-users-before-department.png)

![Entra groups](../images/29-entra-groups-list.png)

Then I confirmed the empty field in PowerShell. One thing I learned: when `Get-MgUser` uses `-Filter`, it only returns `Department` and `AccountEnabled` if I ask for them with `-Property`.

![Department is empty](../images/30-get-mguser-department-empty.png)

I set one user first to test the command, then the other seven with a table of names and departments:

![Update one user](../images/31-update-mguser-single-department.png)

![Update the rest in bulk](../images/32-update-department-bulk.png)

Last check before writing the scripts: who is in each group today?

![Group membership before the scripts](../images/33-group-membership-check.png)

### 3. Joiner: `New-LabUser.ps1`

The script builds the sign-in name from the first and last name (`lab.<first>.<last>`), finds the group that matches the department, skips if the user already exists, creates the user with a random password that must be changed at first sign-in, and adds the user to the group.

First I ran it with `-WhatIf`. It printed what it would do, and nothing changed:

```powershell
.\New-LabUser.ps1 -FirstName Ana -LastName Test -Department IT -WhatIf
```

![Joiner with WhatIf](../images/34-joiner-whatif.png)

Then the real run. I did not pass any parameters, so PowerShell asked for them, because they are mandatory:

![Joiner creates the user](../images/35-joiner-created.png)

Checking the result, there are now three users in the `IT` department, all enabled:

![IT users after the Joiner](../images/36-joiner-verify-it-users.png)

The log has three lines. The first is an earlier test user that I created and deleted on purpose (see step 4). The second is the `-WhatIf` run. The third is the real user.

![Joiner log](../images/37-joiner-log.png)

In the Entra audit log, the `Add user` event shows who did it. The actor is the app **Microsoft Graph Command Line Tools**, and the user agent shows `PowerShell/7.6.11`. That is how an admin can tell a script from a person in the portal.

![Audit log: Add user, activity](../images/38-audit-add-user-activity.png)

![Audit log: Add user, modified properties](../images/39-audit-add-user-properties.png)

### 4. Where does an admin see a deletion?

I wanted to know what a deleted user looks like in the logs, so I deleted my first test user in the portal. The `Delete user` event shows my admin account as the actor, with a browser user agent. The property **Is Hard Deleted** is `False`.

![Audit log: Delete user, activity](../images/40-audit-delete-user-activity.png)

![Audit log: Delete user, modified properties](../images/41-audit-delete-user-properties.png)

That means a deleted user is not gone. It stays in **Deleted users** for 30 days and can be restored. This is the reason the Leaver script **disables** the user and never deletes.

![Deleted users list](../images/42-entra-deleted-users.png)

### 5. Mover: `Move-LabUser.ps1`

The script reads the user's current department, finds the old and the new group, and then does three things **in this order**:

1. Update the `Department` field.
2. Add the user to the **new** group.
3. Remove the user from the **old** group.

The order is on purpose. If something fails in the middle, the user has too much access for a moment instead of no access. If the removal from the old group fails, the script says `PARTIAL` and prints an error, because the user would keep old access.

```powershell
.\Move-LabUser.ps1 -UserName lab.ana.test -NewDepartment HR -WhatIf
```

![Mover with WhatIf](../images/43-mover-whatif.png)

```powershell
.\Move-LabUser.ps1 -UserName lab.ana.test -NewDepartment HR
```

![Mover moves the user](../images/44-mover-moved.png)

The group check confirms it: Ana is in `HR` and no longer in `IT`.

![Groups after the Mover](../images/45-group-membership-after-mover.png)

### 6. Leaver: `Disable-LabUser.ps1`

This is the script I thought about the most.

**Design from real help desk work.** When someone leaves a company, a manager sometimes needs access to the leaver's laptop or mailbox for a while. In that case the manager signs a form that says what is needed, and the technician acts on that form. So the script does not just switch everything off. It asks for a mandatory `-Ticket` (the reference of the signed request), saves it in the log, and shows a warning before it changes anything:

| What the signed request says | What I do |
|---|---|
| Laptop or account access | Run the script with `-KeepAccountEnabled`. The random password still kills the old password, and the technician sets a temporary one by hand |
| Mailbox only | Give delegated access in Exchange first (outside this script), then run the script normally |
| Nothing | Run the script normally |

The script also writes a `BEFORE` line to the log with the ticket, whether the account was enabled, and the groups the user had. The script cannot put the groups back, but the information is not lost.

**Steps, in this order:** disable the account, reset the password to a random value, revoke the sign-in sessions (so tokens that already exist stop working), and remove the user from the groups.

After the warning, the script asks me to type `YES` (case-sensitive). It skips the question with `-WhatIf`, and with `-Force` for automation.

```powershell
.\Disable-LabUser.ps1 -UserName lab.ana.test -Ticket LAB-0001 -WhatIf
```

![Leaver with WhatIf: warning, BEFORE line and plan](../images/46-leaver-whatif.png)

**The first real run failed, and that was useful.** The account was disabled, the sessions were revoked and the group was removed, but the password reset was denied. The script did not hide it: it logged `PROBLEM`, finished with `PARTIAL`, and wrote an error.

![First real run: password reset denied](../images/47-leaver-partial-password.png)

Microsoft's documentation lists `User.ReadWrite.All` for this call, but in my tenant it returned `Authorization_RequestDenied`. It worked after I added the scope `User-PasswordProfile.ReadWrite.All`. I also added that scope to the script's permission check, and removed an "already disabled, skip" shortcut, so a second run can finish the steps that failed the first time.

I reconnected with the four scopes and ran the script again. Every step worked. The `BEFORE` line now shows `enabled=False` and no groups, because the first run had already done that part.

![Second run: leaver completed](../images/48-leaver-completed.png)

Final state: Ana is in the `HR` department with `AccountEnabled` set to `False`, she is not in any group, and the other groups did not change.

![Final state after the Leaver](../images/49-leaver-final-state.png)

### 7. Reading the audit log

With the category filter set to **All**, the whole exercise is in one list:

![Audit log, all categories](../images/50-audit-all-categories.png)

| What my script did | Events in the audit log |
|---|---|
| Joiner | `Add user`, `Update PasswordProfile`, `Add member to group` |
| Mover | `Update user`, `Add member to group`, `Remove member from group` (in that order) |
| Leaver | `Disable account`, `Update user`, `Reset user password`, `Update StsRefreshTokenValidFrom Timestamp` (the session revoke), `Remove member from group` |
| Giving the permissions | `Consent to application`, `Add delegated permission grant` |

One note about the filter: when I opened the audit log from the Users page, it was locked to the `UserManagement` category, so the group changes were hidden. The global audit log page lets me use `All`.

**Two events I did not expect.** Two `Add service principal` events appeared. Both are Microsoft's own apps registering themselves in my tenant, not something I created:

![Add service principal: Microsoft Substrate Management](../images/51-audit-add-service-principal-substrate.png)

![Add service principal: People Profile Event Proxy](../images/52-audit-add-service-principal-people.png)

I do not know exactly what triggered them. They appeared right after my first changes, so my guess is that Microsoft registers its internal services the first time an action needs them. What matters is the routine I used to check an unknown event: **who started it** (the actor), **what changed** (modified properties), and **is it a Microsoft app or one that somebody else registered**. The last case would be an alert.

## Results

| Test | Expected | Result |
|---|---|---|
| Joiner with `-WhatIf` | Nothing changes, one log line | As expected |
| Joiner, real run | User created in `IT`, added to the group | As expected |
| Mover, `IT` to `HR` | New group first, then old group removed | As expected, confirmed in the audit order |
| Leaver, first run | All four steps | Three worked, password reset was denied, script reported `PARTIAL` |
| Leaver, second run | All four steps | As expected, after adding one scope |

## Known limits

- **Saved MFA methods are not removed.** The Leaver resets the password and revokes sessions, but it does not delete the user's registered MFA methods. That needs another module and the scope `UserAuthenticationMethod.ReadWrite.All`. It is my next improvement.
- **Only the directory.** The scripts do not touch the mailbox (Exchange), licenses, devices or manager notifications.
- **Dynamic groups are not changed.** Their membership is rule based, so the script only logs a note.
- **Small tests.** I tested each script on test users in my lab. This is a learning project, not a production tool.
- **Interactive sign-in only.** There is no unattended mode and no stored credential.

## Troubleshooting notes

| Problem | Cause | Fix |
|---|---|---|
| `ParserError` in the Leaver: `"PARTIAL  $upn: ..."` | PowerShell reads `$upn:` as a variable with a drive name | Write `${upn}:` |
| `Department` and `AccountEnabled` looked empty | `Get-MgUser` returns only a few properties by default | Add `-Property DisplayName,Department,AccountEnabled` |
| Password reset denied with `User.ReadWrite.All` | In my tenant the call needed a specific scope | Added `User-PasswordProfile.ReadWrite.All` |
| Adding a user to a group right after creating the user can fail | The new user is not visible yet | The Joiner retries up to five times, 3 seconds apart |

## What I learned

- The Mover is the stage where mistakes hide. The order of the steps matters more than the steps themselves.
- `-WhatIf` and a log turn a script from something scary into something I can test and explain.
- A script that fails loudly and says `PARTIAL` is better than one that reports success. The failed password reset showed me why.
- Soft delete, disable and delete are three different things, and the audit log shows the difference.
- The audit log tells me *who* did something and *how* (script or portal), which is the first question in an investigation.
- I drafted the scripts with AI assistance. Reading them, testing them and explaining every step is the part that matters.

## Next

- Remove saved MFA methods in the Leaver (list them read-only first).
- Part 7: send the logs to Splunk and build searches for these events.
