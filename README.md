# deGDID

Shop copy hosted by [CCPC Repair](https://ccpcrepair.com/degdid.html) in Tahlequah, Oklahoma.

This is a defensive Windows tool for an unmanaged PC with one local profile. Protect blocks the Microsoft device-ID mint path, wipes the local copies, and checks that the ID stayed gone. It refuses domain, Entra, MDM, and multi-profile machines. It is not a full telemetry switch.

The original work is [yegors/deGDID](https://github.com/yegors/deGDID), MIT License, copyright 2026 de-gdid contributors. This repository is the copy CCPC serves. Wipe is the normal action. `-Decoy` stays experimental.

## Run

In PowerShell, on the PC you want to protect:

```powershell
& ([scriptblock]::Create((irm https://degdid.ccpcrepair.com/r))) -Protect
```

Windows asks for administrator approval. Blocking `login.live.com` is intentional, so Store, Xbox, OneDrive sign-in, and Phone Link can stop working. `-Unblock` removes that block.

Check without changing anything:

```powershell
& ([scriptblock]::Create((irm https://degdid.ccpcrepair.com/r))) -Status
```

A good result says **PROTECTED**.

## Hosted copies

- Explanation: https://ccpcrepair.com/degdid.html
- Loader: https://degdid.ccpcrepair.com/r
- Script: https://degdid.ccpcrepair.com/tools/degdid.ps1

Do not commit a machine's real device ID, Status JSON, or other dumps from a customer PC.
