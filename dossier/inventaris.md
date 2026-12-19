# Inventaris — Elektro Selders

CyFun Basic 2025, ID.AM-01.1 (hardware), ID.AM-02.1 (software en diensten), ID.AM-07.1 (gegevens). Opgesteld 2 december 2026 door de dienstverlener. Herziening: halfjaarlijks, samen met de toegangsrechten, en bij elke aankoop, vervanging of nieuwe dienst.

## 1. Hardware (ID.AM-01.1)

| Toestel | Merk / model | Functie | Gebruiker | Software / firmware | Netwerk | Nazicht |
|---|---|---|---|---|---|---|
| Router | ASUS RT-AX55 | kantoornetwerk, wifi, firewall, gastnetwerk | zaakvoerder | firmware 3.0.0.4.386_53370 (10-11-2026) | grens kantoor/internet | 21-11-2026 |
| Kantoor-pc | Windows 11 Enterprise 26H2 (lab: VirtualBox-VM Win11-Lab) | administratie, e-mail, facturatie | zaakvoerder | Windows Update automatisch | kantoornetwerk, bekabeld, achter de router | 22-11-2026 |
| Back-upschijf | WD Elements 1 TB, USB, NTFS | File History | zaakvoerder | — | geen; alleen aangesloten tijdens de back-up | 11-11-2026 |
| Smartphone | Samsung Galaxy A56, Android | authenticator-app (MFA mailbox en WordPress.com), telefonie | zaakvoerder | Android 15, beveiligingspatch 05-11-2026; updates door Samsung. Schermvergrendeling: pincode en vingerafdruk. Google Play Protect aan, geen schadelijke apps (11-12-2026) | kantoorwifi ElektroSelders; mobiele data | 11-12-2026 |
| Printer | Brother DCP-J1460DW, multifunctioneel | afdrukken, scannen | zaakvoerder | zelfde behandeling als de router: standaardwachtwoord van de beheerpagina wijzigen, firmware bijwerken | kantoorwifi ElektroSelders, 192.168.50.221 | 19-12-2026 (op het kantoornetwerk gezet) |

Niet aanwezig: server, NAS, vaste telefoon, kassasysteem, camera's.

## 2. Software en diensten (ID.AM-02.1)

| Software / dienst | Versie / plan | Waarvoor | Account | Updates door | Nazicht |
|---|---|---|---|---|---|
| Windows 11 Enterprise | 26H2 | besturingssysteem kantoor-pc | `David`, `labadmin` | Windows Update, automatisch | 11-11-2026 |
| Microsoft Edge | meegeleverd | browser | — | met Windows | 11-11-2026 |
| Microsoft Defender | meegeleverd | antimalware, firewall | — | automatisch | 21-11-2026 |
| File History | meegeleverd | back-up | — | met Windows | 11-11-2026 |
| Gmail (Google) | gratis | zakelijke e-mail, lotusflow.contact@gmail.com | zaakvoerder, MFA | Google | 11-11-2026 |
| WordPress.com | plan Premium, WordPress 7.1.5, thema "Elektro Selders" v2.9 | website lotusflow.net, klantenzone "Mijn Elektro" | eigenaar `lotusflowcontact` (MFA); rol Klant voor inhoud | WordPress.com (kern, Jetpack); thema door de dienstverlener via GitHub | 02-12-2026 |
| Vimexx | — | domein en DNS lotusflow.net | bestaand account | — | 26-11-2026 |
| Cal.com | gratis | online afspraken op /afspraak/ | gekoppeld aan de mailbox (Google) | Cal.com | 25-11-2026 |
| GitHub `davidgenyn/elektro-selders` | publiek | broncode van het thema, dossier | dienstverlener | — | 02-12-2026 |
| Microsoft 365 | — | **niet in gebruik** | — | — | — |

Geen andere software op de kantoor-pc. Elke installatie gebeurt via `labadmin` en wordt hier toegevoegd.

## 3. Gegevens (ID.AM-07.1)

| Gegevens | Waar | Persoonsgegevens | Belang | Beschermd door |
|---|---|---|---|---|
| Boekhouding, facturen, offertes | kantoor-pc, map Documenten | ja (klanten, leveranciers) | hoog: wettelijke bewaarplicht, nodig om te factureren | aanmelding pc, File History naar offline schijf |
| Klantgegevens (naam, adres, telefoon, installatie) | kantoor-pc, Documenten; klantenzone op de website | ja | hoog | idem; WordPress.com-account met MFA |
| Zakelijke e-mail | Gmail | ja | hoog: communicatie met klanten en leveranciers | wachtwoord + MFA; geen lokale back-up (open) |
| Website-inhoud, afspraken | WordPress.com, Cal.com | beperkt (contactformulier, afspraken) | middel: vindbaarheid, imago | handmatige export (XML) naar de kantoor-pc, mee met File History; thema en originele afbeeldingen in GitHub. Geen Jetpack-back-up op het plan Premium |
| Routerconfiguratie en -logs | router; opgeslagen logs in Documenten\Logs | nee (wel IP/MAC) | middel | routerbeheerder; opslaan op controledag |
| Windows-logs | kantoor-pc, winevt\Logs | beperkt | middel: bewijs bij incident | alleen `labadmin`; back-up open (4c) |
| Wachtwoorden, back-upcodes, wifi-sleutels | offline, bij de klant (zie incidentcontactblad) | nee | hoog | fysiek |

## 4. Prioriteit bij uitval (ID.AM-05.1)

1. Mailbox (klanten bereiken, offertes). 2. Kantoor-pc met Documenten (factureren). 3. Website (vindbaarheid, afspraken). 4. Router (zonder router werkt de pc via de gsm-hotspot). Herstelvolgorde en -tijden: `beleid/04-backup-en-herstelbeleid.md`.

## 5. Afvoer van toestellen en diensten (PR.DS-01.9)

- Pc of schijf die de zaak verlaat (verkoop, afvoer, herstelling buitenshuis): eerst de schijf wissen (Windows: "Deze pc opnieuw instellen" met "Station opschonen", of de schijf fysiek vernietigen). Noteren in de wijzigingstabel.
- Smartphone: fabrieksreset na verwijderen van het Google-account; authenticator eerst overzetten.
- Router en printer: fabrieksreset voor afvoer (wifi-sleutel en beheerderswachtwoord staan erin).
- Papier met klantgegevens: versnipperen.
- Domeinnaam lotusflow.net en WordPress.com-account: niet laten verlopen zonder beslissing; een verlopen domein kan door een ander worden geregistreerd en voor phishing op klanten worden gebruikt.

## 6. Wijzigingen

| Datum | Door | Wat |
|---|---|---|
| 02-12-2026 | dienstverlener | eerste versie; prioriteit en afvoer toegevoegd (uit CCB-sjabloon Assetmanagement) |
| 19-12-2026 | dienstverlener | printer van het thuisnetwerk naar het kantoornetwerk ElektroSelders gezet (192.168.50.221) |
