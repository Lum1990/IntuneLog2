# Intune Log - Kurs: Virtualisering och säkerhet i Intune

<details>
<summary>Senast uppdaterad</summary>

03-12-2026 - Försökt igen med övning 11-12 utan framgång. Ordnat några stavfel.

02-12-2026 - Försökt att göra övning 11-12
  
01-12-2026 - Uppdaterat rubriker och innehållsförteckning<br>
  
30-11-2026 - Arbetat vidare med övningar<br>
  
26-11-2026 - Liten notis angående Autopilot reset
  
25-11-2026 - Gjort klart det mesta i LT 7 övning 1-2
  
23-11-2026 - Har gjort en update ring plan för företaget Fjällbo Bygg AB
  
22-11-2026 - Lagt till update rings
  
21-11-2026 - Skapat Autopilot-profil och lagt till nya datorer, skapat baskonfiguration. 
  
20-11-2026 - Börjar om med uppgifterna, Intunes update rings slutade fungera och jag lyckades inte fixa det. Ändringar för uppdateringar mellan pilotdatorer och klientdatorer fungerade, men Intune visade att datorerna inte fanns i Intune samtidigt som Intune sa att det var konflikt mellan datorerna.<br>

</details>

|Namn|Prefix|Datum|
|:---|:---|:---|
|Mikael Wikström|Miwi|09-11-2026|

### Enheter
|OS|Enhetsnamn|Skapad|Hyper-Visor namn|Kontrollpunkter|Hyper-V Switch|Host-dator|Notis|
|:---|:---|:---|:---|:---|:---|:---|:---|
|Windows 10 Enterprise|MIWI-W11-01|20-11-2026|W11-Klient01|**Ren installation** - (20/11/2026 - 13:19:42) - **Före BitLocker** - (03/12/2026 - 11:53:27)|Default Switch |Hemma-PC|-|
|Windows 10 Enterprise|MIWI-W11-02|20-11-2026 |W11-Klient02|**Ren Installation** - (11/20/2026 - 2:20:39 PM)|Default Switch|Skol-PC|-|
|Windows 10 Enterprise|~~MIWI-6509~~|21-11-2026|W11-Autopilot01|**Ren installation** - (21/11/2026 - 11:00:06)<br>**Autopilot klar** - (21/11/2026 - 13:12:49)<br> **Före Office** - (24/11/2026 - 10:47:19)<br>**Före Autopilot Reset** - (25/11/2026 - 14:42:18)|Default Switch|Hemma-PC|Har genomfört **Autopilot reset**: 25/11/2026, 16:26:09 |
|Windows 10 Enterprise|MIWI-9919|22-11-2026|W11-Autopilot02|-|Default Switch|Skol-PC|-|
|Windows 10 Enterprise|MIWI-1013|21-11-2026|W11-Autopilot01|**Ren installation** - (21/11/2026 - 11:00:06)<br>**Autopilot klar** - (21/11/2026 - 13:12:49)<br> **Före Office** - (24/11/2026 - 10:47:19)<br>**Före Autopilot Reset** - (25/11/2026 - 14:42:18)|Default Switch|Hemma-PC|Nytt datornamn efter **Autopilot reset** av MIWI-6509|
|Android 14|MIWI-Android|02-12-2026|~~MIWI-Android~~|-|-|Hemma-PC|Microsoft Edge fungerade inte med denna, testar att göra en ny|
|Android 17|MIWI-Android|02-12-2026|MIWI-Pixel-10|-|-|Hemma-PC|-|
|-|mvt25mikwi_AndroidForWork|03-12-2026||-|-|BYOD-telefon|Min egen telefon|
|Android 17|mvt25mikwi_AndroidForWork_12/7/2026_9:55 AM|07-12-2026||-|-|BYOD-telefon|Min egen telefon|

## Innehållsförteckning

- [Enheter](#enheter)

- [Kursmoment 1](#kursmoment-1)
  - [LT 1](#lt-1)
    - **[Övning 1 - Portalerna och din roll](#övning-1---portalerna-och-din-roll)**
    - [Frågor skolans Intune och mitt eget konto](#frågor-skolans-intune-och-mitt-eget-konto)
    - **[Övning 2 - Virtuell Windows 11-klient i Hyper-V](#övning-2---virtuell-windows-11-klient-i-hyper-v)**
  - [LT 2](#lt-2)
    - **[Övning 1 - Gruppstruktur för labbmiljön](#övning-1---gruppstruktur-för-labbmiljön)**
    - [Gruppstruktur Labbmiljö](#gruppstruktur-labbmiljö)
    - **[Övning 2: Entra join och automatisk registrering](#övning-2-entra-join-och-automatisk-registrering)**
    - [Reflektioner Kursmoment 1](#reflektioner-kursmoment-1)

- [Kursmoment 2](#kursmoment-2)
  - [LT 3](#lt-3)
    - **[Övning 1 - Import av hårdvaruhash](#övning-1---import-av-hårdvaruhash)**
    - **[Övning 2 - Autopilot från början till slut](#övning-2---autopilot-från-början-till-slut)**
    - [Enrollment Status Page](#enrollment-status-page)
    - [Vad händer under enrollment](#vad-händer-under-enrollment)
  - [LT 4](#lt-4)
    - **[Övning 1 - Baskonfiguration](#övning-1---baskonfiguration)**
    - **[Övning 2 - Felsökning av profiler](#övning-2---felsökning-av-profiler)**

- [Kursmoment 3](#kursmoment-3)
  - [LT 5](#lt-5)
    - **[Övning 1 - Update rings för pilot och produktion](#övning-1---update-rings-för-pilot-och-produktion)**
    - [Uträkning för update rings](#uträkning-för-update-rings)
    - [MIWI-Ring-Pilot](#miwi-ring-pilot)
    - [MIWI-Ring-Produktion](#miwi-ring-produktion)
    - [Uppdatering vid avstängd dator](#uppdatering-vid-avstängd-dator)
    - [Ramp-tid](#ramp-tid)
    - **[Övning 2 - Funktionsuppdatering och uppdateringsplan](#övning-2---funktionsuppdatering-och-uppdateringsplan)**
    - [Update ring kontor](#update-ring-kontor)
    - [Uppdatering av datorer för byggarbetsplatser](#uppdatering-av-datorer-för-byggarbetsplatser)
    - [Ritmaskiner](#ritmaskiner)
    - [Senast uppdateringsdatum](#senast-uppdateringsdatum)
    - [Datorer på arbetsplats](#datorer-på-arbetsplats)
    - [Feature Update Deployment](#feature-update-deployment)
    - [Vid påverkan av verksamhet pga. uppdateringar](#vid-påverkan-av-verksamhet-pga-uppdateringar)
  - [LT 6](#lt-6)
    - **[Övning 1 - Distribution av Microsoft 365 Apps](#övning-1---distribution-av-microsoft-365-apps)**
    - **[Övning 2 - Självbetjäning via Företagsportalen](#övning-2---självbetjäning-via-företagsportalen)**

- [Kursmoment 4](#kursmoment-4)
  - [LT 7](#lt-7)
    - **[Övning 1 - Paketera och distribuera en Win32-app](#övning-1--paketera-och-distribuera-en-win32-app)**
    - [AppWorkload.log](#appworkloadlog)
    - [Kompletterande urdrag från AppWorkload.log](#kompletterande-urdrag-från-appworkloadlog)
    - **[Övning 2 - Uppdatering med supersedence](#övning-2--uppdatering-med-supersedence)**
    - [Supersedence](#supersedence)
    - [Requirements](#requirements)
    - [Dependencies](#dependencies)
    - [Bryt identifiering med flit](#bryt-identifiering-med-flit)
    - [Kompletterande urdrag från AppWorkload.log](#kompletterande-urdrag-från-appworkloadlog)
  - [LT 8](#lt-8)
    - **[Övning 1 - Inventarielista över labbmiljön](#övning-1----inventarielista-över-labbmiljön)**
    - **[Övning 2 - Enhetsåtgärder i praktiken](#övning-2---enhetsåtgärder-i-praktiken)**
    - [Collect diagnostics](#collect-diagnostics)
    - [Quick scan](#quick-scan)
    - [Autopilot reset](#autopilot-reset)
    - [Upptäckter](#upptäckter)

- [Kursmoment 5](#kursmoment-5)
  - [LT 9](#lt-9)
    - **[Övning 1 - Helpdeskroll med scope tags](#övning-1---helpdeskroll-med-scope-tags)**
    - [Användarens behörigheter](#användarens-behörigheter)
    - [Användare](#användare)
    - [Scope Tag](#scope-tag)
    - **[Övning 2 - Verifiering av behörigheter](#övning-2---verifiering-av-behörigheter)**
    - [Behörighetsmatris](#behörighetsmatris)
  - [LT 10](#lt-10)
    - **[Övning 1: Förberedelser för mobila plattformar](#övning-1-förberedelser-för-mobila-plattformar)**
    - [Enrollment restrictions](#enrollment-restrictions)
    - [Krav för Android i Intune](#krav-för-android-i-intune)
    - **[Övning 2 - Android med arbetsprofil](#övning-2---android-med-arbetsprofil)**
    - [Val av enhet för övning](#val-av-enhet-för-övning)

- [Kursmoment 6](#kursmoment-6)
  - [LT 11](#lt-11)
    - **[Övning 1 - App protection policies](#övning-1---app-protection-policies)**
    - [Skillnader mellan Android och iOS](#skillnader-mellan-android-och-ios)
    - **[Övning 2 - Test av dataskydd och selektiv rensning](#övning-2---test-av-dataskydd-och-selektiv-rensning)**
    - [Testprotokoll](#testprotokoll)
    - [Test med personlig telefon](#test-med-personlig-telefon)
    - [Test med helt ny fysisk telefon Pixel 10a](#test-med-helt-ny-fysisk-telefon-pixel-10a)
  - [LT 12](#lt-12)
    - **[Övning 1 - Efterlevnadsprincip för Windows](#övning-1---efterlevnadsprincip-för-windows)**
    - [Configuration](#configuration)
    - **[Övning 2 - Conditional Access](#övning-2---conditional-access)**
    - [Test av efterlevnadsprincip](#test-av-efterlevnadsprincip)
    - [Din egen princip - Fjällbo Bygg AB](#din-egen-princip---fjällbo-bygg-ab)
    - [Blockera privata datorer](#blockera-privata-datorer)
    - [Fjällbo Bygg AB datorer](#fjällbo-bygg-ab-datorer)
    - [Privata mobiler](#privata-mobiler)

- [Reflektioner och avslut](#reflektioner-och-avslut)
  - [Mina reflektioner](#mina-reflektioner)

---
# Kursmoment 1

## LT 1

### Övning 1 - Portalerna och din roll

<details>
<summary>Bilder LT 1</summary>

<br>


### Skärmdump av assigned roles
<img width="801" height="288" alt="image" src="https://github.com/user-attachments/assets/5be59516-faeb-422c-b792-2f7182771fdd" />

###Skärmdump från Licenses i Azure, Defender for Endpoint saknas i listan under Microsoft 365 A5.
<img width="1135" height="269" alt="image" src="https://github.com/user-attachments/assets/d75c1a6f-17d0-4821-ac8b-923d11328b37" />

### Bilder av TPM, Secure Boot och hostname för W11-Klient01:
<img width="476" height="508" alt="image" src="https://github.com/user-attachments/assets/2baba7d7-dde7-4aaf-9714-73a81d87df2d" />

<br>

### Bilder av TPM, Secure Boot och hostname för W11-Klient02: <br>
<img width="657" height="706" alt="image" src="https://github.com/user-attachments/assets/dafb7605-2336-4a63-b2ef-14da8d5f3069" />
 
<br>

### Skärmdump från My Permissions, behörighet saknas.
<br>
<img width="763" height="278" alt="image" src="https://github.com/user-attachments/assets/e70bb951-a2dd-4232-b23f-d7450aa8bdf6" />

### Säkerhetsinställningar i Hyper-V
(Samma inställningar gäller) W11-Klient01 / 02 <br>

<img width="727" height="686" alt="image" src="https://github.com/user-attachments/assets/5a6ef62f-6144-4719-a307-71ac74800a66" />

<br>

</details>

### Frågor skolans Intune och mitt eget konto

<details>
<summary>Svar</summary>

### Intune admin center
 
**Ungefär hur många Windows-enheter hanterar skolan?**

66 Windows-maskiner och en ensam liten Linux

Totalt: 67 maskiner 

<img width="1684" height="254" alt="image" src="https://github.com/user-attachments/assets/fdb1a479-2389-4baa-b582-a3d93cdf6635" />


 
**Vilket tenantnamn visas, och vad står vid MDM authority?**

Tenant name: fuedu.onmicrosoft.com 

MDM authority: Microsoft Intune 

**Vilka plattformar finns som flikar?**

Windows, Apple Mobile, macOS, Android, Linux.

**Hur många medlemmar har gruppen MVT-25-Intunes, och vilken roll har den fått?**

Medlemmar: 35

Roller: Hittade inga roller för MVT-25-Intunes.

<img width="514" height="381" alt="image" src="https://github.com/user-attachments/assets/946fe598-6c3e-4156-adce-d276c71195a3" />

### Entra ID

**Vilken Usage location och vilken Department har ditt konto?**

Usage location: Sweden

Department är tomt för mitt konto.
 
</details>

<br>

Kan skapa och ta bort grupper i Intune

---

<br>

- [x] Microsoft Intune Plan 1
- [x] Microsoft Entra ID P1
- [x] Microsoft 365 Apps for Enterprise
- [ ] Microsoft Defender for Endpoint


<br>

 ### Övning 2 - Virtuell Windows 11-klient i Hyper-V

Skapat två identiska datorer W11-Klient01 / 02 för att kunna arbeta med uppgifter både på hemmadatorn och skoldatorn. Båda datorerna har samma inställningar. <br>

#### W11-Klient01
**Datorns namn i Hyper-V:** W11-klient01<br>
**OS**: Windows 10 Enterprise Evaluation<br>
**RAM**: 4096 MB Dynamic Memory<br>
**Switch**: Default<br>
**Lagring**: 80 GB<br>
**TPM och Secure Boot**: True<br>
**Checkpoint:** Ren installation - (20/11/2026 - 13:19:42).<br>

#### W11-Klient02
**Datorns namn i Hyper-V:** W11-klient02<br>
**OS**: Windows 10 Enterprise Evaluation<br>
**RAM**: 4096 MB Dynamic Memory<br>
**Switch**: Default<br>
**Lagring**: 80 GB<br>
**TPM och Secure Boot**: True<br>
**Checkpoint:** Ren Installation- (11/20/2026 - 2:20:39 PM)

<br>

[↑ Back to top](#innehållsförteckning)

## LT 2

### Övning 1 - Gruppstruktur för labbmiljön

<details>
<summary>Bilder LT 2</summary>


### Skärmbild av dsregcmd /status för MIWI-W11-01 / 02:
<img width="686" height="357" alt="image" src="https://github.com/user-attachments/assets/e5ed839d-90ee-49bd-8091-86d7f9ecc613" />

<br>
<img width="831" height="244" alt="image" src="https://github.com/user-attachments/assets/335c7093-590d-49a9-aeab-6162b7d7c5a8" />


### Bilder på MIWI-W11-01 och MIWI-W11-02 i Entra ID och Intune:

<br>
<img width="1858" height="401" alt="image" src="https://github.com/user-attachments/assets/d595efde-bb3e-459e-94b0-e5a4cc7d7d49" />
<br>
<img width="2137" height="420" alt="image" src="https://github.com/user-attachments/assets/93b78d12-61e8-47c3-a7bc-9a5dc7d00c3e" />
<br>

### Klientdatorer i MIWI-SG-DEV-Windows

<img width="1776" height="414" alt="image" src="https://github.com/user-attachments/assets/b2af7230-32f6-4ae1-bdf0-8b36b95c4b8a" />

</details>


### Gruppstruktur Labbmiljö

|Namn|Medlemskap|Syfte|
|:---|:---|:---|
|MIWI-SG-USR-Pilot|Assigned|Gruppen används för uppdateringar och appar som ska testas på några få enheter innan de rullas ut till alla|
|MIWI-SG-DEV-Pilot|Assigned|Håller datorer för pilottester|
|MIWI-SG-DEV-Windows|Dynamic|Gruppen håller datorer som börjar med Prefix: MIWI (Kan ändras till andra prefix) viktigt för att inte blanda ihop enheter på skolans Tenant|
|MIWI-SG-DEV-Autopilot|Dynamic|Gruppen håller datorer som importerats med Autopilot enrolment.|
|MIWI-SG-USR-Micke|Dynamic|Gruppen håller min användare som finns i Tenant: Folkuniversitet.| 
|MIWI-SG-ADM-Helpdesk|Assigned|Håller användaren Miwi Helpdesk|

<br>

### Övning 2: Entra join och automatisk registrering

### Reflektioner Kursmoment 1

**Prefix:** Vi använder ett specifikt prefix i våra datorers namn för att kunna sortera in dem i rätt grupper, genom att sätta **rules** i våra dynamiska grupper. <br>
**Lokal administratör** känns som något som borde undvikas om det inte finns ett behov. En lokal administratör har större frihet att installera program och ändra inställningar som i sin tur kan innebära en säkerhetsrisk.<br>
Att ändra så att användare inte blir lokal administratör efter Entra join kan vara bra: <br>
<img width="733" height="265" alt="image" src="https://github.com/user-attachments/assets/0885eabc-4292-478e-a2dd-8a097231c743" /> <br>
**Problem**<br>
Den här gången stötte jag inte på några problem, men förra gången jag gjorde detta fick jag problem med att byta användare efter att jag hade gjort Entra join med W11-Klient01, så här löste jag det:<br>
Efter att datorn kopplats till Intune och användaren skulle loggas in fick jag problem med att byta användare. Labbadmin visades alltid vid inloggningsskärmen och det fanns inget alternativ att byta.<br>
**Lösning:** **Windows-tangenten + R**, sök efter **secpol.msc** Gå till **Local Policies** -> **Security options** välj **Interactive logon: Don´t display last signed-in** och ändra från Disabled till Enabled. Nu visas inte senast inloggade användare efter utloggning.<br>
**Rekommendation:** Ändra tillbaka till Disabled efter att du bytt användare, annars måste användarnamn skrivas in varje gång vid inloggen.<br>
Att manuellt installera en dator är inte så farligt men om man ska börja göra det med en lokal admin på hundratals datorer kanske det är värt att tänka ut något som kan automatisera mer av installationen.

<br>

[↑ Back to top](#innehållsförteckning)

# Kursmoment 2

## LT 3

<details>
<summary>Bilder LT 3</summary>

 ### Bild med W11-Autopilot01 hash
<img width="1158" height="39" alt="image" src="https://github.com/user-attachments/assets/ffb4950d-4c20-4ad9-b53f-09a5fa33c7ea" />
<br> 

### Bild på W11-Autopilot01 i gruppen MIWI-SG-DEV-Autopilot
<img width="1043" height="421" alt="image" src="https://github.com/user-attachments/assets/342c31a9-603f-4da3-a2d4-87dc229e688a" />
<br>

### Bild på Autopilot profil med namnmall:
<img width="744" height="876" alt="image" src="https://github.com/user-attachments/assets/ab00aea1-bd48-4712-ae00-b28dbc92d664" />
<br>

### Bild under enrollment
<img width="1477" height="348" alt="image" src="https://github.com/user-attachments/assets/bc6dd2fc-7744-496c-8574-288f424f5248" />

</details>

### Övning 1 - Import av hårdvaruhash

Har skapat datorn W11-Autopilot01 i Hyper-V, den har samma inställningar som tidigare datorer: <br>
#### W11-Autopilot1
**Datorns namn i Hyper-V:** W11-Autopilot01<br>
**OS**: Windows 10 Enterprise Evaluation<br>
**RAM**: 4096 MB Dynamic Memory<br>
**Switch**: Default<br>
**Lagring**: 80 GB<br>
**TPM och Secure Boot**: True<br>
**Checkpoint:** Ren installation - (21/11/2026 - 11:00:06)

#### Kommandot för att hämta hårdvaru-hash: 
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned


New-Item -Type Directory -Path C:\HWID


Install-Script -Name Get-WindowsAutopilotInfo -Force


& "$env:ProgramFiles\WindowsPowerShell\Scripts\Get-WindowsAutopilotInfo.ps1" -OutputFile C:\HWID\Autopilot01HWID.csv
```

### Övning 2 - Autopilot från början till slut

Har skapat profilen **MIWI_Autopilot** med inställningarna:<br>

| **Inställningar** | **Värde** |
|:---|:---|
|**Name**|MIWI_Autopilot|
| **Deployment mode** | User-Driven |
| **Join to Microsoft Entra ID as** | Microsoft Entra joined |
| **Microsoft Software License Terms** | Hide |
| **Privacy settings** | Hide |
| **Hide change account options** | Hide |
| **User account type** | Standard |
| **Allow pre-provisioned deployment** | No |
| **Language (Region)** | Operating system default |
| **Automatically configure keyboard** | No |
| **Apply device name template** | Yes, med mallen MIWI-%RAND:4% |
---

### Enrollment Status Page
| **Inställningar** | **Värde** |
|:---|:---|
|**Name**|MIWI-ESP|
| **Show app and profile configuration progress** | Yes |
| **Show an error when installation takes longer than specified number of minutes** | 60 |
| **Show custom message when time limit or error occurs** | Yes |
| **Custom message** | Kontakta din lärare. |
| **Turn on log collection and diagnostics page for end users** | Yes |
| **Only show page to devices provisioned by out-of-box experience (OOBE)** | Yes |
| **Install Windows updates (might restart the device)** | No |
| **Block device use until all apps and profiles are installed** | Yes |
| **Allow users to reset device if installation error occurs** | Yes |
| **Allow users to use device if installation error occurs** | Yes |
| **Block device use until required apps are installed if they are assigned to the user/device** | All |

<br>

### Vad händer under enrollment
Under Enrollment Status Page såg jag ingen skillnad, enda stället där jag kunde se något var under **Windows Autopilot deployments (preview)**, där visades en liten ikon som sa: **In Process**. Se bilder.<br>
Allt som allt tog det 3 minuter och 44 sekunder.

<br>

**User-driven** autopilot används enligt uppgiftens instruktioner och för att underlätta enrollment av windows enheter i Intune eller annan MDM service. Enhetern blir kopplad till användaren som har registrerat enheten. <br>
**Self-Deploying** autopilot används när en dator ska användas av flera användare eller om den ska användas som en kiosk-dator. Detta läge krväer väldigt lite av användare. Har datorn Ethernet kopplat till sig behöver datorn bara startas, förutsatt att datorn är registrerad i Windows Autopilot Devices och har fått rätt Self-Deploying profil. Används Wi-Fi måste språk, plats och tangentbord väljas, även koppling till Wi-Fi måste upprättas. Selfe-Deploying fungerar **inte** med Hybrid-joined.

[↑ Back to top](#innehållsförteckning)

## LT 4


<details>
<summary>Bilder LT 4</summary>

<img width="878" height="644" alt="image" src="https://github.com/user-attachments/assets/a4763faf-55b7-466d-b73c-fe4c2fa27a87" />
<br>

### Bild från MDM-diagnostikrapport

<img width="944" height="139" alt="image" src="https://github.com/user-attachments/assets/aaa6d0d4-0fa4-49d4-969a-f923d7463ec2" />

</details>

### Övning 1 - Baskonfiguration

|Inställning|Värde|
|:---|:---|
|**Namn**|MIWI-Baskonfiguration|
|**Tilldelad grupp**|MIWI-SG-DEV-Windows|
| **Scope tags** | Default |
| **Interactive Logon Machine Inactivity Limit** | 900 |
| **Interactive Logon Message Text For Users Attempting To Log On** | Den här datorn hanteras med Intune i kursen Virtualisering och säkerhet i Intune. |
| **Interactive Logon Message Title For Users Attempting To Log On** | Labbdator för MIWI |
| **Page Visibility List** | hide:gaming-gamebar;gaming-gamemode |

#### Upptäckter och problem (Som jag skapade på helt egen hand!)
I **Övning 1** från **LT 4** skulle vi använda kommandot:<br>
```powershell
reg query HKLM\SOFTWARE\Microsoft\PolicyManager\current\device\LocalPoliciesSecurityOptions
```
för att kolla om våra ändringar gått igenom, eftersom att jag är lat orkade jag inte skriva in allt detta så jag tänkte: Jag stänger av mina två VMs, öppnar hårddisken och lägger till ett textdokument med kommandot istället. Det gick bra på W11-Klient01 men när jag skulle göra det på W11-Autopilot upptäckte jag att hårddisken var
krypterad så det gick inte. När jag väl skulle starta W11-Klient01 fick jag felmeddelandet att min hårddisk var korrupt. Som tur var det inte så utan bara att Hyper-V hade tagit min **.avhdx"** fil istället för sin vanliga hårddisk så det gick att lösa enkelt.<br>
När det väl var löst skulle jag logga in igen på W11-Klient01 men den sa att användaren inte var giltig, dubbelkollade att användarnamnet var rätt och det var det. Hoppade in på labbadmin för att kontrollera att datorn fortfarande var kopplad till Intune vilket den inte var så jag fick koppla upp den igen, efter det fungerade allt som vanligt.<br>
I slutändan tjänade jag nog ingen tid på detta ändå. :) <br>
Men det verkar iallafall som att hårddisken blir krypterad när man använder autopilot (är det skolans inställningar?), och jag vet inte varför W11-Klient01 tappade kontakten med Intune när jag kopplade loss hårddisken, men det verkar inte som det var någon större fara.<br>
Jag skapade en till Autopilot dator och la till den efter jag hade skapat vår Baskonfiguration, när jag startade den nya datorn fick jag samma titeltext som de övriga datorerna.


### Övning 2 - Felsökning av profiler

Har skapat en konflikt mellan två policys i Intune, MIWI-Konflikt och kopplat den till MIWI-SG-DEV-Windows precis som MIWI-Baskonfiguration. De gör samma sak skriver ut en titel,<br>
Min tanke var att eftersom det är två policys som gör samma sak, skriver ut en titel vid inloggning, trodde jag att efter datorerna gjort en Sync med Intune att inloggningsskärmen skulle visa ett av dessa alternativ slumpartat. Men så verkar det inte vara, har loggat in flera gånger och  får samma titel varje gång trots synkronisering. <br>
**Min gissning:** Intune känner av att det är en konflikt mellan två policys och tillåter inte ändringen att gå igenom. 
Det lättaste för just detta problem är bara att ta bort MIWI-Konflikt, den är i konflikt med en annan policy som gör precis samma sak, finns ingen orsak till att ha två som gör samma.

<br>

[↑ Back to top](#innehållsförteckning)

# Kursmoment 3

## LT 5

### Övning 1 - Update rings för pilot och produktion

<details>
<summary>Bilder LT 5</summary> 
  
### Update ring inställningar MIWI-Ring-Pilot
<img width="823" height="996" alt="image" src="https://github.com/user-attachments/assets/99c8cae3-c254-4aa2-9896-05414e2a3340" />

### Uppdateringsinställningar MIWI-Ring-Produktion
<img width="843" height="1134" alt="image" src="https://github.com/user-attachments/assets/8e8ed7a6-844d-4747-b623-017c19639c37" />

### Configuration update på båda datorerna
<img width="2088" height="892" alt="image" src="https://github.com/user-attachments/assets/7fd35f2a-351e-47fe-9c2e-56be1d54b8d1" />

### Feature update policy
<img width="992" height="775" alt="image" src="https://github.com/user-attachments/assets/fc4601d8-80ff-4fda-afe3-9a2ac4aecef2" />


### Windows Feature Update Report
<img width="2206" height="836" alt="image" src="https://github.com/user-attachments/assets/1a8155ed-ae65-415f-8f2b-e92acaf40594" />

### Feature update‑policyn med tidsstämpel och målmaskiner
<img width="1469" height="695" alt="image" src="https://github.com/user-attachments/assets/1690f803-0e85-4e8c-80a7-782aac654a15" />


</details>

### Uträkning för update rings

|Update ring|Quality update deferral|Feature update deferral|Update release|Deadline for feature updates|Deadline for quality updates|Grace period|
|:---|:---|:---|:---|:---|:---|:---|
|Pilot|0|0|8 december|2|2|1|
|Produktion|7|0|8 december|7|3|2|

### MIWI-Ring-Pilot
Datorer som tillhör MIWI-Ring-Pilot får både Quality och Feature updates samma dag som Microsoft släpper dem alltså 8 december, sista uppdateringsdag för dessa datorer är 10 december. Potentiellt sista dag för omstart är 11 december beroende på när uppdatering sker.
<br>
### MIWI-Ring-Produktion
Datorer som tillhör denna update ring får quality updates 7 dagar efter att Microsoft släpper dem, alltså 15 december, sista dag för att uppdatera dessa uppdateringar är 18 december, och sista potentiella dag för omstart 20 december.<br>
Feature updates når dessa datorer samma dag som Microsoft släpper dem 8 december, sista dag för att uppdatera Feature update är 15 december med potentiell sista omstartt den 17 december.
<br>
### Uppdatering vid avstängd dator
Det beror på om datorn är i Sleep mode eller Hibernate. Är datorn i Hibernate mode, alltså avstängd, då sker inga uppdateringar, men om datorn har ACPI Time eller Alarm Device (TAD) kan den antingen ställa ett "larm" för att starta datorn en viss tidpunkt "Alarm Device TAD" eller använda ACPI Time för att fördröja att datorn går i Hibernate om det finns en uppdatering tillgänglig.<br>
Är datorn i sleep mode, tex Sleep mode (S1 or S0 Low Power Idle or Modern Standby), tar den fortfarande emot uppdateringar.<br>
Källa: https://learn.microsoft.com/en-us/windows/deployment/update/update-policies#device-activity-policies

### Ramp-tid
För att minimera eventuella problem som en uppdatering kan orsaka rullas uppdateringar ut successivt, oftast till en så kallad pilotgrupp som får uppdateringar tidigare än övriga enheter. Detta gör man för att inte alla enheter ska påverkas samtidigt av samma uppdatering. Detta gör att man får möjlighet att hitta brister i en uppdatering som kan påverka verksamheten negativt innan alla enheter uppdateras. Om en uppdatering medför problem har man möjlighet att göra en **Uninstall** av senaste **Feature eller Quality update**, se bild.<br>
<img width="577" height="320" alt="image" src="https://github.com/user-attachments/assets/69ee805e-1c53-47a9-a6ed-b5e92bfac7ef" />


### Övning 2 - Funktionsuppdatering och uppdateringsplan

|Grupp|Datorer antal|Quality update deferral|Deadline for quality update|Feature update deferral|Deadline for feature update|Grace|
|:---|:---|:---|:---|:---|:---|:--|
|Pilot|10|0|1|0|1|1|
|Kontor01|35|3|2|7|7|3|
|Kontor02|35|5|2|7|7|3|
|ByggPC|30|5|2|7|7|3|
|Ritmaskiner|10|7|2|9|7|3|

### Update ring kontor
Jag har delat upp kontorsdatorerna i 3 grupper, Kontor01, Kontor02 och Pilot. När uppdateringar kommer får pilotgruppen den först för att testa och se om det uppstår några problem. Uppdateringar för Kontor01 och Kontor02 rullas ut något senare med några dagars mellanrum för att minska risken att alla datorer slås ut om uppdateringen medför sig något allvarligt fel.
### Uppdatering av datorer för byggarbetsplatser
Dessa datorer har fått en egen grupp utifall ändringar måste göras för dessa datorer som inte ska påverka kontorsdatorerna, då dessa är utanför kontoret och inte är lika skyddade som datorerna på kontoret.
### Ritmaskiner
Dessa har fått en fördröjd uppdatering jämfört med övriga datorer då de är viktiga för verksamheten. Att ge dem uppdateringar sist minskar risken för att buggar har gått oupptäckta. Dessa bör få lite längre **Active** tid också,  1 extra timme före arbetstid och 1 timme extra efter arbetstid.
### Senast uppdateringsdatum
Om uppdateringen rullas ut 8 december ska alla datorer vara uppdaterade senast 24 december och vara omstartade senast den 27 december.
### Datorer på arbetsplats
Fjällbo Bygg AB bör ta fram en plan för att datorer som används på byggarbetsplatser måste startas en gång i veckan och låta datorn uppdateras om det finns nya uppdateringar. (Förutsatt att internet finns.)
### Feature Update Deployment
Jag hade skapat tre Feature Update Deployments för Fjällbo Bygg AB, en till Pilotgruppen, en till Kontor01 och en till övriga grupper. Detta för att stegvis kunna rulla ut uppdateringar. Datorerna kan sättas till 25H2 och sedan kan Pilotgruppen testa 26H2 för att senare rulla ut uppdateringarna stegvis.
### Vid påverkan av verksamhet pga. uppdateringar
Beroende på när felet upptäcks finns det olika åtgärder. Upptäcker Pilotgruppen felet finns det möjlighet att **Pausa** uppdateringar för övriga datorer i 35 dagar.<br>
**Paus** fungerar inte om en dator redan installerat uppdateringen. Har en uppdatering installerats och datorn startats om finns möjligheten i Intune att välja **Uninstall**
detta tar bort den senaste uppdateringen.

<br>

[↑ Back to top](#innehållsförteckning)

## LT 6

### Övning 1 - Distribution av Microsoft 365 Apps

<details>
<summary>Bilder LT 6</summary>


### Från mitt account i Word på MIWI-Autopilot01
<img width="966" height="684" alt="image" src="https://github.com/user-attachments/assets/992bff7f-11cb-42e0-9404-4ef205b05754" />
<br>

### Bild från Company Portal 
<img width="982" height="777" alt="image" src="https://github.com/user-attachments/assets/6f65a074-9bd3-479d-bf27-bbbb41fce6a9" />

### Bild installationsstatus
<img width="1013" height="383" alt="image" src="https://github.com/user-attachments/assets/5b0ae8d6-3d2e-4425-b4b1-03f00a6f0c18" />
<br>
<img width="1223" height="425" alt="image" src="https://github.com/user-attachments/assets/c5d3b9e9-f4d7-463e-9c8a-2ee467a7fef9" />

### Company Portal efter Uninstall
<img width="956" height="689" alt="image" src="https://github.com/user-attachments/assets/82eab3bc-0745-4de9-aaa6-c0871ace9f01" />

</details>

Har laddat ner Microsofts paketeringsverktyg och laddat upp 7-Zip 24.09 och 7-Zip 25.01 mot Intune. <br>
Skapat App profilerna **MIWI-7-Zip_24.09** och **MIWI-7-Zip_25.01**. <br>
MIWI-W11 och MIWI-6509 har fått installationen.<br>
7-Zip 25.01 har blivit installerat på MIWI-W11 men det verkar vara en fördröjning på Intune för att kunna se det.<br>
Har lagt till våra **Required** och **Available for enrolled devices** appar, det fungerar utan problem. **Uninstall** fungerar också.

### Övning 2 - Självbetjäning via Företagsportalen

**Required:** Dessa appar installeras automatiskt så länge datorn är enrolled <br>
**Available for enrolled devices:** Det är valfritt för användaren att installera apparna som finns i **Company Portal**<br>
**Problem:** Jag missade att **Whiteboard**, **To Do** och **PowerToys** inte skulle ha grupper tillagda i Required alternativet, så dom installerades automatiskt. Jag ändrade det och då fick jag lov att avinstallera apparna manuellt för att de skulle försvinna. Det tog lite tid innan ändringen i Intune slog igenom, efter jag startade om ena datorn installerades apparna igen.<br>
Senare i uppgiften såg jag att vi skulle avinstallera ett program också, men nu vet jag till nästa gång.
**Verklig situation:** Jag hade varit noga med att få till en bra gruppstruktur så att rätt användare får tillgång till rätt appar. Det förenklar arbetet för IT-personalen och dom slipper installera specifika appar på varje dator, effektivare att låta nödvändiga appar installeras automatiskt och sedan skapa en Company Portal med appar som de anställda får välja fritt bland.

<br>

[↑ Back to top](#innehållsförteckning)

# Kursmoment 4

## LT 7

<details>
<summary>Bilder</summary>
  
### MIWI-W11 och MIWI-6509 har fått 7-Zip 24.09
<img width="796" height="427" alt="image" src="https://github.com/user-attachments/assets/de88a20f-f860-4072-9277-b4399c7ecb2c" />

### MIWI-W11 har 7-Zip 25.
<img width="688" height="137" alt="image" src="https://github.com/user-attachments/assets/2d2890be-674b-48dd-9c88-eda6c9e65ea9" />


</details>

### Övning 1 | Paketera och distribuera en Win32-app

**Install command:** msiexec /i "7z2501-x64.msi" /qn <br>
**Uninstall command:** msiexec /x "{23170F69-40C1-2702-2501-000001000000}" /qn <br>

### AppWorkload.log

"C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\AppWorkload.log:163:<![LOG[[Win32App] Checked ProductCode {23170F69-40C1-2702-2501-000001000000}, Found
it. sideCarProductCodeDetectionMetadata.ProductVersionOperator is 0 applicationDetected: True]LOG]!><time="14:31:15.2996180" date="11-24-2026"
component="AppWorkload" context="" type="1" thread="4" file="">"

<br>

### Kompletterande urdrag från AppWorkload.log
```powershell
<![LOG[[Win32App] Checked ProductCode {23170F69-40C1-2702-2409-000001000000}, Cannot find, applicationDetected: False]LOG]!><time="19:16:04.9910938" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App DO] DO download and decryption is successfully done]LOG]!><time="19:16:15.7725458" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App] Checked ProductCode {23170F69-40C1-2702-2409-000001000000}, Cannot find, applicationDetected: False]LOG]!><time="19:16:15.8222437" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[msiexec /i "7z2409-x64.msi" /qn ALLUSERS=1]LOG]!><time="19:16:15.8402692" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App] lpExitCode 0]LOG]!><time="19:16:16.2703844" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App] lpExitCode is defined as Success]LOG]!><time="19:16:16.2713838" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App] Checked ProductCode {23170F69-40C1-2702-2409-000001000000}, Found it. sideCarProductCodeDetectionMetadata.ProductVersionOperator is 0 applicationDetected: True]LOG]!><time="19:16:31.2833106" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App][ReportingManager] Detection state for app with id: 7281e6a3-4e6f-4c26-8140-9dea6103012c has been updated. Report delta: {"DetectionState":{"OldValue":"NotInstalled","NewValue":"Installed"}}]LOG]!><time="19:16:31.2833106" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">

```

### Övning 2 | Uppdatering med supersedence

**Rules format:** Manually configure detection rules<br>
**Detection rules:** MSI {23170F69-40C1-2702-2501-000001000000}<br>
Vi har valt att manuellt välja vad vår detection rule ska leta efter, den kollar efter vår apps MSI-kod (för 7-Zip 25.01 {23170F69-40C1-2702-2501-000001000000}). <br>
Detta är en unik kod för 7-Zip 25.01. <br>
**Exempel:** När Intune upptäcker en ny dator i en Grupp och denna Grupp är tilldelad en app som är Required, Intune Management Extension hämtar installationsinstruktionerna från Intune, använder Detection Rule och kollar om tex. {23170F69-40C1-2702-2501-000001000000} finns installerad, gör den inte det installerar Intune Management Extension appen som är Required. 


### Supersedence
Supersedence används för att visa vilket program som ska uppdateras eller bytas ut. Målet var att avinstallera 7-Zip 24.09 och uppdatera till 7-Zip 25.01. Alla dessa möjligheter finns i **Supersedence**, det är ett bra val för att det ger möjligheten att hantera båda versionerna av apparna på samma ställe.
### Requirements
Här kan du ställa in vilka krav som ställs på enheten för att programmet ska kunna installeras, tex minimum krav på operativsystem, tillgängligt diskutrymme m.m
### Dependencies
Här kan du ställa krav på att child-program måste installeras innan du kan installera ditt parent-program, tex. Du skapar i Intune en **Win32-app** som ska installera appen **Min Nya TextApp**, denna app kräver att appen **Min Text Editor** är installerad, då kan man lägga till **Min Text Editor** som en **Dependency**

### Bryt identifiering med flit
Jag lyckas inte med detta, har uppdaterat Detection Rules men inget händer, har väntat i timmar på att Intune ska uppdatera men det gör det inte.<br>
Loggen visar inget, vet inte hur jag ska gå vidare. Skippar och frågar på nästa lektionstillfälle.
<img width="2365" height="440" alt="image" src="https://github.com/user-attachments/assets/958e7248-1755-42e2-996f-bfdff84ce3fd" /> <br>
<img width="615" height="458" alt="image" src="https://github.com/user-attachments/assets/d6efa152-5721-416f-b1e7-8c609cbdf1d8" />

### Kompletterande urdrag från AppWorkload.log
```powershell
<![LOG[[Win32App] Checked ProductCode {23170F69-40C1-2702-2501-000001000000}, Found it. sideCarProductCodeDetectionMetadata.ProductVersionOperator is 0 applicationDetected: True]LOG]!><time="19:05:21.4753296" date="12-7-2026" component="AppWorkload" context="" type="1" thread="4" file="">
<![LOG[[Win32App] Checked ProductCode {23170F69-40C1-2702-2501-000001000000}, Found it. sideCarProductCodeDetectionMetadata.ProductVersionOperator is 0 applicationDetected: True]LOG]!><time="19:05:32.4991411" date="12-7-2026" component="AppWorkload" context="" type="1" thread="4" file="">
<![LOG[[Win32App][ExecutionActionHandler] Handler invoked with execution type: Uninstall for policy with id: ab5ca26d-bedf-44f6-8150-4bd3691f25c2 and version: 1.]LOG]!><time="19:05:32.5021463" date="12-7-2026" component="AppWorkload" context="" type="1" thread="4" file="">
<![LOG[[Win32App] lpExitCode 0]LOG]!><time="19:05:33.2631018" date="12-7-2026" component="AppWorkload" context="" type="1" thread="4" file="">
<![LOG[[Win32App] lpExitCode is defined as Success]LOG]!><time="19:05:33.2631018" date="12-7-2026" component="AppWorkload" context="" type="1" thread="4" file="">
<![LOG[[Win32App] lpExitCode 0]LOG]!><time="19:16:16.2703844" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App] lpExitCode is defined as Success]LOG]!><time="19:16:16.2713838" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App][ExecutionActionHandler] Handler invoked with execution type: Uninstall for policy with id: 7281e6a3-4e6f-4c26-8140-9dea6103012c and version: 1.]LOG]!><time="19:37:42.9102476" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[msiexec /x "{23170F69-40C1-2702-2409-000001000000}" /qn ALLUSERS=1]LOG]!><time="19:37:43.0523979" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App] lpExitCode 0]LOG]!><time="19:37:43.5598658" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App] lpExitCode is defined as Success]LOG]!><time="19:37:43.5598658" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[msiexec /i "7z2501-x64.msi" /qn ALLUSERS=1]LOG]!><time="19:37:58.7302152" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App] lpExitCode 0]LOG]!><time="19:37:59.1351792" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App] lpExitCode is defined as Success]LOG]!><time="19:37:59.1351792" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
<![LOG[[Win32App] Checked ProductCode {23170F69-40C1-2702-2501-000001000000}, Found it. sideCarProductCodeDetectionMetadata.ProductVersionOperator is 0 applicationDetected: True]LOG]!><time="19:38:14.1406148" date="12-7-2026" component="AppWorkload" context="" type="1" thread="32" file="">
```
**Notis:** Fick lov att avinstallera och installera igen för att få rätt loggar.


[↑ Back to top](#innehållsförteckning)

## LT 8

<details>
<summary>Bilder LT 8</summary>
  
### Inventeringslista från Excel

<img width="2468" height="386" alt="image" src="https://github.com/user-attachments/assets/41d364e8-d844-4581-8afd-1fe883c5145d" />

### Uppdaterad Excel
<img width="2505" height="299" alt="image" src="https://github.com/user-attachments/assets/e8981f1f-ebe0-4f92-8827-d7e02b1dbd5e" />

### Autopilot Complete
<img width="1038" height="129" alt="image" src="https://github.com/user-attachments/assets/23969bd1-8201-4f69-9fd9-7c3e59113aae" />

</details>

### Övning 1 -  Inventarielista över labbmiljön

|Åtgärd|Vad hände på datorn|Vad hände i Intune|Tid|
|:---|:---|:---|:---|
|**Sync**|Datorn uppdaterad sin senaste Sync tid|Får upp en panel som heter sync status, men den fryser vid ca 40%|Datorn uppdaterade sin senaste sync på några sekunder. Intune låser sig|
|**Restart**|Får en upp ett fönster som säger att en Administrator har begärt en reboot|Device action status uppdateras med **Action: Restart**<br> **Request Status: Completed** |Tog några sekunder|
|**Collect diagnostics**|Såg inte att något händer med datorn, fick lov att starta om den för att diagnosen skulle gå igenom|Fick en fil jag kunde ladda ner från **Device diagnostics.** Verkar innehålla samma information som Intune Management Extension och mer därtill|Ca 1 minut|
|**Quick scan**|Jag har inte tillgång till denna meny, saknar rättigheter|Uppdatering i **Device action status** att **Quick scan** är klar|Ca 1 minut|
|**Autopilot Reset**|Fick ett meddelande att jag är på väg att loggas ut. Startar med OOBE, fick även lov att lägga till PIN-kod. Word och Company Portal är redan installerat, inga tidigare sparade filer finns kvar.|**Device action status: Autopilot reset Active.** Efter några försök gick det igenom|1 timme ca|

<br>

### Övning 2 - Enhetsåtgärder i praktiken

### Collect diagnostics
Hade lite problem med att få det att fungera, fastnade på **pending** efter några omstarter av datorn gick det igenom.

### Quick scan
Hittade det under **Secure** och sedan valde jag **Run quick malware scan** hittade inte det som fanns i beskrivningen.

### Autopilot reset
Tog några försök innan **reset** fungerade, fick några **device action status:** failed, fick även lov att göra en rollback på **MIWI-Autopilot01** innan jag fick det att fungera.<br>
Orsak okänd, fick bara meddelandet: **Failed.** <br>
Inga filer fanns kvar, appar tex. **Word** och **MIWI-Baskonfiguration** blev installerat igen efter omstart.<br>
Fick en HTML-rapport att appar avinstallerats under **resetting:** <br>
<img width="961" height="449" alt="image" src="https://github.com/user-attachments/assets/92a0139d-6c7b-4aec-a501-e820412f9240" />

  

### Upptäckter
Efter att en **Autopilot reset** gått igenom får datorn ett nytt namn, min fick **MIWI-1013**, men information finns fortfarande kvar i Intune om den.<br>
Gissar på att Intune ser datorns ID och inte datorns namn.<br>
<img width="1822" height="737" alt="image" src="https://github.com/user-attachments/assets/34831254-f718-4cd9-8223-06c7991c321f" />

<br>

[↑ Back to top](#innehållsförteckning)

# Kursmoment 5

## LT 9

<details>
<summary>Bilder LT 9</summary>

### Skärmbild av rolltilldelningen
<img width="836" height="755" alt="image" src="https://github.com/user-attachments/assets/73a0ab83-f98b-48c2-8ad0-ebb7896774dd" />

<br>

### Skärmbild på MIWI-Helpdesk My permissions
<img width="798" height="717" alt="image" src="https://github.com/user-attachments/assets/be4c3c72-b857-4e97-b549-a9b0d9b2e7b7" />


</details>

### Övning 1 - Helpdeskroll med scope tags

### Användarens behörigheter

Användaren har tilldelats följande behörigheter, se tabell nedan, enligt uppgiften. Rollen följer principen "Least Privilege" och ger inte användaren mer behörighet än den som krävs för att utföra sitt arbete.<br>
Jag har valt behörigheter efter uppgiftens krav.

| Kategori | Behörighet |
| --- | --- |
| **Managed devices** | Read |
| **Remote tasks** | Sync devices, Reboot now, Collect diagnostics |
| **Device compliance** policies | Read |
| **Device configurations** | Read |
| **Mobile apps** | Read |
| **Organization** | Read |

### Användare

|Namn|Prefix|E-post|Grupp|
|:---|:---|:---|:---|
|Mikael Wikström|MIWI|miwi-helpdesk@fuedu.onmicrosoft.com|MIWI-SG-ADM-Helpdesk|

### Scope Tag

|Scope Tag|Tags|
|:---|:---|
|MIWI|MIWI-SG-DEV-Windows|

### Övning 2 - Verifiering av behörigheter

### Behörighetsmatris

| Test | Förväntat | Resultat |
|:---|:---|:---|
| **Se MIWI-W11 och Autopilot-datorn** | Ja | Ja |
| **Se någon annans dator** | Nej | Nej |
| **Synka MIWI-W11** | Ja | Ja |
| **Starta om Autopilot-datorn** | Ja | Ja |
| **Collect diagnostics på MIWI-W11** | Ja | Ja |
| **Wipe eller Retire** | Nej | Nej |
| **Se MIWI-Baskonfiguration** | Ja | Ja |
| **Ändra MIWI-Baskonfiguration** | Nej | Nej |
| **Se en profil utan taggen MIWI** | Nej | Nej |
| **Skapa en ny profil** | Nej | Nej |
| **Se MIWI 7-Zip 25.01** | Ja | Nej / Ja |
|**Set device name**|-|Nej / Ja|

Kan trycka på **Create** för att göra en ny **Configuration** profil, men får inte slutföra. Kan inte skapa nya.
**Problem:** Jag hade ställt in **Relate** istället för **Read** för **Mobile Apps**, fick lov att logga in och ut för att ändringen skulle gå igenom.<br>
Har ändrat **Set device name** till **Yes** men kan fortfarande inte ändra. Efter att ha ändrat **Managed devices** och lagt till **Update** kan jag byta namn på datorn.

[↑ Back to top](#innehållsförteckning)

## LT 10

<details>
<summary>Bilder LT 10</summary>

### Skärmbild av min registreringsbegränsning och dess prioritet
<img width="1340" height="795" alt="image" src="https://github.com/user-attachments/assets/29887cf8-4141-47c6-b713-d4cde4bde0ad" />

### Skolans certifikat verkar vara utgånget
<img width="621" height="221" alt="image" src="https://github.com/user-attachments/assets/b046b2d5-6e41-4c6f-9233-581ae78ec9d4" />

### Arbetsprofil på min Pixel 7
<img width="455" height="985" alt="image" src="https://github.com/user-attachments/assets/f80cadce-f94b-46a7-8c2d-afca30707394" />

### Bild på min Pixel 7 i Intune
<img width="1453" height="825" alt="image" src="https://github.com/user-attachments/assets/c08e7476-ca22-457c-add8-fbbd11600797" />

### Försök att ta screenshot
<img width="512" height="1028" alt="image" src="https://github.com/user-attachments/assets/fc515b4e-ae41-4078-96a1-f5563cfc6601" />

</details>

### Övning 1: Förberedelser för mobila plattformar

### Enrollment restrictions

Har skapat **enrollment restriction** som följer tabellen nedan.

| Typ | Platform | Personally owned |
|:---|:---|:---|
| **Android Enterprise (work profile)** | Allow | Allow |
| **Android device administrator** | Block | Block |

|Namn | Platform | 
|:---|:---|
|MIWI-Android|Android|

### Krav för Android i Intune

Har skapat en Pixel 7 med emulator, kör OS Android 14. (se [Enheter](#enheter))

<br>

Intune måste vara kopplad till **Google Play account**. Folkuniversitetets tenant är kopplad till Google.<br> 
För att hantera Apple-enheter krävs: **Apple MDM push certificate**, men det verkar som skolans har gått ut. (se Bilder LT10)<br>
Google play och Apple MDM är kopplade till skolans Tenant med två olika e-postadresser.<br>
**Gissning:** Gällande **Apple MDM push certificate** tror jag att möjligheten att hantera Apple-enheter inte längre fungerar om tiden har gått ut.<br>
Min gissning var fel, det är en grace period på 30 dagar efter den gått ut: **"When the certificate expires, there's a 30-day grace period to renew it."**

### Övning 2 - Android med arbetsprofil

### Val av enhet för övning
Använder emulator ~~Pixel 7~~ Pixel 10 med ~~Android 14~~ OS Android 17.<br>
**Ownership:** Personal<br>
**Discovered apps** tomt (iallafall direkt efter att mobilen blivit enrolled)

<br>

**Problem:** Fick error för min configuration. Jag råkade ställa in **Password** inställningarna för **Android 11 and earlier** ändrade det till senare versioner och då gick det.<br>
Upptäckte det genom att jag inte fick något krav på **PIN-kod** i Company Portal.<br>
Screenshots är blockerade av admin står det: **"Disabled by your admin"**. (se Bilder LT 10)<br>
Kan inte kopiera från **To Do List** men jag kan kopiera från min **privata** sida till **To Do List.** 

[↑ Back to top](#innehållsförteckning)

# Kursmoment 6

## LT 11

<details>
<summary>Bilder LT 11</summary>

### Felet jag får när jag försöker logga in, min VPN är inte problemet har testat att stänga av den
<img width="385" height="821" alt="image" src="https://github.com/user-attachments/assets/abcc8f60-9e01-445c-b8f6-59144654b585" />

### App protection
<img width="631" height="949" alt="image" src="https://github.com/user-attachments/assets/6cbff232-baa4-4264-abf9-d9c3b3e14e4d" />

### Selective wipe
<img width="2053" height="328" alt="image" src="https://github.com/user-attachments/assets/8ecd9c34-66a4-474b-aab9-fcffa285a07d" />

</details>

### Övning 1 - App protection policies

### Skillnader mellan Android och iOS

**Android** har **Screen capture and Google Assistant** det saknar **iOS**.<br>
**Android** använder lite andra namn tex: **Biometrics** medan **iOS** använder **Touch ID** eller **Face ID.**

<br>

Apparna som berörs av denna policy är: **Microsoft Edge, Microsoft Outlook och Microsoft Teams.**<br>
Tilldelad grupp är: **MIWI-SG-USR-Micke**<br>
Dataskydd och åtkomst se: Bilder LT 11

### Övning 2 - Test av dataskydd och selektiv rensning

### Testprotokoll

| Test | Förväntat | Resultat |
|:---|:---|:---|
| **PIN krävs när Edge öppnas med skolkontot** | Ja | Ja |
| **Kopiera text från Edge till en privat app** | Blockeras | Blockeras |
| **Klistra in text från en privat app i Edge** | Tillåts | Tillåts |
| **Skärmbild i Edge med skolkontot** | Blockeras | Blockeras |
| **Skärmbild i Edge med privat konto** | Tillåts | Tillåts |
| **Arbetskontot finns kvar efter selektiv rensning** | Nej | Nej |
| **Privata data finns kvar efter selektiv rensning** | Ja | Ja |

**Problem: Microsoft Edge** startar inte, försökt installera om, **Microsoft Edge Beta,** inget fungerar, gör en ny telefon.<br>
Jag lyckas inte få **Microsoft Edge** att fungera det startar inte, samma med **Outlook**. Har gjort samma tester med **Teams** istället.<br>
**App selective wipe** tar mycket lång tid, vet inte om det är för att jag kör med emulator. Sitter fortfarande fast i **pending** två timmar senare, gör ett nytt försök imorgon med en riktig mobiltelefon.<br>
Nästa morgon fortfarande **pending.**


### Test med personlig telefon

Jag har installerat Company Portal på min personliga telefon, appen frågade inte automatiskt om att skapa en arbetsprofil, jag fick starta det på egen hand. Uppe i det högra hörnet på appen fanns ett **!**, jag klickade där och kunde starta bygget av arbetsprofilen.<br>
**Problem:** när jag skulle skapa min arbetsprofil fick jag felet: Du har för många enheter registrerade. Jag trodde att de försvann när man använde **Delete** under **All devices** men tydligen ligger de kvar under användaren.<br>
För att ta bort enhet för att påverka **Limit restriction** gå till **All users** -> din användare -> **Devices** och ta sedan bort en enhet som du inte använder längre.<br>
Jag vet inte vad som är fel, jag kan inte logga in med mitt skolkonto i Edge, jag får fel 328.<br>
Kan logga in med skolkonto om jag går till: **https://myaccount.microsoft.com** men jag kommer inte längre sen, kan kopiera text från denna sida när jag är inloggad med skolkonto.<br>
**office.com** leder mig bara till en nedladdningssida, kan inte öppna **office** via Edge verkar det som.<br>
Felet **5objn** lyckas jag inte hitta mycket om, hittade ett svar från en Q&A på Microsoft Leran:
```
Thanks for posting your question to Microsoft Q&A Forum.

The error code 5objn you are encountering appears to be caused on this specific device, especially after device migrations, app updates, or when cached credentials conflict with the authentication flow.

The most likely solution is to clear the credentials cache that’s causing the conflict. I'd recommend you clear your device cache credentials first to ensure proper sign-in.
```
jag har testat detta men lyckas fortfarande inte.


<br>

Har jobbat med detta i två dagar nu och jag lyckas inte hitta en lösning. Testat 3 olika telefoner med emulator ingen startar **Edge**, andra webbläsare fungerar utan problem. Min personliga telefon fungerar **Edge** på, men jag kan inte logga in med skolkonto, privata konton fungerar utan problem.<br>
Inväntar nästa lektion.

<br>

**03-12-2026** Kan inte utföra uppgiften, kan inte logga in med mitt skolkonto på mobilen, varken Outlook eller Edge. Inväntar nästa lektion, eller svar från Miguel Vega. 

### Test med helt ny fysisk telefon Pixel 10a

Det verkar fungera nu, kan logga in i Edge med både privat och skolkonto, reglerna fungerar som förväntat. På sätt och vis kan jag ta en skärmbild när jag är inloggad med sklolkontot i Edge men bilden är helt svart, så det fyller sin funktion ändå.<br>
Efter många föröks och en ny telefon senare gick det att genomföra övningen, men jag får inte förväntat resultat till 100%. Jag får inget meddelande om att oragnisationen har tagit bort data i Edge efter selective wipe, men mitt skolkonto blir utloggat från Edge, däremot får jag **completed** i Intune, se bild.

[↑ Back to top](#innehållsförteckning)

## LT 12

<details>
<summary>Bilder LT 12</summary>
  
### Båda datorerna Compliant, inte gjort någon ändring på MIWI-Autopilot01
<img width="1040" height="473" alt="image" src="https://github.com/user-attachments/assets/f3e979ff-e1cc-485a-ba83-711d5023d531" />

### Dator redan krypterad
<img width="1481" height="1086" alt="image" src="https://github.com/user-attachments/assets/45f5f1ea-7f51-4c89-ac88-24548b4d114d" />

### Lyckas inte bryta kryptering på Autopiolot datorn, tog bort det på W11-Klient01 istället
<img width="1036" height="874" alt="image" src="https://github.com/user-attachments/assets/f14a57a4-9701-4227-8d37-71334be7d61e" />

### Compliance på mina datorer
<img width="726" height="451" alt="image" src="https://github.com/user-attachments/assets/741af4be-7514-417d-a39d-45511f5c9150" />

### Notis gällande organisationens krav på krypterad hårddisk
<img width="1384" height="891" alt="image" src="https://github.com/user-attachments/assets/852cb14f-9fd1-4924-b997-f87c579ba3ee" />


</details>

###  Övning 1 - Efterlevnadsprincip för Windows

### Configuration

Har skapat:

|Typ |Namn |
|:---|:---|
|**Notifications** |MIWI-Efterlevnad-Mejl |
|**Compliance policy**|MIWI-Efterlevnad-Windows|

Min dator MIWI-W11 verkar redan vara krypterad.<br>
Lyckades inte ta bort kyptering på W11-Autopilot01, tog bort det på W11-Klient01 och fick önskat resultat, W11-Klient01 visas som **Noncompliant.** <br>
Jag kan tänka mig att användare inte gillar att ha allt för komplicerade lösenord och om lösenorden måste bytas ofta kan vara iriterande. Lösenord är ändå något som används rätt ofta.<br>
Det tog ganksa lång tid att dekryptera hårddisken även om den inte var mycket på den, ca 1-2 min gissar jag på.


###  Övning 2 - Conditional Access

### Test av efterlevnadsprincip

**Inloggning MIWI-W11:** miwi-helpdesk@fuedu.onmicrosoft.com loggas in automatiskt i Edge, får även förfrågan om jag vill **Synca med Google data**.<br>
**Inloggning MIWI-Autopilot01:** Här fick jag krav på att gå igenom **Windows Hello for Business** och sätta en **PIN-kod**.<br>
Miwi Helpdesk loggas in automatiskt, båda mina datorer verkar vara krypterade. Ingen inloggning misslyckades.

### Din egen princip - Fjällbo Bygg AB

*Har tagit hjälp av AI för att komma fram till detta då vi inte har gjort egna Conditional Access Policies eller har behörighet för att skapa dem
### Blockera privata datorer
| Del | Ditt val |
|:---|:---|
| **Namn** | Fjällbo-Priv-Computer-Block|
| **Users och undantag** | All users förutom nödkonto|
| **Target resources** | Office 365|
| **Conditions** | Any device förutom Android iOS. Undantag för företagsdatorer filter: device.deviceOwnership -eq "Company"|
| **Grant** | Block access|
| **Hur du testar innan den slås på** | Testa med privat och företagsägd dator, aktivera Report-only i Conditional Access Policies|

### Fjällbo Bygg AB datorer
| Del | Ditt val |
|:---|:---|
| **Namn** | Fjällbo-Access-365|
| **Users och undantag** | All users förutom nödkonto|
| **Target resources** | Office 365|
| **Conditions** | Any device förutom Android och iOS|
| **Grant** | Grant access - enheten ska vara compliant|
| **Hur du testar innan den slås på** | Använda pilotgrupp med en compliant och noncompliant dator, aktivera Report-only i Conditional Access Policies|

### Privata mobiler
| Del | Ditt val |
|:---|:---|
| **Namn** | Fjällbo-Access-Outlook-Priv-Mobile|
| **Users och undantag** | All users förutom nödkonto|
| **Target resources** | Office 365|
| **Conditions** | Android och iOS|
| **Grant** | Grant access - krav app protection policy som tillåter Outlook|
| **Hur du testar innan den slås på**  | Testar med privat telefon att komma åt Outlook, med respektive utan App Protection, aktivera Report-only i Conditional Access Policies|

Tanken är att skapa tre Conditional Access policies, en som träffar företagsägda datorer, en som träffar Android / iOS och en som träffar privata datorer. Kravet för att få tillgång till Office 365 på datorer är att dom är markerade som Company Owned och ha en compliance policy för det.<br>
Privata datorer blockeras men undantag för Android iOS, och företagsdatorer.<br>
Privata mobiltelefoner ska ha krav på App Protection Policy och den ska enbart ge tillgång till Outlook.<br>

<br>

**Report-only** används för att testa en Conditional Access Policie innan den aktivera, den loggar resultatet utan att åtkomstkraven verkställs.


[↑ Back to top](#innehållsförteckning)

# Reflektioner och avslut

### Mina reflektioner

**Intune och tålamod** <br>
Det mesta under uppgifterna i denna kurs flöt på bra, det var några gånger som det krånglade till sig för mig och det kommer jag ta upp här.<br>
Något som jag själv måste bli bättre på är tålamod, när jag trycker på en knapp vill jag helst att det ska stå **Done** sekunden jag trycker, men det verkar inte fungera så i molnet. <br>
Många av de övningar vi gjorde tog tid innan de registrerades i Intune, det kan bli lite förvirrande eftersom vissa gånger kan en ändring i Intune registreras omedelbart och nästa gång du gör samma sak kan det ta flera minuter. 

<br>

**Att bli utelåst från sitt konto**<br>
Något av det som jag kommer ta med mig mest från dessa uppgifter är något som hände utanför själva kursmaterialet. Jag använder min personliga mobil till 
sammans med **Microsoft Authenticator**, jag kopplade den till mitt skolkonto för övningar och göra inloggning lättare.
Dock råkade jag tappa min mobil och den gick sönder, då förlorade jag helt plötsligt den möjligheten och när jag skaffade en ny mobil kunde jag inte använda mobilen som autenticator(den behövde verifieras). Jag fastnade i en loop av behovet av MFA för att verifiera min nya telefon
och enda möjligheten jag hade till MFA var min trasiga telefon. Dock var det ganska lätt att lösa eftersom du (Emanuel) hade behörighet att ta bort kravet på Authenticator. Hade det varit i en mer "realistisk" situation skulle det kunna vara mycket värre, speciellt om jag själv skulle vara den med behörigheterna att hantera dessa ärenden. Jag har tittat på lite lösningar till detta, tex skapa en passkey på min stationära dator eller skaffa en Yubico Security Key. Det verkar som att kvantresistent FIDO2-säkerhetsnycklar är under utveckling så det kanske är bättre 
att vänta med att köpa, så man får en uppdaterad version. Yubico Security Key saknar av säkerhetsskäl möjligheten att uppdateras.<br>
Det här var lite intressant också, när jag installerade **Microsoft Authenticator** och kopplade mitt skolkonto till appen, att koppla skolkontot till appen så verkar det vara tillräckligt med enbart lösenord, loggades jag automatiskt ut från mitt skolkonto på min stationära dator och när jag försökte logga in igen var det krav på verifiering. Min nya Authenticator app var inte giltigt och behöver sjävl verifieras från min gammla telefon.

<br>

**Problem under övningar** <br>
Där jag stötte på mest problem var under LT 11 övning 1 och 2. Jag ville testa att sätta upp en emulerad Android telefon, det var inga problem att koppla den till skolkontot eller liknande. Problemen började när jag skulle använda olika appar tex **Microsoft Edge** alla 3 telefoner jag testade på vägrade starta **Edge**
så jag kom inte vidare med övningen. Detta lyckades jag inte hitta någon lösning på, andra webbläsare fungerade felfritt bara **Edge** som krånglade. I en övning använde vi oss av **Edge** för att se om vi kunde kopiera text mellan vår privata del av telefonen och work delen. I övningen ingick: **Microsoft Edge, Microsoft Outlook och Microsoft Teams** och det enda programmet som startade var **Teams** men samma 	policy gällde här också så jag testade att kopiera text från **Teams** och vår 	policy fungerade som förväntat, det gick inte att kopiera från Work till Privat.<br>
I slutändan testa jag att göra uppgiften i min egen fysiska telefon, där startade alla appar men ett annat problem dök upp, jag kunde inte logga in med mitt skolkonto i **Edge**, felmeddelandet: **5objn** fick jag konstant, detta hittade jag inte heller någon lösning på, det närmaste jag hittade var en Q&A på Microsoft Learn
där andra användare fick samma felkod. Där föreslogs att tömma cache och installera om drabbade appar, men inget hjälpte. Likt i förra delen slutade det med att min telefon gick sönder och jag köpte en ny, efter det fungerade allt som tänkt. Tyvärr hittade jag inte orsaken till att min första fysiska telefon inte fungerade, kanske var den för gammal, säkerhetsuppdateringar hade upphört för den, men fortfarande skulle våra policies fungera för Android 15 och framåt.

<br>

**I en verklig situation**<br>
Redundans är ett ord som har varit som en röd tråd genom alla kurser och efter min lilla incident med telefonen förstår jag att detta inte bara gäller hårdvara. Redundans gällande även att komma åt resurser genom användare, tex nödkonton, mer än en typ av autentiseringsmetod för att verifiera vem man är m.m. är minst lika viktigt.
Att skapa någon form av redundans gällande verifiering av mig själv är något jag redan har börjat kolla på och måste lösa, har insett hur lätt det är att bli av med detta. Även att dokumentera detta på ett säkert sätt är något jag måste undersöka, en lapp under musmattan håller nog inte så länge.<br>
Att dokumentera på ett tydligt och säkert sätt är något jag kommer ta med mig, inte bara gällande egna konton och lösenord utan också tex grupper och användare i en organisation, här tror jag tydlighet är väldigt viktigt, tex grupper ska tydligt namnges och dokumenteras för syfte och funktion. Även noggranhet till tester innan man rullar ut nya funktioner och policies, tex med pilottester.

[↑ Back to top](#innehållsförteckning)


