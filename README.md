# NameCrane CraneMail for MyBill

NameCrane CraneMail server module for MyBill: create, suspend, unsuspend and terminate accounts, change packages, change passwords, report usage and sign in to the control panel, automatically.

This is the official NameCrane CraneMail server module for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Change passwords
- Report disk and bandwidth usage
- Single sign-on into the control panel

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **NameCrane CraneMail** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the NameCrane CraneMail credentials below.

### Per-product settings

| Setting | Type | Required |
| --- | --- | --- |
| CraneMail reseller service | text | No |
| Storage (GB) | number | No |
| Mailboxes | number | No |
| Aliases | number | No |
| Domain aliases | number | No |
| MXFilter spam filtering | select | No |
| Email archiving (years, 0-20) | number | No |
| Archive direction | select | No |
| Online file storage | select | No |
| Online document editing | select | No |
| Password-free webmail login | select | No |
| Admin mailbox name | text | No |

- **CraneMail reseller service** — Needed only when the API key covers more than one CraneMail service.
- **Storage (GB)** — Blank uses the CraneMail plan default.
- **Mailboxes** — 0 = unlimited. Blank uses the plan default.
- **Aliases** — 0 = unlimited. Blank uses the plan default.
- **Domain aliases** — 0 = unlimited. Blank uses the plan default.
- **MXFilter spam filtering** — Blank leaves it off.
- **Email archiving (years, 0-20)** — Blank or 0 turns archiving off.
- **Online file storage** — Blank uses the plan default.
- **Online document editing** — Blank uses the plan default.
- **Password-free webmail login** — Needed for the client area login button. Blank leaves it on. Turn off where privacy rules forbid it.
- **Admin mailbox name** — Primary administrator mailbox created on each domain. Blank uses postmaster.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-namecrane-mail/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
