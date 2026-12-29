# InstallScout privacy policy

Last updated: 29 December 2026  
Product version covered: **1.10.13**

This policy describes how InstallScout handles data on the Windows PC where it runs, and which third parties receive data when you use the program. InstallScout is developed by mthorngaard. The public product site is [https://mthorngaard.github.io/InstallScout-releases/](https://mthorngaard.github.io/InstallScout-releases/).

InstallScout analyzes Windows installers on your PC, can build Intune Win32 packages, and can upload packages you choose to your Microsoft Intune tenant. It does not sell personal data.

## Summary

| Activity | What leaves the PC | Who receives it | When |
|---|---|---|---|
| Anonymous usage events | App version, UI language, OS name/version, layout choice | Aptabase (EU) | On start, unless opted out |
| Update check | Product name and version in a GitHub API request | GitHub | When the program checks for a newer release |
| Online silent-switch lookup | Product name and publisher only | WinGet / Chocolatey public sources | When you run an online check |
| Microsoft sign-in | OAuth sign-in through Microsoft | Microsoft Entra ID | When you sign in for Intune |
| Intune upload | The `.intunewin` package and app metadata you chose | Your Microsoft Intune tenant | When you upload |

File contents of installers are not sent for telemetry. Installer files are uploaded only when you explicitly upload a package to Intune.

## Anonymous usage telemetry (Aptabase)

### What is collected and why

On startup, InstallScout may send one anonymous event named `app_start` to Aptabase. When the window opens, it may send one further event named `gui_start`.

Those events include:

- InstallScout version
- UI language / locale (short form such as `en-US` or `da-DK`)
- Operating system name and version
- Whether the build is a debug build
- A short-lived session id created on this PC
- For `gui_start` only: whether the classic or new layout opened (`classic` / `next`), and whether that was at start or after a switch

They do **not** include file names, paths, installer contents, Microsoft account details, Intune tenant ids, package contents, or command lines.

Purpose: understand which versions and layouts are in use so the product can be maintained.

### Processor and hosting

Telemetry is sent to Aptabase Cloud at `eu.aptabase.com` (EU region). Aptabase is operated by Technov Solutions SRL. Events for the EU region are hosted in the European Union. Aptabase’s own privacy policy: [https://aptabase.com/legal/privacy](https://aptabase.com/legal/privacy).

InstallScout is the controller for this product telemetry. Aptabase processes the events on behalf of the product.

### Retention and deletion

Aptabase stores analytics events for up to five years. Aptabase does not store a stable device id for these events. To count activity within a day, its service may derive a daily hash from connection metadata (such as IP address and user agent) with a salt that is discarded after 24 hours; the IP address itself is not stored as an identifier in the event. Because the stored events are not linked to a named person or durable device id, they cannot be retrieved or deleted for one individual.

### Opt-out

Telemetry is on by default. Set the environment variable `INSTALLSCOUT_USAGE=0` (also accepted: `false`, `no`, or `off`) before starting InstallScout. No usage events are sent while that value is set. The About window in the program describes the same opt-out.

A small session file may be written at `%LOCALAPPDATA%\InstallScout\usage-session.json` so a session id can be reused for about one hour on the same PC. Clearing that folder removes it.

## Local data on this PC

InstallScout stores local files under `%LOCALAPPDATA%\InstallScout\`, including:

- `settings.json` — language, UI layout preference, Intune folder preference, optional Graph client/tenant settings, confirmed WinGet package mappings, and a short update-check cache
- `graph.json` — Microsoft access and refresh tokens, protected with Windows DPAPI for the signed-in Windows user
- `winget_catalog.json` — a local cache of the public WinGet catalogue used for update matching
- `usage-session.json` — the short-lived telemetry session id described above

Uninstalling the MSI, or the copy installed by the install script, deletes `graph.json` and leaves the rest of `%LOCALAPPDATA%\InstallScout\`. Language and the other preferences stay, including for a portable exe that is still on the PC. The Microsoft sign-in does not. An upgrade does not delete the token. Deleting the portable exe by itself does not remove the folder. **Sign out** in the Intune dialog also deletes `graph.json`. To remove the remaining settings, delete `%LOCALAPPDATA%\InstallScout\`.

Temporary work folders used while building or uploading packages are removed when the operation finishes.

## Microsoft identity and token handling

Intune features require a Microsoft work or school account with permission to manage apps in your tenant.

- Sign-in uses the browser (OAuth 2.0 authorization code with PKCE) against Microsoft Entra ID.
- Default scopes: `DeviceManagementApps.ReadWrite.All`, `User.Read`, `Group.Read.All`, `DeviceManagementConfiguration.Read.All`, `openid`, `profile`, and `offline_access`. `Group.Read.All` is used to find a group when you assign to one group. `DeviceManagementConfiguration.Read.All` is used to list assignment filters.
- Access and refresh tokens are stored only on this PC in `graph.json`, encrypted with Windows DPAPI for the current Windows user.
- Tokens are sent only to Microsoft identity and Microsoft Graph endpoints over HTTPS.
- **Sign out** deletes the local token file. An expired refresh token requires a new interactive sign-in.
- After sign-in, InstallScout may call Microsoft Graph `/me` to show the signed-in account name in the UI.

InstallScout does not receive or store your Microsoft password.

## Intune package and upload flow

Packaging and upload happen only when you choose those actions.

1. **Local package.** InstallScout reads the installer you selected on this PC and can write a PSADT-based `.intunewin` package to a folder you choose. That stays on your PC until you upload it.
2. **Upload.** After you sign in and confirm, InstallScout creates a Win32 app in **your** Intune tenant and uploads the encrypted package content through Microsoft Graph / Azure storage URLs issued for that tenant.
3. **Metadata sent with the upload** includes values derived from the package and your choices, such as display name, publisher, version, install and uninstall commands, detection rules, return codes, optional icon, optional supersedence of earlier apps you select, and optional assignment (Required or Available, and the group or filter you chose).
4. **Who controls the uploaded data.** After upload, the app and package are stored in your organization’s Microsoft Intune tenant and are subject to that tenant’s Microsoft agreements and retention. InstallScout does not keep a copy of the uploaded package on a separate InstallScout server.

## Other network requests

- **Update check.** The program may ask GitHub for the latest public release of InstallScout. The request identifies the product and version. No installer files from your PC are uploaded for this check.
- **Online silent-switch / update matching.** When you use those features, only product name and publisher (and, when you confirm a mapping, a package id) are sent to public WinGet and Chocolatey sources, or read from the public WinGet catalogue. The installer binary is not uploaded for those lookups.
- **WinGet manifest download.** When you download an installer through a WinGet package id, InstallScout fetches the public manifest and then downloads the publisher’s installer URL, verifying the SHA256 before keeping the file.

## Contact

Questions about this policy: open an issue on [https://github.com/mthorngaard/InstallScout-releases](https://github.com/mthorngaard/InstallScout-releases) or contact the publisher through GitHub at [https://github.com/mthorngaard](https://github.com/mthorngaard).

This page is the product privacy policy referenced by the Windows Package Manager manifest `PrivacyUrl`.
