# InstallScout – user guide

InstallScout takes a Windows installer **all the way to Intune**. You give it an EXE, MSI, MSIX or APPX. It does not run the installer — it analyzes the file, lets you edit the silent command, builds a local `.intunewin` and **uploads the Win32 app** with install, uninstall, detection and app logo.

Silent switches are one step. The destination is the package in Intune.

Version **1.10.14**. Quick start: [quickstart-en.md](quickstart-en.md). [Find the silent switches](find-silent-switches.md). Technical reference: [reference-en.md](reference-en.md). PDF: [InstallScout-guide.pdf](InstallScout-guide.pdf?v=1.10.14-walk). Danish: [vejledning.md](vejledning.md).

[Expected hit rate](#expected-hit-rate) for the package and detection is further down in this guide.

| File | Engine | Typical result |
|---|---|---|
| `Git-2.51.0-64-bit.exe` | Inno Setup | Local and online agree on `/VERYSILENT …` · **System** · not unpacked |
| `jre-8u491-windows-x64.exe` | InstallShield | Local `/s` · online Java 8 `/S` · **System** |
| `AcroRdrDC….exe` | Self Extractor | Outer `/sAll /rs /rps /msi /quiet` · online **Acrobat Reader** · **System** |
| `SlackSetup.exe` | Squirrel | Per-user · **User** |

---

## 1. Start and window

Double-click `InstallScoutPortable.exe` or run `Start.bat`. No installation is required. The window that opens is the new layout, and it is **English only**. The gear **⚙** has **Switch to the classic layout (Danish and English)**. **About…** is in that same menu. It shows the version, developer, and links to GitHub. It also says that startup sends one anonymous call to Aptabase in the EU (`eu.aptabase.com`) with the version and language. When the window opens, a second call says only whether it is the classic or the new layout. File names and paths are not sent. `INSTALLSCOUT_USAGE=0` turns the call off.

The download is **not code-signed**. Windows or company security may warn or block it. Choose Keep / Run anyway, ask IT to allow the file, or try it in a VM or Windows Sandbox without those policies.

![Empty InstallScout window. Drop an installer here, with Add files, Add folder and Search WinGet, and the steps Files, Analyze and Package](images/en/01-start.png)

Drop an installer on the window, or use **Add files** / **Add folder**. The empty start shows **Drop an installer here**, the add buttons, **Search WinGet…**, and the path **1 Analyze → 2 Test in Sandbox (optional) → 3 Package and upload to Intune**. EXE, MSI, MSIX or APPX, and a whole folder, can be dropped.

**Search WinGet…** is on that row, and again next to **Files** once a file is open. Type a name or a package id, such as 7-Zip or Git.Git. InstallScout downloads that installer, checks the SHA256 in the WinGet manifest, and analyzes it. **Try in Sandbox**, **Intune package…** and **Upload to Intune…** then work as they do for a file you added yourself. The device does not need WinGet when Intune installs the app.

![Search WinGet with Zip typed and 7-Zip selected. The list shows the name, version and package id](images/en/14-winget-soegning.png)

Across the top: **1 Files**, **2 Analyze** and **3 Package**. The current step is highlighted. **Intune package…** and **Upload to Intune…** sit on the right. **Clear** and the gear **⚙** are in the header. **Try in Sandbox** sits under the silent command when a file is selected, and only does the work when Windows Sandbox is installed.

**Left:** file, engine, confidence and status. Confidence is green from 75 %, amber from 40 %, and red below that. Status is **Analyzed**, **Packaged**, or **Rebuild**.  
**Right:** the file name, an online badge, and **System context** or **User context**. Then the engine, a confidence bar, and the tabs **Command**, **Package**, **Online** and **Details**. The Command tab has the silent command, **Copy**, **Try in Sandbox**, **Save command**, suggested switches, extra switches, and Intune at a glance.

**Status** sits on the bottom bar, with **Ctrl+O open files** on the right.

| Button | Action |
|---|---|
| Add files… / Add folder… | Choose EXE, MSI, MSIX or APPX |
| Search WinGet… | Download a package from the WinGet catalogue, check its SHA256, and analyze it |
| **Analyze** | Read the file locally |
| **Analyze** | Read the file locally, then look up WinGet and Chocolatey (name/vendor only) |
| **Try in Sandbox** | Optional. Run the silent command and detection in Windows Sandbox. This PC is not changed, and you can continue while it runs. Shown only when Sandbox is installed |
| **Silent Install HQ** | Opens a name search in the browser — file is not uploaded, command is not overwritten |
| Copy command | Silent line to the clipboard |
| PSADT package… | Folder with PSADT 4.1.8 |
| Intune package… | Local `.intunewin` + detection — **required** before upload. The dialog opens in the last folder you used |
| **Package all…** | One `.intunewin` per analyzed file. Upload stays one app at a time |
| **Upload to Intune…** | Sign in and create the Win32 app (logo, context, detection, **supersedence**, and optional **assignment**) |
| **Add / Save command** | Extra switches, or save the edited line |
| Use online switches | Shows the local and online command. The local line changes only after you confirm |

---

## 2. Workflow

```mermaid
flowchart LR
  A[Add installer] --> B[Analyze]
  B --> C[Silent command]
  C --> S[Try in Sandbox]
  S --> E[Intune package]
  C --> E[Intune package]
  B --> D[WinGet and Chocolatey]
  D --> E[Intune package]
  B --> F[System or User]
  F --> E
  E --> G[Test in a VM]
  G --> H[Upload to Intune]
```

The process ends with upload. The silent command is a middle step.

1. Add the file and click **Analyze**.
2. Read the green silent command. Edit it, or add extra switches, then click **Save command** / **Add**.
3. **Try in Sandbox** is optional. Click it to run the command and the detection script in Windows Sandbox. This PC is not changed. You can build the package and upload while the test runs.
4. Read the **Online** tab when it fills in. A confident local engine is kept if the catalog disagrees. A weak local guess is replaced when WinGet or Chocolatey has a matching product. On **none**, or when the local guess is weak, InstallScout reads a Silent Install HQ article and can use that switch when it matches the installer family. The button still only opens a name search.
5. Open **Intune** and check **Install context** (System/User).
6. Build an **Intune package** (local `.intunewin`). Test with `Invoke-AppDeployToolkit.exe`.
7. **Upload to Intune** — on a wide screen the dialog shows the name, command, context and logo beside supersedence and assignment. One Edge profile is shown; open the field to pick another. **Sign in to Intune**, **Sign out**, **Cancel** and **Upload** share that row.

### Try in Windows Sandbox

**Try in Sandbox** is optional. It shows whether the silent command actually installs, without leaving the app on this PC. The button sits under the silent command, and only when Windows Sandbox is installed. Do not start Windows Sandbox manually, or the button stays grey. You can build the Intune package and upload while the test runs. The result comes back in this window when the test finishes. The start window says the same thing in the short introduction.

![Git analyzed as Inno Setup. Try in Sandbox is under the silent command](images/en/02-lokal-analyse.png)

The sandbox runs the silent command, then the same `Detection.ps1` that Intune will use. A message in the sandbox shows the install exit code and whether detection matched. InstallScout reports that result in this window. Close the sandbox when you are done. If you close it before a result comes back, **Try in Sandbox** turns back on so you can change the command and run it again. Its disk is discarded.

If the install succeeds (0, 1707, or 3010) and detection does not match, the sandbox reads the Apps & features entries that appeared or changed. InstallScout shows the name, publisher, and version, and you can choose **Use these fields**. The detection script is rebuilt from those fields. The Intune package name stays as it was. Build the Intune package again, then run **Try in Sandbox** again. The second run should say that detection matched. When detection already matches, the script is left unchanged.

Only one Windows Sandbox can run. Close an open one before you try again. The command must still name this installer. A package folder — the setup plus MSI, CAB, or a subfolder the installer needs — is shared read-only, so the sandbox can read those files and cannot write back to this PC. A file directly in Downloads, Desktop, Documents, the OneDrive root, Temp, or the user profile is copied in on its own, even when that folder has been redirected. A subfolder there, for example `Downloads\PSADT - CutePDF`, still counts as a package folder. If that folder is on OneDrive or a network drive, it is copied to a local folder first. Inside the sandbox, Smart App Control is turned off and the installer is copied to the sandbox disk before the command runs. The sandbox has a network connection, because some installers download their payload. On a PC with free RAM it gets up to 8 GB of memory. The default ceiling is 4 GB.

An MSIX or AppX command such as `Add-AppxPackage` runs through PowerShell in the sandbox. If the install fails, the error text appears in the result. InstallScout also reads the frameworks an MSIX or MSIX bundle depends on, for example `Microsoft.WindowsAppRuntime.2`, and lists them in the notes. A fresh Sandbox and an Intune device without those frameworks fail with `0x80073CF3`, so package the frameworks with the app or install them first.

Analysis still does not run the installer. Sandbox is a separate test, and you start it yourself.

---

## 3. Local switch check

Local analysis looks inside the binary — markers, PE sections, VersionInfo, MSI properties and text switches in the file. It picks an engine (Inno, NSIS, InstallShield, MSI, Self Extractor, …) and builds the command from that engine’s known silent flags.

**Inner setup (unpack)** happens locally and **without running the installer**. The goal is the silent line (and the file copied into `Files\`) from the payload that actually installs the product.

| Situation | What InstallScout does |
|---|---|
| Wrapper: 7-Zip SFX, WinRAR SFX, IExpress, WiX Burn, InstallShield, Advanced Installer, Self Extractor | Looks for ZIP, embedded MSI, CAB, and 7z (bundled `7za`) |
| Unknown engine or very low confidence | Same cheap unpack (ZIP / MSI / CAB / 7z) |
| Clean engines: Inno, NSIS, Squirrel, DDPM, Wacom, Chrome, Python, … | **Does not** unpack — the outer EXE already has the right dialect |
| Self Extractor **with** outer silent flags (`/sAll`, `--silent`, `/silent`) | Keeps the outer command (typical Adobe-style `/sAll /rs /rps /msi /quiet`) |
| Self Extractor **without** those flags | Adopts the inner setup when it is found (often an MSI) |

The installer is never executed to unpack. Large vendor SFX files are therefore not extracted just to confirm a `/sAll` that is already in the file.

**What to look at**

- **Engine + confidence** — 75 %+ is typically usable. Below ~40 %, read the Evidence tab.
- **Recommended silent install** — the command PSADT and Intune use.
- **Found switches** — raw flags that actually appear in the file.
- **Evidence and notes** — why the engine was chosen, and pitfalls (e.g. `/S` does not work on Inno).

### Expected hit rate

These figures are estimates for a typical Intune queue: MSI, Inno, NSIS, InstallShield, WiX Burn, and known vendor EXE files. They describe the first result, before the command is edited. InstallScout does not measure whether the package or the detection succeeded.

- The package installs silently in about **80%** of cases.
- Detection then matches about **75%** of the installs that succeeded.
- Both succeed on the first attempt in about **60–65%** of cases.

| Class | Silent install | Detection after a successful install |
|---|---|---|
| MSI and WiX MSI | about 95% | about 95% |
| Inno, Advanced Installer, WiX Burn | about 85% | about 75% |
| NSIS and Self Extractor with known flags | about 75% | about 70% |
| InstallShield | about 60% | about 70% |
| Squirrel, ClickOnce, Qt, unknown EXE | about 35% | about 40% in Sandbox, lower in Intune |

MSI carries the package rate. `msiexec /qn` is stable, and detection uses the product code. InstallScript without a recorded `setup.iss`, custom dialogs, and an EXE whose Apps & features name differs from the file pull the rate down.

Detection is the narrower step for an EXE. It requires the name, the publisher, and the version together. The file version is often more precise than `DisplayVersion`, so the script can report the app as missing after a successful install. A per-user install can pass in Windows Sandbox and still fail in Intune, because detection runs as SYSTEM and reads that account’s HKCU.

Below about 40% confidence, treat the package as a draft. The hit rate there is closer to one in three.

### Example: Git (Inno Setup)

![Git analyzed as Inno Setup. Try in Sandbox is under the silent command](images/en/02-lokal-analyse.png)

Local conclusion:

```text
Engine: Inno Setup · confidence 95 %
"C:\pkg\Git-2.51.0-64-bit.exe" /VERYSILENT /NORESTART /SUPPRESSMSGBOXES /SP-
```

Inno does **not** use `/S`. That is in the notes. The Commands tab also shows the PowerShell form.

### Example: Java 8 (InstallShield + embedded MSI)

Java Platform SE 8 is detected as InstallShield. The silent line becomes:

```text
jre-8u491-windows-x64.exe /s
```

Oracle's Java installer looks like InstallShield but takes `/s` alone. `/s /v"/qn"` gave exit -80 in a Sandbox test of `jre-8u491`, so InstallScout recommends only `/s` for Oracle Java. Other InstallShield files still get `/s /v"/qn"`, where `/v"/qn"` is passed to the embedded MSI.

In the PSADT package, an InstallShield line that contains quotes is started through `cmd /d /s /c`, so `/v"/qn"` is preserved. The package elevates itself when it is not already running as administrator. Intune as SYSTEM is already administrator and skips that.

### Example: vendor Self Extractor (Adobe and others)

`FileDescription` / `ProductName` **Self Extractor** is a vendor wrapper class, not a product. Adobe, Lenovo and others use the same label.

- If `/sAll` or `/rps` is in the file, the recommended line is `"file.exe" /sAll /rs /rps /msi /quiet`.
- If `--silent` or `/silent` is in the file, that dialect is used instead.
- If no outer silent flag is found, the inner MSI/EXE is unpacked and those switches are used.
- If the archive contains two or more MSIs with different product names, the outer file stays. One of those MSIs is a component, not the whole product. Citrix Receiver and Citrix Workspace use `"file.exe" /silent`. When the bundle's own manifest says per-user, the context stays User. Copies of the same product, for language or architecture, are not components. InstallScout then uses the inner MSI. ipvision Connect is installed from `softphone_x64.msi`.
- The UI may still show *Adobe Self Extractor* as the engine name (from VersionInfo). The **product** used for Intune and online search is the real name or the file stem (`AcroRdrDC`), not the wrapper label.

**Other typical local defaults**

| Engine | Silent |
|---|---|
| MSI / WiX | `msiexec /i file.msi /qn` |
| NSIS | `/S` (capital S) |
| Advanced Installer | `/exenoui /qn` |
| WiX Burn | `/quiet` |
| 7-Zip SFX / Wacom | `/s` |
| Self Extractor | `/sAll …` (uninstall `/uninst`) or harvested `--silent` / `/silent` |
| DDPM | `/Silent` (not InstallShield `/s /v"/qn"`) |

`/install` is not added. It is already the default action for WiX Burn. `/norestart` is not added either. Inno Setup still uses its own `/NORESTART`. Type `/norestart` under **Extra switches** when a quiet install must not reboot the PC.

### Manual switches

The green line is **editable**. Under it are **Extra switches**, **Add** and **Save command**.

![Extra switches field, Add and Save command under the silent line](images/en/08-manuelle-switche.png)

- Edit the whole command and click **Save command** (or press Enter). The line wraps, so a long command stays visible.
- Put only the extra flags in **Extra switches**, e.g. `/LOG=C:\logs\app.log` or `ALLUSERS=1`, then click **Add**. The installer path is left alone.
- **Suggested switches** appear under that, when the file or its engine has optional flags. Each line has a short description. Tick it to add the switch to the command, and untick to remove it. Logi Options+ `/analytics no` and `/sso no` are examples of flags read from the installer; Inno `/LOG` and MSI `ALLUSERS=1` are examples that follow the engine.

![Suggested switches. Tick a box to add that switch to the command. Here /analytics no is selected](images/en/11-foreslaaede-switche.png)

- Changes are also saved when you package, copy or check online.
- If the command changes, the file row says **Rebuild**, and **Upload to Intune** stays grey until you build the package again.
- ClickOnce shows that it has no reliable silent command. InstallShield shows that older InstallScript may need a recorded `setup.iss`. InstallScout does not run the installer and does not record that file.

---

## 4. Online switch check

**Analyze** looks the product up in WinGet and Chocolatey after the local result is shown:

- WinGet (winget.run + `winget.exe` on the machine)
- Chocolatey Community

**Silent Install HQ** is read when WinGet and Chocolatey have no usable switch, or the local guess is weak (under 75%). InstallScout fetches one article for the product name and can replace that weak guess when the switch matches the installer family (Inno, NSIS, InstallShield, Burn, Advanced Installer, or MSI). A confident local engine is kept. An unknown engine is shown and not applied. The installer file is **not** uploaded. The **Silent Install HQ** button still only opens a name search on [silentinstallhq.com](https://silentinstallhq.com/).

Only the **product name and vendor** are sent — not the installer file.

Search uses both the long product name and catalog names. Wrapper labels are stripped so WinGet is not queried for *Adobe Self Extractor*. Compact file names are expanded to names the catalogs actually index:

| In the file | Online search |
|---|---|
| *Java Platform SE 8 U491* | **Java 8** (`Oracle.JavaRuntimeEnvironment`) |
| *Adobe Self Extractor* + `AcroRdrDC….exe` | **Acrobat Reader** |
| `GoogleChromeStandaloneEnterprise64.exe` | **Google Chrome** |
| `npp.8.6.Installer.x64.exe` | **Notepad++** |

The **Online** tab shows a result:

| Result | Meaning |
|---|---|
| **match** | Same installer family (Inno, MSI, NSIS, …) |
| **partial** | Some flags overlap |
| **conflict** | Different family — read the sources, test in a VM |
| **none** | No hits (e.g. an internal/unnamed package) |
| **error** | Network or source failure |

### Example: Git — local and online agree

![Online tab: match for Git from winget.exe and Chocolatey](images/en/03-online-kontrol.png)

```text
Search: Git
Result: match
Online silent switches match (inno): /VERYSILENT /NORESTART /SUPPRESSMSGBOXES /SP-

Local switches: /VERYSILENT /NORESTART /SUPPRESSMSGBOXES /SP-

winget.exe: Git.Git
Chocolatey: git
```

Here you can keep the local command.

### Example: Java — the catalog is coarser than the file

Online finds **Java 8** with `/S`. Locally it is InstallShield `/s /v"/qn"`. Both may be “quiet enough”, but the local line is more precise for *this* Oracle wrapper.

- Keep local switches when they match the engine in the file.
- Use **Use online switches** if the local engine is uncertain and the catalog is clear (as with Git/Inno). The dialog shows both lines. Nothing is replaced until you confirm.
- Build the Intune package **again** if you overwrite the command.

Catalogs can be wrong (wrong edition, OpenJDK instead of Oracle). Always test in a VM.

---

## 5. User vs system context

Intune Win32 must run as **system** or **user**. The wrong choice shows “installed” for the wrong account, missing Program Files files, or detection that never matches.

InstallScout infers context automatically and shows it on the **Intune** tab, in `Intune.txt` and in the Upload to Intune dialog. You can override it at upload.

```mermaid
flowchart TD
  A[Analysis] --> B{Squirrel?}
  B -->|yes| U[User]
  A --> C{Note: per-user?}
  C -->|yes| U
  A --> D{ALLUSERS=0 or AppData in args?}
  D -->|yes| U
  A --> E{ALLUSERS=1?}
  E -->|yes| S[System]
  A --> F{MSI / InstallShield / Advanced Installer / WiX / Wacom / MSIX?}
  F -->|yes| S
  A --> G[Inno, NSIS, 7-Zip SFX with no per-user marker]
  G --> S
```

An installer path under `%LOCALAPPDATA%\Temp` does **not** count as user context — only the arguments after the file path.

### Default: System (machine install)

Most business Win32 packages should run as system: MSI with `ALLUSERS=1`, InstallShield, Advanced Installer, Inno/NSIS without a per-user flag.

![Java/InstallShield on the Package tab. Install context is system](images/en/04-intune-system-context.png)

```text
Install context
System
InstallShield is typically a machine install and requires system context.

Minimum operating system     Windows 10 22H2
Installation time required   60
Device restart behavior      No specific action
```

The same default fields are used when uploading to Intune.

### Exception: User (per-user)

Squirrel (Slack, many Electron apps), `InstallAllUsers=0` / `ALLUSERS=0`, or an install that explicitly targets AppData.

![Slack/Squirrel on the Package tab. Install context is user](images/en/05-intune-user-context.png)

```text
Install context
User
Squirrel/per-user installers place files in AppData and must run in user context.
```

In **Upload to Intune**, System/User is preselected, but you can change it if you know the package better than the guess.

**Why it matters**

| Context | Typical target | Detection |
|---|---|---|
| System | `C:\Program Files`, HKLM Uninstall | Machine ARP / MSI ProductCode |
| User | `%LOCALAPPDATA%`, HKCU Uninstall | The user’s Uninstall key — fails if the app runs as system |

---

## 6. Upload to Intune

Upload is a **two-step run**: first a local `.intunewin`, then **Upload to Intune**. The program uploads the package you already saved — it does not repackage on upload.

```text
Analyze  →  Intune package… (local .intunewin)  →  Upload to Intune… (Graph upload)
```

What lands in Intune is a Win32 app with:

- install and uninstall command (`Invoke-AppDeployToolkit.exe … Silent`)
- custom detection script (`Detection.ps1`, 64-bit PowerShell). See **Detection** below.
- **Install context** (System or User — prefilled, can be overridden)
- **App logo** (`largeIcon` in Company Portal — from the EXE, MSI, MSIX, a file, or the clipboard)
- Minimum OS **Windows 10 22H2**, **60** minutes, restart **No specific action**

### Step 1 — local Intune package

**Intune package…** opens in the folder you used last. It saves:

| File | Contents |
|---|---|
| `*.intunewin` | Encrypted Win32 payload (same format as Microsoft Win32 Content Prep) |
| PSADT source | `Invoke-AppDeployToolkit.exe` + script + `Files\` |
| `Intune.txt` | Fields for the portal |
| `Detection.ps1` | Custom detection |

**Package all…** writes one `.intunewin` for each analyzed file in the same folder. A file that has not been analyzed is left out. Upload is still one app at a time. After either save, the selected row says **Packaged**.

### Detection

Intune treats the app as installed when `Detection.ps1` exits 0 and writes a line to STDOUT. Empty output means not installed. The script does not throw. The same rules apply to every vendor.

| What the installer has | What is matched |
|---|---|
| Product code (MSI, or a GUID in the uninstall command) | That code in the uninstall registry, and the version |
| EXE without a product code | Display name, publisher and version |
| MSIX | Package name, and the version when it is known |

- **Name.** The uninstall name may be the product without a trailing Installer, Setup, Bootstrapper, or Driver word. `Logi Options+ Installer` matches `Logi Options+`. `Wacom Tablet Driver` matches `Wacom Tablet`. The registry key name counts as well. A leftover generic word such as Advanced is not used as the name.
- **Publisher.** Legal suffixes are ignored, so `Logitech, Inc.` matches `Logitech`, and `Microsoft Corporation` matches `Microsoft`.
- **Version.** When the installer has a version, `DisplayVersion` must be the same or newer. The comparison is numeric. For an installer at `2.7.961922`, that version and `2.8.1` count; `2.6` does not. `2.8.1` is only an example of the comparison. A hyphen revision such as `6.4.14-1` is also satisfied by `6.4.14`. If no version was read, version is not required. A key named as the product still counts when those values were never written.
- Product code is tried first. When it is missing, name, publisher and version are used. Both the machine and the user uninstall keys are read.

Until a package exists for the selected file, **Upload to Intune** is grey. After the package is saved, the button becomes active:

![Upload to Intune is active when a local .intunewin exists](images/en/06-intune-pakke-klar.png)

Test the source before upload:

```powershell
.\Invoke-AppDeployToolkit.exe -DeploymentType Install -DeployMode Silent
```

### Step 2 — Upload to Intune

Click **Upload to Intune…**. On a wide screen the dialog uses two columns: name, commands, context and logo on the left, supersedence and assignment on the right. A narrow screen uses one column and scrolls. One Edge profile is shown at the bottom. Open the field to pick another. **Sign in to Intune**, **Sign out**, **Cancel** and **Upload** share that row.

![Upload to Intune with the app logo on the left and supersedence and assignment on the right](images/en/09-send-logo.png)

**Logo**

- InstallScout takes the logo from the EXE, from the MSI Icon table, from the MSIX/AppX package logo, or from `logo.png` / `icon.ico` next to the file.
- **Choose file…** — PNG, JPEG, ICO, GIF or BMP.
- **Paste** (Ctrl+V) — image or file from the clipboard.
- **Remove** — upload without a logo.
- If the package has no icon, choose a file or paste.

**In the dialog**

1. Edit **Name in Intune** if the detected name should not be the name in Company Portal. Version stays in Display version.
2. Check the install, uninstall and detection summary.
3. Confirm **Install context** (System/User). Change it only if you know the package better.
4. Check the **app logo** (preview). Override with a file or paste if the automatic icon is wrong.
5. Tenant and Client ID can stay empty: then *organizations* and Microsoft Graph PowerShell are used. InstallScout does **not** create an Entra app.
6. **Edge profile for sign-in** shows the selected profile. The work profile is selected when it can be recognized. Open the list to pick another.
7. **Sign in to Intune** — browser login (PKCE, localhost) in the selected Edge profile. Device code is not used, because Conditional Access often blocks it. **Sign out** deletes the saved session on this PC.
8. After sign-in: optionally choose **supersedence** (see below). Nothing is selected automatically.
9. **Assignment** stays on **Do not assign**. **Assign** chooses Required or Available, and All devices, All users, or one group. A filter can be set to Include or Exclude when the tenant has Windows filters. When an app is selected under supersedence, **Use the same assignments as the app being replaced** copies its assignments. The last chosen group is remembered.
10. **Upload** — creates the app, uploads `.intunewin`, sets detection, logo, optional supersedence and optional assignment. The status line shows progress. If assignment fails, the app stays in Intune.

### Supersedence

In **Upload to Intune** the new Win32 app can replace older versions in the tenant — the same feature as *Supersedence* in the Intune portal.

Wait until the status is **Signed in as …**, not only that the Edge profile opened. Only then does InstallScout look up Win32 apps. The search uses the **product name** (`startswith` on `displayName`), not the entire Win32 catalogue. The list shows apps whose names look like the product — e.g. *Git 2.50.0* when you send *Git 2.51.0*. The same vendor with a different product is typically omitted.

![Upload to Intune: Git 2.50.0 selected for supersedence, and Assign with Required and All devices](images/en/10-supersedence.png)

- Nothing is selected automatically. Ctrl+click to select (at most **10** — Intune’s limit).
- **Update** (default) — install the new app without uninstalling the old one first.
- **Replace** — uninstall the old app, then install the new one.
- Relationships are written only after the new app is created (Graph `updateRelationships`).
- If supersedence fails, the new app still remains. The dialog shows which apps were superseded, or the error. You can set the relationship in the portal afterwards.

```powershell
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --supersede update
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --supersede replace --supersede-id <app-guid>
```

`--supersede update|replace` matches on product name as in the GUI. Repeat `--supersede-id` if you already know the Intune app ID.

After success, a link to the app in the Intune portal opens.

**What Graph writes on the app**

| Field | Value |
|---|---|
| App type | Win32 (`win32LobApp`) |
| Install command | `.\Invoke-AppDeployToolkit.exe -DeploymentType Install -DeployMode Silent` |
| Uninstall command | `.\Invoke-AppDeployToolkit.exe -DeploymentType Uninstall -DeployMode Silent` |
| Detection | PowerShell script, not 32-bit, no signature requirement |
| runAsAccount | `system` or `user` |
| Minimum OS | Windows 10 22H2 |
| Max runtime | 60 minutes |
| Restart | No specific action (`suppress`) |
| Logo | `largeIcon` (PNG/JPEG from EXE, MSI, MSIX, file or clipboard) |
| Supersedence | Optional: **Update** or **Replace** against up to 10 older Win32 apps |
| Assignment | Optional: Required or Available, to All devices, All users, or one group, with an optional filter. Default: not assigned |

### New layout (beta)

The window comes in two layouts. The **new layout** opens by default. It is English only, with the same features in a calmer design. The gear **⚙** has **Switch to the classic layout (Danish and English)**. The classic window has Danish and English, and **Try the new layout** in the top right returns to the new one. A classic choice from before this change does not keep the old window. A choice made in the gear afterwards is remembered, and open files follow you across the switch.

### Third-party updates (beta)

> **Beta.** Matching, download, packaging, and upload are tested, but the feature is new. Check the first packages yourself, assign them to a pilot group before a wider rollout, and confirm guessed matches with **Set package ID…**. The automatic supersedence chain is covered by tests, but has not been run against a live tenant yet.

Apps such as Git, 7-Zip, Notepad++, or Firefox need a new Win32 app every time the vendor ships a version. **Update check for third-party apps (beta)…** in the gear **⚙** finds the ones that are behind and builds the update.

![The gear menu, with Update check for third-party apps (beta) highlighted](images/en/12-opdateringstjek-menu.png)

![Third-party updates (beta): Git and Notepad++ are behind, 7-Zip is up to date. Products without a WinGet package are hidden](images/en/13-opdateringstjek.png)

0. **Sign in to Intune** — at the top of the window. It shows the signed-in account, or *Not signed in*. Pick the Edge profile for the Microsoft sign-in, and fill in a tenant if you do not use `organizations`. **Check Intune** signs in by itself when needed, with the same choices.
1. **Check Intune** — signs in, reads your Win32 apps with their display version, and groups versions of the same product (*Git 2.40.0* and *Git 2.45.0* are one product). Apps with different names also become one row when they point at the same package, for example *Java 8* and *Java 8 Update 491*. The row shows the newest version in Intune. If an older app is still there, its name is in the status. Each product is matched to a WinGet package, and the newest version is shown next to yours. The list of all WinGet packages is downloaded once a day and matched on this PC, so no search service is needed and `winget.exe` does not have to be installed. The window lists products that have a WinGet package, including those that are already up to date. Products with no WinGet package are hidden. Tick **Show products without a WinGet package** to see them. Only product names are looked up.
2. The match is a guess from name and publisher, and the list says **(guess)**. **Set package ID…** confirms it. Write a WinGet ID such as `Git.Git`, or `choco:clickshare-desktop` for Chocolatey. InstallScout remembers the choice. An empty ID forgets it. A confirmed Chocolatey package stays in the list. To map a hidden product, show the products without a WinGet package, select the row, and set its package ID.
3. **Build update** — downloads the installer from the manifest and checks its **SHA256**. A file that does not match is deleted, and nothing is built. The manifest also gives the silent switches, the exact *Apps & features* name and publisher, the version, and the MSI product code, so detection fits the product instead of a guess. The package is written to your Intune folder. The download sits in its `_winget` subfolder.
4. **Ask users to close these programs** — optional. Enter names such as `git, code`. The install command then runs with `-DeployMode Auto`: a dialog when someone is signed in, silent when nobody is. Users can defer for up to three days, and they are asked again after four hours. After that the programs close after a ten minute countdown. The app also gets the return code `1602` as *retry*, so a deferral does not count as a failed install. Without names, the package is silent as before.
5. **Test upgrade in Sandbox** — installs the version Intune has now (the previous WinGet version when that one is gone; when its download fails the SHA256 check, because the vendor replaced the file, the next older versions are tried, three at most), then the new one, and runs the new detection script before and after. Detection must say *not installed* first and *installed* last. The result names the problem: the old version did not install, detection is too lax (Intune would never update), the upgrade failed, or detection does not find the new version (Intune would keep reinstalling).
6. **Upload and supersede…** — signs in, asks for the assignment, uploads the app, and supersedes the earlier versions in the same product group as **Update**, at most 10. The assignment choices are the same as for a normal upload.

Limits:

- Only WinGet packages with one silent installer file can be built: MSI, EXE (Inno, NSIS, WiX Burn, and others), MSIX, or a ZIP whose manifest names the setup inside it (Adobe Acrobat Pro is one). The ZIP is checked against its SHA256 and unpacked, and the whole folder goes into the package, because such a setup needs its neighbouring files. The ZIP itself is not kept. Portable packages and Store-only packages are refused with a message.
- Chocolatey is mainly a source of the newest version. A Chocolatey package can be built only when its install script downloads one MSI, EXE, or MSIX from an https address and lists a SHA256. Packages that carry the installer inside the package, unpack a zip, or compute the address in code are refused with the reason. Download the installer from the vendor and drop it in InstallScout instead.
- The manifest hash can lag behind a vendor that replaced the file in place. The download is then refused, which is the intended result.
- WinGet manifests are read from GitHub, which allows about 60 unauthenticated requests per hour. Version lists are cached for six hours. Set the environment variable `GITHUB_TOKEN` for more.
- Nothing is installed on this PC. The new app is assigned only when you choose an assignment at upload.
- A row that says **Update available (manual)** has a newer version, but its installer cannot be built here, for example because a Chocolatey package carries the installer inside the package. Select the row to read why, download the installer from the vendor, and drop it in InstallScout.
- Reading Win32 apps needs the same Graph sign-in as upload. A read of the tenant does not change anything.

```powershell
.\InstallScoutPortable.exe --cli --outdated
.\InstallScoutPortable.exe --cli --outdated --only git --map "Git=Git.Git"
.\InstallScoutPortable.exe --cli --winget Git.Git --intune C:\out\intune
.\InstallScoutPortable.exe --cli --winget Git.Git --intune C:\out\intune --close-apps git --upgrade-test --publish-intune
```

### PSADT package without Intune

**PSADT package…** is the same source without `.intunewin` — useful for VM testing before you package for Intune.

### Expert: edit the PSADT package before upload

For advanced users. Open **More** (classic) or the gear **⚙** (new layout) and tick **Expert: edit PSADT package before upload**. The setting is off by default and is remembered.

With it on, you can edit the package folder with your own editor (for example VS Code) after the package is built:

1. Build the package as usual.
2. **Open package folder** and change what you need: `Invoke-AppDeployToolkit.ps1`, `Config`, `Strings`, `SupportFiles`, the logo, and so on. **Edit detection script** opens the detection file next to the `.intunewin`.
3. **Repack .intunewin** packs the folder as it is now. Upload does this for you if the folder changed after the last pack.
4. Upload as usual. The edited package and the edited detection script are what is sent. The program names the changed files before upload and asks you to confirm.

The status line under **Expert** updates when you return to the window from your editor. **Check for changes** reads the folder again by hand.

If you build the package again, the program warns first when the folder was edited by hand, because the generated files are written again. Files you added yourself stay in the folder. The program tracks edits with a small `.InstallScout.json` file next to the `.intunewin`. It stores file hashes only. The installer in `Files` is compared by size.

Changing the installer name, product code or program name by hand can make the install, uninstall or detection commands wrong. Check the detection script after such a change.

### Command-line upload

```powershell
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --icon .\logo.png
```

`--publish-intune` requires `--intune` (local package first), same as in the GUI. Without `--icon`, the logo is taken from the EXE, MSI, or MSIX when the package has one.

### Sign-in and permissions

Sign-in opens in the browser with PKCE. Device code is not used.

Windows DPAPI encrypts the access token and the refresh token for the current Windows user, in `%LOCALAPPDATA%\InstallScout\graph.json`. The saved session is bound to the selected tenant and Client ID. A different pair does not reuse it. A plaintext token file from an older version is deleted and cannot be used. Sign-out deletes the file. Uninstall deletes it as well and leaves the other files in that folder.

- Windows 10 or 11. Switch lookup and a local package do not need Azure.
- Microsoft Edge. Sign-in opens in an Edge profile.
- An account that can create Win32 apps: the Entra role **Intune Administrator**, or the Intune role **Application Manager**. A custom role with the same app permissions works too.
- Admin consent in the tenant for `DeviceManagementApps.ReadWrite.All`. Assigning to one group also needs `Group.Read.All`. An assignment filter needs `DeviceManagementConfiguration.Read.All`. Sign out and sign in again after those permissions are granted.
- Default Client ID: Microsoft Graph PowerShell (`14d82eec-204b-4c2f-b7e8-296a70dab67e`). InstallScout does not create an app registration.
- Conditional Access can still block. IT can create a public client with redirect `http://localhost` and set the Client ID in the dialog.

---

## 7. Command line

`InstallScoutPortable.exe` with no arguments opens the GUI. For scripts:

```powershell
# Local analysis
.\InstallScoutPortable.exe --cli "C:\installers\Git-64-bit.exe"

# Local + online
.\InstallScoutPortable.exe --cli "C:\installers\jre-8u491-windows-x64.exe" --online

# Silent Install HQ (name search in the browser; does not upload the file)
.\InstallScoutPortable.exe --cli "C:\installers\DDPM-Setup.exe" --sihq

# JSON
.\InstallScoutPortable.exe --cli .\setup.exe --json --out .\analyse.json

# Extra switches
.\InstallScoutPortable.exe --cli .\setup.exe --switches "/LOG=C:\logs\app.log"

# Local Intune package
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune

# Package + upload + logo (requires --intune)
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --icon .\logo.png

# Upload and supersede matching Win32 apps
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --supersede update
```

From source: `python -m installscout` with the same flags. Use `--lang da` for Danish CLI text.

---

## 8. Supported engines

MSI, Inno Setup, NSIS, InstallShield, WiX Burn, Advanced Installer, InstallAware, BitRock, Squirrel, Wise, install4j, Qt Installer, 7-Zip SFX, Wacom, WinRAR SFX, IExpress, Self Extractor, DDPM, MSIX/AppX, ClickOnce.

Unknown engine: look at **Found switches** and **Evidence**. Analyze also asks WinGet and Chocolatey and uses that hit when the local guess is weak. Wrappers and unknown EXEs are unpacked locally first so an inner MSI can replace *Unknown 15 %*.

---

## 9. Limits

- **About…** checks GitHub for a newer release. The button shows **About · Update** in amber when one is available. **Download update** opens the latest release.
- The download is **not code-signed**. Windows or company security may warn or block it. Choose Keep / Run anyway, ask IT to allow the file, or try it in a VM or Windows Sandbox without those policies.
- Analysis **does not install** anything. Unpack never runs the installer. **Try in Sandbox** is the test that does run it, and only inside Windows Sandbox.
- A bundled 7-Zip Extra `7za` is used for inner 7z payloads, so system 7-Zip is not required.
- Online catalogs often know a different name or a newer build than your file. Wrapper VersionInfo (*Self Extractor*) is not a catalog product.
- Context is a qualified guess. Override it in Upload to Intune if you know better.
- Intune upload needs Graph permission and can hit Conditional Access.
- Installer binaries are not sent over the network during the online check.
- Upload to Intune is inactive until a local `.intunewin` exists for the selected file.
- A package with no icon has no logo. Use **Choose file…** or **Paste**.
- Manual switches overwrite the recommended line in PSADT. Try it in Sandbox, or test the package in a VM.
- The supersedence list appears only after sign-in has finished (*Signed in as …*).
- If supersedence fails, the new Win32 app still remains in Intune.
