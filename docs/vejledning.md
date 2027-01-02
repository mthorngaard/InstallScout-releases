# InstallScout – vejledning

InstallScout tager en Windows-installer **hele vejen til Intune**. Du giver det en EXE, MSI, MSIX eller APPX. Det kører ikke installeren – det analyserer filen, lader dig rette silent-kommandoen, laver en lokal `.intunewin` og **uploader Win32-appen** med install, uninstall, detection og app-logo.

Silent-switche er ét trin. Målet er pakken i Intune.

Version **1.10.14**. Quick start: [quickstart.md](quickstart.md). [Find silent-switchene](find-silent-switche.md). Teknisk reference: [reference.md](reference.md). PDF: [InstallScout-vejledning.pdf](InstallScout-vejledning.pdf?v=1.10.14-walk). English: [guide.md](guide.md) · [InstallScout-guide.pdf](InstallScout-guide.pdf?v=1.10.14-walk).

[Forventet træfsikkerhed](#forventet-træfsikkerhed) for pakke og detection står længere nede i vejledningen.

| Fil | Motor | Typisk resultat |
|---|---|---|
| `Git-2.51.0-64-bit.exe` | Inno Setup | Lokal og online enige om `/VERYSILENT …` · **System** · pakkes ikke ud |
| `jre-8u491-windows-x64.exe` | InstallShield | Lokal `/s` · online Java 8 `/S` · **System** |
| `AcroRdrDC….exe` | Self Extractor | Ydre `/sAll /rs /rps /msi /quiet` · online **Acrobat Reader** · **System** |
| `SlackSetup.exe` | Squirrel | Per-user · **User** |

---

## 1. Start og vindue

Dobbeltklik `InstallScoutPortable.exe` eller kør `Start.bat`. Programmet kræver ikke installation. Vinduet, der åbner, er det nye layout, og det er **kun på engelsk**. Tandhjulet **⚙** har **Switch to the classic layout (Danish and English)**. **Om…** ligger i samme menu. Der står version, udvikler og links til GitHub, og at der ved start sendes et anonymt kald til Aptabase i EU (`eu.aptabase.com`) med version og sprog. Når vinduet åbner, sendes et kald mere, som kun siger, om det er det klassiske eller det nye layout. Filnavne og stier sendes ikke. `INSTALLSCOUT_USAGE=0` slår kaldet fra.

Downloadet er **ikke codesigned**. Windows eller virksomhedens sikkerhed kan advare eller blokere det. Vælg Behold / Kør alligevel, bed IT om at tillade filen, eller prøv den i en VM eller Windows Sandbox uden de politikker.

![Tomt InstallScout-vindue. Drop an installer here, med Add files, Add folder og Search WinGet, og trinnene Files, Analyze og Package](images/01-start.png)

Træk en installer ind på vinduet, eller brug **Add files** / **Add folder**. Den tomme start viser **Drop an installer here**, tilføj-knapperne, **Search WinGet…** og forløbet **1 Analyze → 2 Test in Sandbox (optional) → 3 Package and upload to Intune**. EXE, MSI, MSIX eller APPX, og en hel mappe, kan slippes.

**Search WinGet…** står på samme række, og igen ved **Files**, når en fil er åben. Skriv et navn eller et pakke-id, for eksempel 7-Zip eller Git.Git. InstallScout henter installationsfilen, kontrollerer SHA256 i WinGet-manifestet og analyserer den. **Try in Sandbox**, **Intune package…** og **Upload to Intune…** virker derefter som for en fil, du selv har tilføjet. Enheden behøver ikke WinGet, når Intune installerer appen.

![Search WinGet med Zip skrevet og 7-Zip valgt. Listen viser navn, version og pakke-id](images/14-winget-soegning.png)

Øverst: **1 Files**, **2 Analyze** og **3 Package**. Det aktuelle trin er fremhævet. **Intune package…** og **Upload to Intune…** står til højre. **Clear** og tandhjulet **⚙** sidder i headeren. **Try in Sandbox** ligger under silent-kommandoen, når en fil er valgt, og kører kun, når Windows Sandbox er installeret.

**Venstre:** fil, motor, sikkerhed og status. Sikkerhed er grøn fra 75 %, gul fra 40 % og rød under det. Status er **Analyzed**, **Packaged** eller **Rebuild**.  
**Højre:** filnavn, et online-mærke og **System context** eller **User context**. Derefter motor, en sikkerhedsbjælke og fanerne **Command**, **Package**, **Online** og **Details**. Fanen Command har silent-kommandoen, **Copy**, **Try in Sandbox**, **Save command**, foreslåede switche, extra switche og Intune at a glance.

**Status** ligger i bjælken forneden, med **Ctrl+O open files** til højre.

| Knap | Funktion |
|---|---|
| Tilføj filer / mappe | Vælg EXE, MSI, MSIX eller APPX |
| Search WinGet… | Hent en pakke fra WinGet-kataloget, kontrollér SHA256 og analysér den |
| **Analysér** | Lokal læsning af filen |
| **Analysér** | Læser filen lokalt og slår derefter op i WinGet og Chocolatey (kun navn/vendor) |
| **Prøv i Sandbox** | Valgfri. Kør silent-kommandoen og detection i Windows Sandbox. Denne pc ændres ikke, og du kan fortsætte, mens den kører. Vises kun, når Sandbox er installeret |
| **Silent Install HQ** | Åbner en navnesøgning i browseren – filen uploades ikke, kommandoen overskrives ikke |
| Kopiér kommando | Silent-linjen til udklipsholder |
| PSADT-pakke… | Mappe med PSADT 4.1.8 |
| Intune-pakke… | Lokal `.intunewin` + detection – **skal** laves før upload. Dialogen åbner i den mappe, der blev brugt sidst |
| **Pak alle…** | Én `.intunewin` pr. analyseret fil. Upload er stadig én app ad gangen |
| **Upload til Intune…** | Log på og opret Win32-appen (logo, context, detection, **supersedence**) |
| **Tilføj / Gem kommando** | Manuelle extra switche eller gem den redigerede linje |
| Brug online-switche | Viser den lokale og den online kommando. Den lokale linje ændres først, når du bekræfter |

---

## 2. Arbejdsgang

```mermaid
flowchart LR
  A[Tilføj installer] --> B[Analysér]
  B --> C[Silent-kommando]
  C --> S[Prøv i Sandbox]
  S --> E[Intune-pakke]
  C --> E[Intune-pakke]
  B --> D[WinGet og Chocolatey]
  D --> E[Intune-pakke]
  B --> F[System eller User]
  F --> E
  E --> G[Test i VM]
  G --> H[Upload til Intune]
```

Hele forløbet slutter med upload. Silent-kommandoen er et mellemtrin.

1. Tilføj filen og klik **Analysér**.
2. Læs den grønne silent-kommando. Ret den, eller tilføj extra switche, og klik **Gem kommando** / **Tilføj**.
3. **Prøv i Sandbox** er valgfri. Klik den for at køre kommandoen og detection-scriptet i Windows Sandbox. Denne pc ændres ikke. Du kan bygge pakken og uploade, mens testen kører.
4. Læs fanen **Online**, når den bliver udfyldt. En sikker lokal motor beholdes, hvis kataloget er uenigt. Et svagt lokalt gæt skiftes, når WinGet eller Chocolatey har et matchende produkt. Ved **none**, eller når det lokale gæt er svagt, læser InstallScout en Silent Install HQ-artikel og kan bruge den switch, når den matcher installeringsfamilien. Knappen åbner stadig kun en navnesøgning.
5. Åbn **Intune** og tjek **Install context** (System/User).
6. Lav **Intune-pakke** (lokal `.intunewin`). Test med `Invoke-AppDeployToolkit.exe`.
7. **Upload til Intune** – på en bred skærm står navn, kommando, kontekst og logo ved siden af afløsning og tildeling. Én Edge-profil vises; fold feltet ud for at vælge en anden. **Log på Intune**, **Log af**, **Annuller** og **Upload** står på samme række.

### Prøv i Windows Sandbox

**Prøv i Sandbox** er valgfri. Den viser, om silent-kommandoen faktisk installerer, uden at appen bliver liggende på denne pc. Knappen ligger under silent-kommandoen, og kun når Windows Sandbox er installeret. Start ikke Windows Sandbox manuelt, for så forbliver knappen grå. Du kan bygge Intune-pakken og uploade, mens testen kører. Resultatet kommer tilbage i dette vindue, når testen er færdig. Startsiden siger det samme i den korte introduktion.

![Git analyseret som Inno Setup. Prøv i Sandbox ligger under silent-kommandoen](images/02-lokal-analyse.png)

Sandbox kører silent-kommandoen og derefter det samme `Detection.ps1`, som Intune skal bruge. En besked i Sandbox viser afslutningskoden og om detection matchede. InstallScout viser det samme resultat i dette vindue. Luk Sandbox, når du er færdig. Lukker du den, før et resultat kommer tilbage, tændes **Prøv i Sandbox** igen, så du kan rette kommandoen og køre den igen. Dens disk kasseres.

Hvis installationen lykkes (0, 1707 eller 3010) og detection ikke matcher, læser Sandbox de poster i Apps og funktioner, der kom til eller ændrede sig. InstallScout viser navn, udgiver og version, og du kan vælge **Brug de felter**. Detection-scriptet bygges om med de felter. Pakkenavnet i Intune ændres ikke. Lav Intune-pakken igen, og kør **Prøv i Sandbox** igen. Den anden kørsel skal sige, at detection matchede. Når detection allerede matcher, rettes scriptet ikke.

Der kan kun køre én Windows Sandbox. Luk en åben Sandbox, før du prøver igen. Kommandoen skal stadig nævne denne installer. En pakkemappe — setup plus MSI, CAB eller en undermappe som installeren bruger — deles skrivebeskyttet, så Sandbox kan læse filerne og ikke kan skrive tilbage til denne pc. En fil direkte i Overførsler, Skrivebord, Dokumenter, OneDrive-roden, Temp eller brugerprofilen kopieres ind alene, også når mappen er flyttet. En undermappe der, for eksempel `Overførsler\PSADT - CutePDF`, tæller stadig som pakkemappe. Ligger pakkemappen på OneDrive eller et netværksdrev, kopieres den først til en lokal mappe. Inde i Sandbox slås Smart App Control fra, og installeren kopieres til sandboxens egen disk, før kommandoen kører. Sandbox har netværk, fordi nogle installere henter deres payload. På en pc med ledig RAM får den op til 8 GB hukommelse. Standardloftet er 4 GB.

En MSIX- eller AppX-kommando som `Add-AppxPackage` kører gennem PowerShell i sandboxen. Fejler installationen, står fejlteksten i resultatet. InstallScout læser også de frameworks, en MSIX eller MSIX-bundle afhænger af, for eksempel `Microsoft.WindowsAppRuntime.2`, og viser dem under noterne. En ny Sandbox og en Intune-enhed uden de frameworks fejler med `0x80073CF3`, så pak frameworks med appen eller installér dem først.

Analysen kører stadig ikke installeren. Sandbox er en særskilt test, og du starter den selv.

---

## 3. Lokal kontrol af switche

Lokal analyse kigger i binæren – markører, PE-sektioner, VersionInfo, MSI-egenskaber og tekst-switche i filen. Den vælger en motor (Inno, NSIS, InstallShield, MSI, Self Extractor, …) og bygger kommandoen ud fra den motors kendte silent-flag.

**Indre setup (udpakning)** sker lokalt og **uden at køre installeren**. Målet er silent-linjen (og filen i `Files\`) fra den payload, der faktisk installerer produktet.

| Situation | Hvad InstallScout gør |
|---|---|
| Wrapper: 7-Zip SFX, WinRAR SFX, IExpress, WiX Burn, InstallShield, Advanced Installer, Self Extractor | Leder efter ZIP, indlejret MSI, CAB og 7z (medfølgende `7za`) |
| Ukendt motor eller meget lav sikkerhed | Samme billige udpakning (ZIP / MSI / CAB / 7z) |
| Rene motorer: Inno, NSIS, Squirrel, DDPM, Wacom, Chrome, Python, … | Pakker **ikke** ud – den ydre EXE har allerede den rigtige dialect |
| Self Extractor **med** ydre silent-flag (`/sAll`, `--silent`, `/silent`) | Beholder den ydre kommando (typisk Adobe-stil `/sAll /rs /rps /msi /quiet`) |
| Self Extractor **uden** de flag | Bruger den indre setup, når den findes (ofte en MSI) |

Installeren køres aldrig for at pakke ud. Store vendor-SFX’er udtrækkes derfor ikke bare for at bekræfte et `/sAll`, der allerede står i filen.

**Hvad du skal kigge efter**

- **Motor + sikkerhed** – 75 %+ er typisk brugbart. Under ~40 % skal du læse bevis-fanen.
- **Anbefalet silent install** – den kommando, PSADT og Intune bruger.
- **Fundne switche** – rå flag, der faktisk står i filen.
- **Bevis og noter** – hvorfor motoren blev valgt, og faldgruber (fx at `/S` ikke virker på Inno).

### Forventet træfsikkerhed

Tallene er et skøn for en typisk Intune-kø: MSI, Inno, NSIS, InstallShield, WiX Burn og kendte leverandør-exe’er. De gælder det første resultat, før kommandoen rettes. InstallScout måler ikke, om pakken eller detection lykkedes.

- Pakken installerer silent i omkring **80 %** af tilfældene.
- Detection rammer derefter omkring **75 %** af de installationer, der lykkedes.
- Begge dele lykkes på første forsøg i omkring **60–65 %** af tilfældene.

| Klasse | Silent install | Detection efter en installation, der lykkedes |
|---|---|---|
| MSI og WiX MSI | omkring 95 % | omkring 95 % |
| Inno, Advanced Installer, WiX Burn | omkring 85 % | omkring 75 % |
| NSIS og Self Extractor med kendte flag | omkring 75 % | omkring 70 % |
| InstallShield | omkring 60 % | omkring 70 % |
| Squirrel, ClickOnce, Qt, ukendt exe | omkring 35 % | omkring 40 % i Sandbox, lavere i Intune |

MSI bærer pakke-tallet. `msiexec /qn` er stabilt, og detection bruger product code. InstallScript uden en optaget `setup.iss`, egne dialoger, og en exe hvis navn under Apps og funktioner afviger fra filen, trækker tallet ned.

Detection er det smallere trin for en exe. Den kræver navn, udgiver og version på samme tid. Filens version er ofte mere præcis end `DisplayVersion`, så scriptet kan melde appen som fraværende efter en installation, der lykkedes. En bruger-installation kan bestå i Windows Sandbox og stadig fejle i Intune, fordi detection kører som SYSTEM og læser den kontos HKCU.

Under cirka 40 % sikkerhed er pakken et udkast. Træfsikkerheden ligger der nærmere en tredjedel.

### Eksempel: Git (Inno Setup)

![Git analyseret som Inno Setup. Prøv i Sandbox ligger under silent-kommandoen](images/02-lokal-analyse.png)

Her er den lokale konklusion:

```text
Motor: Inno Setup · sikkerhed 95 %
"C:\pkg\Git-2.51.0-64-bit.exe" /VERYSILENT /NORESTART /SUPPRESSMSGBOXES /SP-
```

Inno bruger **ikke** `/S`. Det står i noterne. Kommandoer-fanen viser også PowerShell-varianten.

### Eksempel: Java 8 (InstallShield + indlejret MSI)

Java Platform SE 8 detekteres som InstallShield. Silent-linjen bliver:

```text
jre-8u491-windows-x64.exe /s
```

Oracles Java-installer ligner InstallShield, men tager `/s` alene. `/s /v"/qn"` gav exit -80 i en Sandbox-test af `jre-8u491`, så InstallScout anbefaler kun `/s` til Oracle Java. Andre InstallShield-filer får stadig `/s /v"/qn"`, hvor `/v"/qn"` sendes videre til den indlejrede MSI.

I PSADT-pakken startes en InstallShield-linje med anførselstegn via `cmd /d /s /c`, så `/v"/qn"` bevares. Pakken hæver sig selv, hvis den ikke allerede kører som administrator. Intune som SYSTEM er allerede administrator og springer det over.

### Eksempel: vendor Self Extractor (Adobe og andre)

`FileDescription` / `ProductName` **Self Extractor** er en vendor-wrapper-klasse, ikke et produkt. Adobe, Lenovo og andre bruger samme etiket.

- Hvis `/sAll` eller `/rps` står i filen, bliver linjen `"fil.exe" /sAll /rs /rps /msi /quiet`.
- Hvis `--silent` eller `/silent` står i filen, bruges den dialect i stedet.
- Hvis der ikke er et ydre silent-flag, udpakkes den indre MSI/EXE, og de switche bruges.
- Hvis arkivet indeholder to eller flere MSI-filer med forskellige produktnavne, beholdes den ydre fil. En af MSI-filerne er en komponent, ikke hele produktet. Citrix Receiver og Citrix Workspace bruger `"fil.exe" /silent`. Når pakkens eget manifest siger per-user, bliver context User. Kopier af samme produkt, til sprog eller arkitektur, er ikke komponenter. Så bruger InstallScout den indre MSI. ipvision Connect installeres fra `softphone_x64.msi`.
- UI kan stadig vise *Adobe Self Extractor* som motor-navn (fra VersionInfo). **Produktet** til Intune og online-søgning er det rigtige navn eller filstammen (`AcroRdrDC`), ikke wrapper-etiketten.

**Andre typiske lokale defaults**

| Motor | Silent |
|---|---|
| MSI / WiX | `msiexec /i fil.msi /qn` |
| NSIS | `/S` (stort S) |
| Advanced Installer | `/exenoui /qn` |
| WiX Burn | `/quiet` |
| 7-Zip SFX / Wacom | `/s` |
| Self Extractor | `/sAll …` (uninstall `/uninst`) eller høstet `--silent` / `/silent` |
| DDPM | `/Silent` (ikke InstallShield `/s /v"/qn"`) |

`/install` sættes ikke på. Det er allerede standardhandlingen for WiX Burn. `/norestart` sættes heller ikke på. Inno Setup beholder sin egen `/NORESTART`. Skriv `/norestart` under **Ekstra switche**, hvis en stille installation ikke må genstarte pc'en.

### Manuelle switche

Den grønne linje er **redigerbar**. Under den ligger **Ekstra switche**, **Tilføj** og **Gem kommando**.

![Ekstra switche-felt, Tilføj og Gem kommando under silent-linjen](images/08-manuelle-switche.png)

- Ret hele kommandoen og klik **Gem kommando** (eller Enter). Linjen ombrydes, så en lang kommando bliver synlig.
- Skriv kun de extra flag i **Ekstra switche**, fx `/LOG=C:\logs\app.log` eller `ALLUSERS=1`, og klik **Tilføj**. Stien til installeren røres ikke.
- **Foreslåede switche** vises under feltet, når filen eller motoren har valgfrie flag. Hver linje har en kort beskrivelse. Sæt flueben for at tage switchen med i kommandoen, og fjern det for at tage den ud. Logi Options+ `/analytics no` og `/sso no` er eksempler på flag læst i installeren; Inno `/LOG` og MSI `ALLUSERS=1` er eksempler, der følger motoren.

![Foreslåede switche. Sæt flueben for at tage switchen med i kommandoen. Her er /analytics no valgt](images/11-foreslaaede-switche.png)

- Ændringer gemmes også, når du pakker, kopierer eller tjekker online.
- Hvis kommandoen ændres, står der **Byg igen** på filen, og **Upload til Intune** bliver grå, indtil pakken er lavet igen.
- ClickOnce viser, at der ikke er en pålidelig stille kommando. InstallShield viser, at ældre InstallScript kan kræve en optaget `setup.iss`. InstallScout kører ikke installeren og optager ikke filen.

---

## 4. Online kontrol af switche

**Analysér** slår produktet op i WinGet og Chocolatey, når det lokale resultat er vist:

- WinGet (winget.run + `winget.exe` på maskinen)
- Chocolatey Community

**Silent Install HQ** læses, når WinGet og Chocolatey ikke har en brugbar switch, eller det lokale gæt er svagt (under 75 %). InstallScout henter én artikel for produktnavnet og kan erstatte det svage gæt, når switchen matcher installeringsfamilien (Inno, NSIS, InstallShield, Burn, Advanced Installer eller MSI). En sikker lokal motor beholdes. En ukendt motor vises, men bruges ikke. Installer-filen **uploades ikke**. Knappen **Silent Install HQ** åbner stadig kun en navnesøgning på [silentinstallhq.com](https://silentinstallhq.com/).

Der sendes **kun produktnavn og vendor** – ikke installer-filen.

Søgningen bruger både det lange produktnavn og katalognavne. Wrapper-etiketter strippes, så WinGet ikke slås op på *Adobe Self Extractor*. Kompakte filnavne udvides til navne, katalogerne faktisk indekserer:

| I filen | Online-søgning |
|---|---|
| *Java Platform SE 8 U491* | **Java 8** (`Oracle.JavaRuntimeEnvironment`) |
| *Adobe Self Extractor* + `AcroRdrDC….exe` | **Acrobat Reader** |
| `GoogleChromeStandaloneEnterprise64.exe` | **Google Chrome** |
| `npp.8.6.Installer.x64.exe` | **Notepad++** |

Fanen **Online** viser et resultat:

| Resultat | Betydning |
|---|---|
| **match** | Samme installer-familie (Inno, MSI, NSIS, …) |
| **partial** | Nogle flag overlapper |
| **conflict** | Anden familie – læs kilderne, test i VM |
| **none** | Ingen træffer (fx intern/unavngivet pakke) |
| **error** | Netværk eller kildefejl |

### Eksempel: Git – lokal og online enige

![Online-fane: match på Git fra winget.exe og Chocolatey](images/03-online-kontrol.png)

```text
Søgning: Git
Resultat: match
Online silent-switche matcher (inno): /VERYSILENT /NORESTART /SUPPRESSMSGBOXES /SP-

Lokale switche: /VERYSILENT /NORESTART /SUPPRESSMSGBOXES /SP-

winget.exe: Git.Git
Chocolatey: git
```

Her kan du trygt beholde den lokale kommando.

### Eksempel: Java – kataloget er grovere end filen

Online finder **Java 8** med `/S`. Lokalt er InstallShield `/s /v"/qn"`. Begge kan være “stille nok”, men den lokale linje er mere præcis til *denne* Oracle-wrapper.

- Behold lokale switche, når de matcher motoren i filen.
- Brug **Brug online-switche**, hvis den lokale motor er usikker, og kataloget er tydeligt (som Git/Inno). Dialogen viser begge linjer. Ingenting erstattes, før du bekræfter.
- Lav Intune-pakken **igen**, hvis du overskriver kommandoen.

Kataloger kan tage fejl (forkert udgave, OpenJDK i stedet for Oracle). Test altid i en VM.

---

## 5. User- vs system-context

Intune Win32 skal køre som **system** eller **user**. Forkert valg giver “installed” for den forkerte konto, manglende Program Files-filer eller detection der aldrig rammer.

InstallScout udleder context automatisk og viser den på **Intune**-fanen, i `Intune.txt` og i Upload til Intune-dialogen. Du kan overstyre ved upload.

```mermaid
flowchart TD
  A[Analyse] --> B{Squirrel?}
  B -->|ja| U[User]
  A --> C{Note: per-user?}
  C -->|ja| U
  A --> D{ALLUSERS=0 eller AppData i args?}
  D -->|ja| U
  A --> E{ALLUSERS=1?}
  E -->|ja| S[System]
  A --> F{MSI / InstallShield / Advanced Installer / WiX / Wacom / MSIX?}
  F -->|ja| S
  A --> G[Inno, NSIS, 7-Zip SFX uden per-user-markør]
  G --> S
```

Stien til installeren under `%LOCALAPPDATA%\Temp` tæller **ikke** som user-context – kun argumenterne efter filstien.

### Standard: System (maskininstallation)

De fleste virksomheds-Win32-pakker skal køre som system: MSI med `ALLUSERS=1`, InstallShield, Advanced Installer, Inno/NSIS uden per-user-flag.

![Java/InstallShield på fanen Package. Install context er system](images/04-intune-system-context.png)

```text
Install context
System
InstallShield er typisk maskininstallation og kræver system context.

Minimum operating system     Windows 10 22H2
Installation time required   60
Device restart behavior      No specific action
```

Samme standardfelter bruges ved upload til Intune.

### Undtagelsen: User (per-bruger)

Squirrel (Slack, flere Electron-apps), `InstallAllUsers=0` / `ALLUSERS=0`, eller installation der eksplicit peger på AppData.

![Slack/Squirrel på fanen Package. Install context er user](images/05-intune-user-context.png)

```text
Install context
User
Squirrel/per-user-installere lægger filer i AppData og skal køre i user context.
```

I **Upload til Intune** er System/User forhåndsvalgt, men du kan skifte, hvis du kender pakken bedre end automatikken.

**Hvorfor det betyder noget**

| Context | Typisk mål | Detection |
|---|---|---|
| System | `C:\Program Files`, HKLM Uninstall | Maskin-ARP / MSI ProductCode |
| User | `%LOCALAPPDATA%`, HKCU Uninstall | Brugerens Uninstall-nøgle – virker ikke, hvis appen kører som system |

---

## 6. Upload til Intune

Upload er et **to-trins løb**: først en lokal `.intunewin`, derefter **Upload til Intune**. Programmet uploader den pakke, du allerede har gemt – den pakker ikke forfra ved upload.

```text
Analysér  →  Intune-pakke… (lokal .intunewin)  →  Upload til Intune… (Graph-upload)
```

Det, der lander i Intune, er en Win32-app med:

- install- og uninstall-kommando (`Invoke-AppDeployToolkit.exe … Silent`)
- custom detection-script (`Detection.ps1`, 64-bit PowerShell). Se **Detection** nedenfor.
- **Install context** (System eller User – forhåndsudfyldt, kan overstyres)
- **App-logo** (`largeIcon` i Company Portal – fra EXE, MSI, MSIX, fil eller udklipsholder)
- Minimum OS **Windows 10 22H2**, **60** minutter, genstart **No specific action**

### Trin 1 – lokal Intune-pakke

**Intune-pakke…** åbner i den mappe, der blev brugt sidst. Den gemmer:

| Fil | Indhold |
|---|---|
| `*.intunewin` | Krypteret Win32-indhold (samme format som Microsoft Win32 Content Prep) |
| PSADT-kilde | `Invoke-AppDeployToolkit.exe` + script + `Files\` |
| `Intune.txt` | Felter til portalen |
| `Detection.ps1` | Custom detection |

**Pak alle…** skriver én `.intunewin` pr. analyseret fil i samme mappe. En fil, der ikke er analyseret, springes over. Upload er stadig én app ad gangen. Bagefter står der **Pakket** på den valgte række.

### Detection

Intune regner appen som installeret, når `Detection.ps1` afslutter med kode 0 og skriver en linje til STDOUT. Tomt output betyder ikke installeret. Scriptet kaster ikke en fejl. Samme regler gælder for alle leverandører.

| Det installeren har | Det der matches |
|---|---|
| Product code (MSI, eller en GUID i afinstallationskommandoen) | Den kode i afinstallationsregistret, og versionen |
| EXE uden product code | Visningsnavn, udgiver og version |
| MSIX | Pakkenavn, og versionen når den kendes |

- **Navn.** Afinstallationsnavnet må være produktet uden et efterstillet Installer, Setup, Bootstrapper eller Driver. `Logi Options+ Installer` matcher `Logi Options+`. `Wacom Tablet Driver` matcher `Wacom Tablet`. Nøglens navn tæller også. Et generisk restord som Advanced bruges ikke som navn.
- **Udgiver.** Selskabsendelser ignoreres, så `Logitech, Inc.` matcher `Logitech`, og `Microsoft Corporation` matcher `Microsoft`.
- **Version.** Når installeren har en version, skal `DisplayVersion` være den samme eller nyere. Sammenligningen er numerisk. For en installer på `2.7.961922` tæller den version og `2.8.1`; `2.6` gør ikke. `2.8.1` er kun et eksempel på sammenligningen. En bindestregsrevision som `6.4.14-1` er også opfyldt af `6.4.14`. Hvis der ikke blev læst en version, kræves version ikke. En nøgle der hedder produktet, tæller stadig, når de felter aldrig blev skrevet.
- Product code prøves først. Når den mangler, bruges navn, udgiver og version. Både maskinens og brugerens afinstallationsnøgler læses.

Indtil pakken findes for den valgte fil, er **Upload til Intune** grå. Når pakken er gemt, bliver knappen aktiv:

![Upload til Intune er aktiv, når der findes en lokal .intunewin](images/06-intune-pakke-klar.png)

Test kilden før upload:

```powershell
.\Invoke-AppDeployToolkit.exe -DeploymentType Install -DeployMode Silent
```

### Trin 2 – Upload til Intune

Klik **Upload til Intune…**. På en bred skærm har dialogen to kolonner: navn, kommandoer, kontekst og logo til venstre, supersedence og tildeling til højre. På en smal skærm er der én kolonne, og indholdet kan scrolles. Nederst vises én Edge-profil. Fold feltet ud for at vælge en anden. **Log på Intune**, **Log af**, **Annuller** og **Upload** står på samme række.

![Upload til Intune med app-logo, Vælg fil, Indsæt og Fjern](images/09-send-logo.png)

**Logo**

- InstallScout henter logoet fra EXE’en, fra MSI’ens Icon-tabel, fra MSIX/AppX-pakkens logo, eller fra `logo.png` / `icon.ico` ved siden af filen.
- **Vælg fil…** – PNG, JPEG, ICO, GIF eller BMP.
- **Indsæt** (Ctrl+V) – billede eller fil fra udklipsholderen.
- **Fjern** – upload uden logo.
- Har pakken intet ikon, så brug fil eller indsæt.

**I dialogen**

1. Ret **Navn i Intune**, hvis det fundne navn ikke skal stå i Company Portal. Versionen bliver i Display version.
2. Tjek install, uninstall og detection-opsummering.
3. Bekræft **Install context** (System/User). Skift kun hvis du kender pakken bedre.
4. Tjek **app-logo** (preview). Overstyr med fil eller indsæt, hvis automatikken rammer forkert.
5. Tenant og Client ID kan stå tomme: da bruges *organizations* og Microsoft Graph PowerShell. InstallScout opretter **ikke** en Entra-app.
6. Feltet **Edge-profil til login** viser den valgte profil. Arbejdsprofilen vælges, når den kan genkendes. Fold listen ud for at vælge en anden.
7. **Log på Intune** – browser-login (PKCE, localhost) i den valgte Edge-profil. Device code bruges ikke, fordi Conditional Access ofte blokerer det. **Log af** sletter den gemte session på denne pc.
8. Efter login: vælg evt. **supersedence** (se nedenfor). Ingenting vælges automatisk.
9. **Tildeling** står på **Tildel ikke**. **Tildel** vælger Required eller Available, og All devices, All users eller én gruppe. Et filter kan sættes til Include eller Exclude, når tenanten har Windows-filtre. Når en app er valgt under supersedence, kan **Brug samme tildelinger som den app, der afløses** kopiere dens tildelinger. Den sidst valgte gruppe huskes.
10. **Upload** – opretter appen, uploader `.intunewin`, sætter detection, logo, evt. supersedence og evt. tildeling. Statuslinjen viser fremdrift. Fejler tildelingen, bliver appen stående.

### Supersedence

I **Upload til Intune** kan den nye Win32-app afløse ældre versioner i tenant – samme funktion som *Supersedence* i Intune-portalen.

Vent til status er **Logget på som …**, ikke kun at Edge-profilen er åbnet. Først da slår InstallScout Win32-apps op. Søget bruger **produktnavnet** (`startswith` på `displayName`), ikke hele Win32-kataloget. Listen viser apps, der ligner navnet – fx *Git 2.50.0* når du sender *Git 2.51.0*. Samme vendor med et andet produkt kommer typisk ikke med.

![Upload til Intune: supersedence-liste med Git 2.50.0 valgt og Update](images/10-supersedence.png)

- Ingenting vælges automatisk. Markér med Ctrl+klik (højst **10** – Intunes grænse).
- **Update** (standard) – installer den nye uden at afinstallere den gamle først.
- **Replace** – afinstallér den gamle, installer derefter den nye.
- Relationerne skrives først, når den nye app er oprettet (Graph `updateRelationships`).
- Hvis supersedence fejler, bliver den nye app stående. Dialogen viser hvilke apps der blev superseded, eller fejlen. Du kan sætte relationen i portalen bagefter.

```powershell
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --supersede update
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --supersede replace --supersede-id <app-guid>
```

`--supersede update|replace` matcher på produktnavnet som i GUI. `--supersede-id` kan gentages, hvis du kender Intune-app-id’et.

Efter succes åbnes et link til appen i Intune-portalen.

**Hvad Graph skriver på appen**

| Felt | Værdi |
|---|---|
| App-type | Win32 (`win32LobApp`) |
| Install command | `.\Invoke-AppDeployToolkit.exe -DeploymentType Install -DeployMode Silent` |
| Uninstall command | `.\Invoke-AppDeployToolkit.exe -DeploymentType Uninstall -DeployMode Silent` |
| Detection | PowerShell-script, ikke 32-bit, uden signaturkrav |
| runAsAccount | `system` eller `user` |
| Minimum OS | Windows 10 22H2 |
| Max runtime | 60 minutter |
| Restart | No specific action (`suppress`) |
| Logo | `largeIcon` (PNG/JPEG fra EXE, MSI, MSIX, fil eller udklipsholder) |
| Supersedence | Valgfrit: **Update** eller **Replace** mod op til 10 ældre Win32-apps |

### Nyt layout (beta)

Vinduet findes i to layouts. Det **nye layout** åbner som standard. Det er kun på engelsk, med de samme funktioner i et roligere design. Tandhjulet **⚙** har **Switch to the classic layout (Danish and English)**. Det klassiske vindue findes på dansk og engelsk, og **Prøv det nye layout** øverst til højre fører tilbage. Et tidligere valg af det klassiske vindue åbner ikke det gamle layout. Et valg bagefter i tandhjulet huskes, og åbne filer følger med over skiftet.

### Opdateringer til tredjepartsprogrammer (beta)

> **Beta.** Matchning, download, pakning og upload er afprøvet, men funktionen er ny. Kontrollér de første pakker selv, tildel dem en pilotgruppe, før de rulles bredt ud, og bekræft gæt med **Sæt pakke-ID…**. Den automatiske supersedence-kæde er dækket af tests, men er endnu ikke kørt mod en rigtig tenant.

Programmer som Git, 7-Zip, Notepad++ og Firefox kræver en ny Win32-app, hver gang leverandøren udgiver en version. **Update check for third-party apps (beta)…** i tandhjulet **⚙** finder dem, der er bagud, og bygger opdateringen.

![Tandhjulsmenuen, med Update check for third-party apps (beta) fremhævet](images/12-opdateringstjek-menu.png)

![Opdateringer til tredjepartsprogrammer (beta): Git og Notepad++ er bagud, ClickShare er bagud, men skal hentes manuelt, 7-Zip er opdateret](images/13-opdateringstjek.png)

0. **Log på Intune** – øverst i vinduet. Den viser den loggede konto eller *Ikke logget på*. Vælg Edge-profilen til Microsoft-login, og skriv en tenant, hvis du ikke bruger `organizations`. **Tjek Intune** logger selv på, når det er nødvendigt, med de samme valg.
1. **Tjek Intune** – logger på, læser dine Win32-apps med visningsversion og samler versioner af samme produkt (*Git 2.40.0* og *Git 2.45.0* er ét produkt). Apps med forskellige navne bliver også én række, når de peger på samme pakke, fx *Java 8* og *Java 8 Update 491*. Rækken viser den nyeste version i Intune. Ligger en ældre app der stadig, står navnet i status. Hvert produkt matches mod en WinGet-pakke, og den nyeste version vises ved siden af din. Listen over alle WinGet-pakker hentes en gang i døgnet og matches på denne pc, så der ikke skal bruges en søgetjeneste, og `winget.exe` ikke behøver at være installeret. Vinduet viser produkter med en WinGet-pakke, også dem der allerede er opdateret. Produkter uden en WinGet-pakke er skjult. Sæt flueben i **Vis produkter uden en WinGet-pakke** for at se dem. Kun produktnavne slås op.
2. Matchet er et gæt ud fra navn og udgiver, og listen skriver **(gæt)**. **Sæt pakke-ID…** bekræfter det. Skriv et WinGet-ID som `Git.Git`, eller `choco:clickshare-desktop` for Chocolatey. InstallScout husker valget. Et tomt ID glemmer det. En bekræftet Chocolatey-pakke bliver på listen. For at knytte et skjult produkt: vis produkterne uden WinGet-pakke, markér rækken, og sæt pakke-ID.
3. **Byg opdatering** – henter installeren fra manifestet og kontrollerer dens **SHA256**. En fil, der ikke passer, bliver slettet, og der bygges ikke noget. Manifestet giver også silent-switche, det præcise navn og den udgiver, som *Apps og funktioner* viser, versionen og MSI-produktkoden. Detection passer dermed til produktet i stedet for et gæt. Pakken skrives til din Intune-mappe. Downloaden ligger i undermappen `_winget`.
4. **Bed brugerne lukke disse programmer** – valgfrit. Skriv navne som `git, code`. Install command kører så med `-DeployMode Auto`: en dialog, når nogen er logget på, og silent, når ingen er. Brugerne kan udsætte i op til tre dage, og de bliver spurgt igen efter fire timer. Derefter lukkes programmerne efter en nedtælling på ti minutter. Appen får også returkoden `1602` som *retry*, så en udsættelse ikke tæller som en mislykket installation. Uden navne er pakken silent som før.
5. **Test opgradering i Sandbox** – installerer den version, Intune har nu (forrige WinGet-version, når den er væk; består dens download ikke SHA256-kontrollen, fordi leverandøren har udskiftet filen, prøves de næste ældre versioner, højst tre), derefter den nye, og kører det nye detection-script før og efter. Detection skal sige *ikke installeret* først og *installeret* til sidst. Resultatet navngiver problemet: den gamle version blev ikke installeret, detection er for løs (Intune ville aldrig opdatere), opgraderingen fejlede, eller detection finder ikke den nye version (Intune ville blive ved med at geninstallere).
6. **Upload og supersede…** – logger på, spørger om tildeling, uploader appen og superseder de tidligere versioner i samme produktgruppe som **Update**, højst 10. Tildelingen er den samme som ved en almindelig upload.

Grænser:

- Kun WinGet-pakker med én silent installerfil kan bygges: MSI, EXE (Inno, NSIS, WiX Burn og andre), MSIX eller en ZIP, hvor manifestet udpeger setup-filen indeni (Adobe Acrobat Pro er et eksempel). ZIP-filen kontrolleres mod sin SHA256 og pakkes ud, og hele mappen kommer med i pakken, fordi sådan en setup skal bruge de øvrige filer ved siden af. Selve ZIP-filen gemmes ikke. Portable-pakker og Store-pakker afvises med en besked.
- Chocolatey er mest en kilde til den nyeste version. En Chocolatey-pakke kan kun bygges, når dens installscript henter én MSI, EXE eller MSIX fra en https-adresse og angiver en SHA256. Pakker, der har installeren inde i selve pakken, pakker en zip ud eller regner adressen ud i kode, afvises med årsagen. Hent i stedet installeren hos leverandøren og træk den ind i InstallScout.
- Manifestets hash kan halte efter en leverandør, der har udskiftet filen på stedet. Downloaden bliver så afvist, og det er meningen.
- WinGet-manifester læses fra GitHub, som tillader omkring 60 anonyme kald i timen. Versionslister gemmes i seks timer. Sæt miljøvariablen `GITHUB_TOKEN` for mere.
- Intet bliver installeret på denne pc. Den nye app tildeles kun, når du vælger en tildeling ved upload.
- En række med **Opdatering findes (manuelt)** har en nyere version, men installeren kan ikke bygges her, fx fordi en Chocolatey-pakke har installeren inde i selve pakken. Markér rækken for at se hvorfor, hent installeren hos leverandøren, og læg den i InstallScout.
- Læsning af Win32-apps kræver samme Graph-login som upload. At læse tenanten ændrer ikke noget.

```powershell
.\InstallScoutPortable.exe --cli --outdated
.\InstallScoutPortable.exe --cli --outdated --only git --map "Git=Git.Git"
.\InstallScoutPortable.exe --cli --winget Git.Git --intune C:\out\intune
.\InstallScoutPortable.exe --cli --winget Git.Git --intune C:\out\intune --close-apps git --upgrade-test --publish-intune
```

### PSADT-pakke uden Intune

**PSADT-pakke…** er den samme kilde uden `.intunewin` – nyttig til VM-test, før du pakker til Intune.

### Expert: ret PSADT-pakken før upload

Til avancerede brugere. Åbn **Mere** (klassisk) eller tandhjulet **⚙** (nyt layout), og sæt hak ved **Expert: ret PSADT-pakken før upload**. Indstillingen er slået fra som standard og huskes.

Når den er slået til, kan du rette pakkemappen i din egen editor (for eksempel VS Code), efter pakken er bygget:

1. Byg pakken som sædvanligt.
2. **Åbn pakkemappen** og ret, hvad du har brug for: `Invoke-AppDeployToolkit.ps1`, `Config`, `Strings`, `SupportFiles`, logoet og så videre. **Ret detection-script** åbner detection-filen ved siden af `.intunewin`.
3. **Pak .intunewin igen** pakker mappen, som den ser ud nu. Upload gør det for dig, hvis mappen er ændret efter sidste pakning.
4. Upload som sædvanligt. Det er den rettede pakke og det rettede detection-script, der sendes. Programmet nævner de ændrede filer før upload og beder dig bekræfte.

Statuslinjen under **Expert** opdateres, når du kommer tilbage til vinduet fra din editor. **Tjek for ændringer** læser mappen igen manuelt.

Hvis du bygger pakken forfra, advarer programmet først, når mappen er rettet manuelt, fordi de genererede filer skrives igen. Filer, du selv har lagt i mappen, bliver liggende. Programmet følger rettelserne med en lille `.InstallScout.json` ved siden af `.intunewin`. Den indeholder kun hashes. Installationsfilen i `Files` sammenlignes på størrelse.

Hvis du ændrer installationsfilens navn, produktkode eller programnavn manuelt, kan install-, uninstall- eller detection-kommandoen blive forkert. Tjek detection-scriptet efter en sådan ændring.

### Kommandolinje-upload

```powershell
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --icon .\logo.png
```

`--publish-intune` kræver `--intune` (lokal pakke først), ligesom i GUI. Uden `--icon` trækkes logoet fra EXE, MSI eller MSIX, hvis pakken har et.

### Login og rettigheder

Login åbner i browseren med PKCE. Device code bruges ikke.

Windows DPAPI krypterer access-token og refresh-token for den aktuelle Windows-bruger i `%LOCALAPPDATA%\InstallScout\graph.json`. Den gemte session er bundet til den valgte tenant og det valgte Client ID. Et andet par genbruger den ikke. En tokenfil i klartekst fra en ældre version slettes og kan ikke bruges. Log af sletter filen. Afinstallation sletter den også og lader de øvrige filer i mappen blive.

- Windows 10 eller 11. Opslag af switche og en lokal pakke kræver ikke Azure.
- Microsoft Edge. Login åbner i en Edge-profil.
- En konto der kan oprette Win32-apps: Entra-rollen **Intune Administrator**, eller Intune-rollen **Application Manager**. En brugerdefineret rolle med de samme app-rettigheder dur også.
- Admin-consent i tenant for `DeviceManagementApps.ReadWrite.All`.
- Standard Client ID: Microsoft Graph PowerShell (`14d82eec-204b-4c2f-b7e8-296a70dab67e`). InstallScout opretter ikke en app-registrering.
- Conditional Access kan stadig blokere. IT kan oprette en public client med redirect `http://localhost` og sætte Client ID i dialogen.

---

## 7. Kommandolinje

`InstallScoutPortable.exe` uden argumenter åbner GUI. Til scripts:

```powershell
# Lokal analyse
.\InstallScoutPortable.exe --cli "C:\installers\Git-64-bit.exe"

# Lokal + online
.\InstallScoutPortable.exe --cli "C:\installers\jre-8u491-windows-x64.exe" --online

# Silent Install HQ (navnesøgning i browseren; uploader ikke filen)
.\InstallScoutPortable.exe --cli "C:\installers\DDPM-Setup.exe" --sihq

# JSON
.\InstallScoutPortable.exe --cli .\setup.exe --json --out .\analyse.json

# Extra switche
.\InstallScoutPortable.exe --cli .\setup.exe --switches "/LOG=C:\logs\app.log"

# Lokal Intune-pakke
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune

# Pakke + upload + logo (kræver --intune)
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --icon .\logo.png

# Upload og supersede matchende Win32-apps
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --supersede update
```

Fra kilde: `python -m installscout` med de samme flag.

---

## 8. Understøttede motorer

MSI, Inno Setup, NSIS, InstallShield, WiX Burn, Advanced Installer, InstallAware, BitRock, Squirrel, Wise, install4j, Qt Installer, 7-Zip SFX, Wacom, WinRAR SFX, IExpress, Self Extractor, DDPM, MSIX/AppX, ClickOnce.

Ukendt motor: kig i **Fundne switche** og **Bevis**. Analysér spørger også WinGet og Chocolatey og bruger det hit, når det lokale gæt er svagt. Wrappers og ukendte EXE’er udpakkes lokalt først, så en indre MSI kan erstatte *Unknown 15 %*.

---

## 9. Grænser

- **Om…** tjekker GitHub for en nyere udgivelse. Knappen viser **Om · Opdatering** i rav, når der findes én. **Download opdatering** åbner den nyeste udgivelse.
- Downloadet er **ikke codesigned**. Windows eller virksomhedens sikkerhed kan advare eller blokere det. Vælg Behold / Kør alligevel, bed IT om at tillade filen, eller prøv den i en VM eller Windows Sandbox uden de politikker.
- Analysen **installerer ikke** noget. Udpakning kører aldrig installeren. **Prøv i Sandbox** er den test, der kører den, og kun inde i Windows Sandbox.
- En medfølgende 7-Zip Extra `7za` bruges til indre 7z-payloads, så system-7-Zip ikke er påkrævet.
- Online-kataloger kender ofte et andet navn eller en nyere build end din fil. Wrapper-VersionInfo (*Self Extractor*) er ikke et katalogprodukt.
- Context er et kvalificeret gæt. Overstyr i Upload til Intune, hvis du ved bedre.
- Intune-upload kræver Graph-rettighed og kan ramme Conditional Access.
- Binære installere sendes ikke på nettet ved online-tjek.
- Upload til Intune er inaktiv, indtil der findes en lokal `.intunewin` for den valgte fil.
- En pakke uden ikon har intet logo. Brug **Vælg fil…** eller **Indsæt**.
- Manuelle switche overskriver den anbefalede linje i PSADT. Prøv den i Sandbox, eller test pakken i en VM.
- Supersedence-listen vises først, når login er færdig (*Logget på som …*).
- Hvis supersedence fejler, ligger den nye Win32-app stadig i Intune.
