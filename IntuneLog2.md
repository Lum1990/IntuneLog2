# Intune Log - Kurs: Virtualisering och säkerhet i Intune

<details>
<summary>Senast uppdaterad</summary>
11-20-2026 - Börjar om med uppgifterna, Intunes update rings sluta fungera och jag lyckades inte fixa det. Ändringar för uppdateringar mellan Pilot datorer och Klientdatorer fungerade, men Intune visade att datorerna inte fanns i Intune sammtidigt som Intune sa att det var konflikt mellan datorerna.

</details>

## Innehållsförteckning

- [Behörigheter Microsoft Intune](#behörigheter-microsoft-intune)
- [Frågor skolans Intune och mitt eget konto](#frågor-skolans-intune-och-mitt-eget-konto)

  ---

|Namn|Prefix|Datum|
|:---|:---|:---|
|Mikal Wikström|Miwi|09-11-2026|

#### Datorer
|OS|Datorn Namn|Skapad|Hyper-V namn|Kontrollpunkter|
|:---|:---|:---|:---|:---|
|Windows 10 Enterprise Evaluation|MIWI-W11|06-11-2026|W11-Klient01|Ren installation - (06/11/2026 - 13:40:45)<br>Entra joined - (09/11/2026 - 08:27:20)|
|Windows 10 Enterpirse Evaluation|MIWI-4852|06-11-2026|W11-Autopilot||

# Frågor skolans Intune och mitt eget konto

<details>
<summary>Svar</summary>

## Intune admin center
 
**Ungefär hur många Windows-enheter hanterar skolan?**

66 Windows maskiner och en ensam liten Linux

Totalt: 67 maskiner 

<img width="1684" height="254" alt="image" src="https://github.com/user-attachments/assets/fdb1a479-2389-4baa-b582-a3d93cdf6635" />


 
**Vilket tenantnamn visas, och vad står vid MDM authority?**

Tenant name: fuedu.onmicrosoft.com 

MDM authority: Microsoft Intune 

**Vilka plattformar finns som flikar?**

Windows, Appel Mobile, macOS, Andriod, Linux.

**Hur många medlemmar har gruppen MVT-25-Intunes, och vilken roll har den fått?**

Medlemmar: 35

Roller: Hittade inga roller för MVT-25-Intunes.

<img width="514" height="381" alt="image" src="https://github.com/user-attachments/assets/946fe598-6c3e-4156-adce-d276c71195a3" />

## Entra ID

**Vilken Usage location och vilken Department har ditt konto?**

Usage location: Sweden

Department är tomt för mitt konto.


 
</details>
<br>

Kan skapa och ta bort grupper i Intune

---

<br>

# Behörigheter Microsoft Intune

<img width="788" height="280" alt="image" src="https://github.com/user-attachments/assets/6921a8dd-d8ca-4a49-a1c6-1bb91cf78238" />
<br>

**Skärmdump av assigned roles.**

<br>

- [x] Microsoft Intune Plan 1
- [x] Microsoft Entra ID P1
- [x] Microsoft 365 Apps for Enterprise
- [ ] Microsoft Defender for Endpoint
<img width="1127" height="261" alt="image" src="https://github.com/user-attachments/assets/d4a8020b-79d2-4899-8710-cd8fdce6f04a" />

<br>

**Skärmdum från Licenses i Azure, Defender for Endpoint saknas i listan under Microsoft 365 A5.**
 
<br>

<img width="754" height="268" alt="image" src="https://github.com/user-attachments/assets/bbf2e96d-98d1-490a-90e1-000f7ba60aef" />

<be>

**Skärmdump från My Permissions, behörighet saknas.**<br>

<br>
