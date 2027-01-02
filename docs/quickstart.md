# InstallScout – quick start

Version **1.10.14**. Fra en installer til en Win32-app i Intune. Programmet kører ikke installeren.

Den fulde vejledning er [vejledning.md](vejledning.md). [Find silent-switchene](find-silent-switche.md). Motorer, CLI og Graph står i [reference.md](reference.md). PDF: [InstallScout-quickstart.pdf](InstallScout-quickstart.pdf?v=1.10.14-walk).

## 1. Start

Dobbeltklik `InstallScoutPortable.exe`. Der skal ikke installeres noget. Vinduet, der åbner, er på engelsk. Dansk findes i det klassiske layout via tandhjulet **⚙**. Træk en installer ind på vinduet, brug **Add files…**, eller klik **Search WinGet…**. Søgningen henter installationsfilen, kontrollerer SHA256 og analyserer den. Sandbox, Intune-pakken og upload virker derefter som for en lokal fil.

Downloadet er **ikke codesigned**. Windows eller virksomhedens sikkerhed kan advare eller blokere det. Vælg Behold / Kør alligevel, bed IT om at tillade filen, eller prøv den i en VM eller Windows Sandbox uden de politikker.

Ved start sendes et anonymt kald til Aptabase i EU (`eu.aptabase.com`) med version og sprog. Når vinduet åbner, sendes et kald mere, som kun siger, om det er det klassiske eller det nye layout. Filnavne og stier sendes ikke. `INSTALLSCOUT_USAGE=0` slår kaldet fra.

Vil du have den i Start-menuen, så kør `portable\Install.bat`. Den portable exe bliver liggende og kan stadig kopieres for sig selv.

## 2. Analysér

1. **Tilføj filer…** og vælg en EXE, MSI, MSIX eller APPX.
2. Klik **Analysér**.

Den grønne kommando ombrydes over tre linjer. Fillisten farver sikkerheden og viser **Analyseret**, **Pakket** eller **Byg igen**. Under kommandoen kan der ligge **Foreslåede switche**. Sæt flueben for at tage en switch med, og fjern det for at tage den ud. `/install` og `/norestart` sættes ikke på automatisk. Inno beholder `/NORESTART`.

Ret linjen, eller skriv et ekstra flag under **Ekstra switche** og klik **Tilføj**. **Prøv i Sandbox** er valgfri og vises kun, når Windows Sandbox er installeret. Den kører silent-kommandoen og detection-scriptet uden at installere på denne pc. Du kan bygge pakken og uploade, mens testen kører.

## 3. Pak

Klik **Intune-pakke…** og vælg en mappe. Dialogen åbner i den mappe, der blev brugt sidst. Der gemmes en `.intunewin`, PSADT-kilden og `Detection.ps1`. **Pak alle…** skriver én pakke pr. analyseret fil. Upload er stadig én app ad gangen.

**Upload til Intune** er grå, indtil pakken findes. Ændrer du kommandoen bagefter, skal pakken laves igen.

## 4. Upload

Klik **Upload til Intune…**.

1. Ret **Navn i Intune**, hvis Company Portal skal hedde noget andet end produkt og version.
2. Lad **System** stå, medmindre appen er per bruger (typisk Squirrel).
3. Tjek logoet. Det hentes fra EXE, MSI eller MSIX, når pakken har et. Ellers vælg en fil, indsæt et billede, eller fjern logoet.
4. Feltet viser én Edge-profil. Fold det ud for at vælge en anden, og klik **Log på Intune**. Vent til der står *Logget på som …*. Login er bundet til tenant og Client ID.
5. Vælg evt. ældre apps under supersedence. Ingenting er valgt på forhånd. **Update** installerer ovenpå. **Replace** afinstallerer først.
6. Klik **Upload**.

Krav: en konto der kan oprette Win32-apps (**Intune Administrator**, eller Intune-rollen **Application Manager**) og admin-consent for `DeviceManagementApps.ReadWrite.All`. InstallScout opretter ikke sin egen app.

## Samme løb fra kommandolinjen

```powershell
.\InstallScoutPortable.exe --cli .\setup.exe --intune C:\out\intune --publish-intune --icon .\logo.png
```

Uden `--icon` bruges ikonet fra EXE, MSI eller MSIX, hvis der er et.

## Detection, kort

Intune ser appen som installeret, når `Detection.ps1` skriver en linje og afslutter med kode 0.

- En MSI matches på product code.
- En EXE matches på navn, udgiver og version. Versionen skal være den samme eller nyere.
- `Logi Options+ Installer` matcher `Logi Options+`. `Logitech, Inc.` matcher `Logitech`.
