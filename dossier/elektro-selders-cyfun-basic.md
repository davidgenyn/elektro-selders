# Dossier CyFun Basic — Elektro Selders

| | |
|---|---|
| Klant | Elektro Selders, elektricien, Achel (testklant, fictief bedrijf) |
| Dienstverlener | Weblotus, David Genyn |
| Kader | CyFun Basic, Centrum voor Cybersecurity België, CyFun 2025, versie 2025-10-01 |
| Vorig niveau | CyFun Small, afgerond 11 november 2026 (`elektro-selders-cyfun-small.md`) |
| Datum opmaak | 21 november 2026 |
| Laatste bijwerking | 11 december 2026 |
| Status | In uitvoering. Stap 1 firewall aangetoond; stap 2 logs ingericht (back-up van de logs open, 4c); stap 3 toegangsrechten vastgelegd; stap 4 inventaris vastgelegd, WordPress.com-account beveiligd; stap 5 beleid goedgekeurd 03-12-2026; verificatie gestart (`verificatie.md`). |

Bron: `CyFun2025_Booklet-BASIC.pdf` (CCB). Basic telt 34 eisen in 6 functies; 13 daarvan zijn key measures (Annex A). Het CCB schrijft dat de key measures op dit niveau verplicht aangepakt moeten worden.

## 1. Scope

Overgenomen uit het Small-dossier, ongewijzigd:

- Eén router: ASUS RT-AX55 (speelt de rol van de providerrouter van de klant).
- Eén kantoor-pc: Windows 11 Enterprise (in het lab: virtuele machine Win11-Lab in VirtualBox, evaluatieversie 26H2).
- Eén externe USB-schijf voor back-up (WD Elements, 1 TB, NTFS).
- Eén zakelijke mailbox (Gmail, lotusflow.contact@gmail.com).
- Kantoorwifi en gastwifi.
- Geen server. Geen toegang op afstand (geen VPN, geen extern bureaublad).
- Microsoft 365: niet in scope.

Toegevoegd op 02-12-2026 (zie `inventaris.md`): smartphone Samsung Galaxy A56 (authenticator-app), printer Brother DCP-J1460DW (wifi), website op WordPress.com (lotusflow.net) met Vimexx (DNS) en Cal.com (afspraken).

Schema van de opstelling: `schema-lab.html`.

## 2. Uitgevoerde maatregelen

| Eis | Maatregel | Datum | Bewijs |
|---|---|---|---|
| PR.IR-01.1 | Nulmeting routerfirewall: firewall aan (standaard), DoS-beveiliging uit, pakketlogging "Geen", ping vanaf WAN uit, IPv6-firewall aan | 21-11-2026 | `bewijs/2026-11-21_fw_asus-firewall-voor.png` |
| PR.IR-01.1, DE.AE-03.1 | Routerfirewall geconfigureerd: DoS-beveiliging aan, pakketlogging "Beide" (toegelaten en geweigerde pakketten naar het systeemlogboek), ping vanaf WAN uit | 21-11-2026 | `bewijs/2026-11-21_fw_asus-firewall-na.png` |
| DE.CM-01.1 | Windows Defender Firewall op de kantoor-pc: aan voor de profielen Domein, Privé en Openbaar | 21-11-2026 | `bewijs/2026-11-21_fw_windows-firewall-3-profielen.png` |
| PR.IR-01.1 | Kantoor-pc achter de router gehangen (lab: VirtualBox bridged op de wifi-kaart, voorheen NAT). Adres 192.168.50.245, gateway 192.168.50.1 (ASUS). Internet getest. | 21-11-2026 | `bewijs/2026-11-21_fw_vm-ipconfig-achter-asus.png` |
| DE.CM-01.1 | Netwerkprofiel kantoor-pc op Privé gezet (kantoornetwerk); firewallprofiel Privé actief | 21-11-2026 | `bewijs/2026-11-21_fw_windows-netwerkprofiel-prive.png` |
| PR.PS-04.1 | Nulmeting Windows-logs als Standard user `David`: logs aanwezig, "Overwrite events as needed"; Security-log en een deel van de Administrative Events niet leesbaar ("Access is denied") | 21-11-2026 | `bewijs/2026-11-21_log_eventviewer-overzicht-david.png`, `…_log_eventviewer-access-denied-david.png` |
| PR.PS-04.1 | Logcontrole als beheerder `labadmin`: Administrative Events nagekeken en geduid (zie 4a) | 21-11-2026 | `bewijs/2026-11-21_log_admin-events-labadmin.png`, `…_log_event-2042.png` |
| DE.AE-03.1 | Security-log nulmeting: 20 MB, oudste events overschreven, geen bewaartermijn | 22-11-2026 | `bewijs/2026-11-22_log_security-properties-voor.png` |
| DE.AE-03.1 | Security-log ingesteld: 100 MB, "Archive the log when full, do not overwrite" (archieven in `C:\Windows\System32\winevt\Logs`); niets gaat verloren | 22-11-2026 | `bewijs/2026-11-22_log_security-properties-na.png`, `…_log_winevt-logs-map.png` |
| DE.AE-03.1 | Routerlog nagekeken (Systeemlogboek): firewall logt sinds 21-11-2026 (DROP van broadcasts op WAN; aanmeldingen op de beheerpagina). Geen externe logserver; log staat in het geheugen van de router en verdwijnt bij herstart. Log opgeslagen als bestand op de kantoor-pc | 22-11-2026 | `bewijs/2026-11-22_log_asus-syslog.png` (logregels afgesneden: bevatten MAC- en IP-adressen) |
| PR.AA-05.1, 05.2, 05.3 | Toegangsrechten vastgelegd: alle accounts en rechten per systeem, bedrijfskritieke informatie en wie erbij kan, least privilege per account, beheer en halfjaarlijkse herziening | 22-11-2026 | `toegangsrechten.md` |
| PR.AA-01.1, GV.RR-04.1 | Nulmeting WordPress.com-eigenaarsaccount `lotusflowcontact`: geen wachtwoord ingesteld (aanmelding via e-maillink), geen tweestapsverificatie, geen herstel-e-mail | 29-11-2026 | `bewijs/2026-11-29_wp_wordpresscom-beveiliging-voor.png` |
| PR.AA-01.1, GV.RR-04.1 | WordPress.com-eigenaarsaccount: wachtwoord ingesteld (wachtzin, anders dan Gmail), tweestapsverificatie met authenticator-app, back-upcodes offline, herstel-e-mail toegevoegd | 02-12-2026 | `bewijs/2026-12-02_wp_wordpresscom-beveiliging-na.png` |
| ID.AM-01.1, 02.1, 07.1 | Inventaris opgesteld: hardware, software en diensten, gegevens | 02-12-2026 | `inventaris.md` |
| GV.PO-01.1, GV.OC-03.1, GV.RM-03.1, ID.RA-01.1, ID.RA-05.1, ID.AM-05.1 | Cyberbeveiligingsbeleid met rollen, wettelijke eisen, risicostrategie en risicoanalyse (10 dreigingen), prioritering | 02-12-2026 | `beleid/00-cyberbeveiligingsbeleid.md` |
| PR.AA-01.1 | Wachtwoordenbeleid | 02-12-2026 | `beleid/01-wachtwoordenbeleid.md` |
| PR.IR-01.1, PR.AA-03.1 | Netwerkbeveiligingsbeleid | 02-12-2026 | `beleid/02-netwerkbeveiligingsbeleid.md` |
| ID.AM-08.2 | Beleid updates en kwetsbaarheden | 02-12-2026 | `beleid/03-updatebeleid.md` |
| PR.DS-11.1, RC.RP-01.1 | Back-up- en herstelbeleid met RPO/RTO en rampscenario's | 02-12-2026 | `beleid/04-backup-en-herstelbeleid.md` |
| PR.AT-01.1 | 10 gouden regels, te ondertekenen door elke gebruiker | 02-12-2026 | `beleid/05-10-gouden-regels.md` |
| PR.DS-01.9, ID.AM-05.1 | Afvoer van toestellen en prioritering toegevoegd aan de inventaris | 02-12-2026 | `inventaris.md`, deel 4 en 5 |
| RS.MA-01.1, RS.CO-02.1, ID.IM-03.1 | Incidentcontactblad uitgebreid: classificatie, wie beslist, datalekmelding GBA, evaluatie na incident | 02-12-2026 | `incidentcontactblad-sjabloon.md` |

Alle beleidsdocumenten zijn gebaseerd op de CCB-sjablonen voor CyFun Basic (cyfun.eu, toolbox, NL), ingekort tot wat voor een eenmanszaak geldt. Ze gelden pas na goedkeuring en ondertekening door de zaakvoerder (versietabel in elk document).
| PR.PS-05.1 | Webfilter: Edge met Microsoft Defender SmartScreen aan, "Block potentially unwanted apps" aan (was uit), "Website typo protection" aan, "Automatic HTTPS" aan (was uit), "Enhance your security on the web" op Balanced (was uit) | 02-12-2026 | `bewijs/2026-12-02_filter_edge-smartscreen.png` |
| PR.PS-05.1 | E-mailfilter: Gmail-spamfilter actief (4 berichten in Spam); geen eigen filters of uitzonderingen, geen geblokkeerde adressen | 02-12-2026 | `bewijs/2026-12-02_filter_gmail-spam-map.png` (lijst afgesneden: bevat adressen), `…_filter_gmail-filters-geen.png` |
| PR.AA-01.1 | Windows Account Lockout Policy nagekeken: 10 pogingen, 10 minuten vergrendeld, teller reset na 10 minuten, ook voor Administrator (standaardwaarden, conform beleid 01) | 02-12-2026 | `bewijs/2026-12-02_lockout-windows-account-lockout-policy.png` |
| DE.CM-03.1 | Nulmeting router: AiProtection uit; ingebouwde beveiligingsscan meldt 4 risico's: UPnP aan, boosaardige-siteblokkering uit, preventie geïnfecteerde apparaten uit (en één dat na het aanzetten verdween) | 02-12-2026 | `bewijs/2026-12-02_aiprot_asus-aiprotection-off-4-risico.png`, `…_aiprot_asus-scan-3-oranje.png` |
| PR.IR-01.1 | Correctie op Small punt 4: UPnP uitgeschakeld (WAN > Internetverbinding); DNS Rebind protection ingeschakeld | 02-12-2026 | `bewijs/2026-12-03_aiprot_asus-scan-2-oranje-upnp-uit.png` |
| DE.CM-03.1 | AiProtection (Trend Micro) ingeschakeld: blokkeren van boosaardige sites, two-way IPS, preventie en blokkering van geïnfecteerde apparaten. Routerscan: 15 veilig, 0 risico. Beslissing zaakvoerder na afweging (zie 4, AiProtection) | 03-12-2026 | `bewijs/2026-12-03_aiprot_asus-aiprotection-on-15-veilig.png` |
| GV.PO-01.1, PR.AT-01.1 | Beleid 00–05 goedgekeurd door de zaakvoerder; 10 gouden regels aanvaard | 03-12-2026 | versietabellen in `beleid/`; ondertekentabel in `beleid/05` |
| DE.CM-01.2 | Windows Security-aanbevelingen nagelopen: "Block potentially unwanted apps" in Defender aangezet; Microsoft-account en OneDrive bewust afgewezen (lokale accounts, offline back-up). Local Security Authority protection: aan. Memory integrity (Core isolation): **kan niet aan in de VM** (stuurprogramma's VirtualBox); bij een fysieke pc verplicht aan | 03-12-2026 | `bewijs/2026-12-03_defender-home-4-aanbevelingen.png`, `…_defender-core-isolation-vm-beperking.png` |
| ID.AM-08.2 | Smartphone (Samsung Galaxy A56) bijgewerkt: Android 15, beveiligingspatch van 05-10-2026 naar 05-11-2026 | 05-12-2026 | `bewijs/2026-12-05_smartphone-android-patchniveau.png` |
| ID.RA-05.1 (dreiging 7) | Smartphone met de authenticator-app: schermvergrendeling met pincode en vingerafdruk | 05-12-2026 | `bewijs/2026-12-05_smartphone-schermvergrendeling.png` |
| DE.CM-01.2 | Smartphone: Google Play Protect nagekeken. "Geen schadelijke apps gevonden" (scan 11-12-2026 20:42, 87 apps); "Apps scannen met Play Protect" en "Detectie van schadelijke apps verbeteren" staan aan | 11-12-2026 | `bewijs/2026-12-11_smartphone-play-protect.png`, `bewijs/2026-12-11_smartphone-play-protect-instellingen.png` |
| ID.AM-01.1 | Smartphone verbonden met het kantoornetwerk ElektroSelders, niet met het gastnetwerk | 05-12-2026 | `bewijs/2026-12-05_smartphone-wifi-kantoornetwerk.png` (lijst van andere netwerken afgesneden) |
| DE.AE-03.1 | Back-up van de Windows-logs geregeld: Security-log geëxporteerd met `wevtutil epl Security` naar Documents\Logs (22,6 MB), meegenomen door File History. Maandelijks op de controledag. Open punt 4c gesloten | 09-12-2026 | `bewijs/2026-12-09_ctrl_security-log-export.png` |
| PR.PS-04.1, DE.AE-03.1, ID.AM-08.2, PR.DS-11.1 | **Eerste controledag (routine 4b) uitgevoerd**, zie 4d | 10-12-2026 | `bewijs/2026-12-10_ctrl_*.png`, `2026-12-11_ctrl_documents-logs.png` |

## 3. Toets aan het Basic-document (CCB, CyFun 2025, versie 2025-10-01)

Elke eis, met de stand op 21 november 2026. "Aangetoond" = maatregel met datum en bewijs in dit dossier of in het Small-dossier. "Gedeeltelijk" = een deel is aangetoond, een deel van wat Basic vraagt niet. "Afwezig" = niets in de dossiers. Of een eis conform is, beslist de verificateur.

### Key measures (13)

| Eis | Omschrijving | Stand | Waar / wat ontbreekt |
|---|---|---|---|
| ID.AM-08.2 | Patches en beveiligingsupdates geïnstalleerd | Aangetoond | Small: Windows Update, routerfirmware; maandelijkse controle (Small 5d). Smartphone: patch 05-11-2026 (05-12-2026) |
| PR.AA-01.1 | Identiteiten en wachtwoorden beheerd | Aangetoond | `toegangsrechten.md`, beleid 01, lockoutbeleid aangetoond |
| PR.AA-03.2 | MFA bij toegang op afstand | Aangetoond | Geen toegang op afstand in scope; mailbox met MFA (Small punt 1) |
| PR.AA-05.1 | Toegangsrechten bepaald, beheerd, afgedwongen, herzien | Aangetoond | `toegangsrechten.md`; herziening halfjaarlijks, eerste nog uit te voeren |
| PR.AA-05.2 | Wie heeft toegang tot bedrijfskritieke informatie, en hoe | Aangetoond | `toegangsrechten.md`, deel 2 |
| PR.AA-05.3 | Least privilege | Aangetoond | `toegangsrechten.md`, deel 3; Standard user zonder leesrecht op Security-log aangetoond 21-11-2026 |
| PR.AA-05.4 | Niemand admin voor dagelijks werk | Aangetoond | Small punt 6: `labadmin` / `David` |
| PR.DS-11.1 | Back-up op een ander systeem | Aangetoond | Small punt 5: File History naar externe schijf, restore getest |
| PR.PS-04.1 | Logs bijgehouden, gedocumenteerd, gemonitord | Aangetoond | Routine 4b, eerste uitvoering 10-12-2026 (4d) |
| PR.IR-01.1 | Firewall op alle netwerken, geconfigureerd en onderhouden | Aangetoond | Dit dossier, 21-11-2026 |
| PR.IR-01.2 | Segmentatie | Gedeeltelijk | Gastnetwerk gescheiden en getest (Small punt 4). Verder niets |
| DE.CM-01.2 | Antimalware geïnstalleerd en bijgewerkt | Aangetoond | Defender op de pc (Small punt 3; EICAR-test 03-12-2026). Smartphone (Samsung A56): Google Play Protect aan, geen schadelijke apps (11-12-2026) |
| DE.AE-03.1 | Logging van beveiligingstools aan, geback-upt, bewaard, nagekeken | Aangetoond | Logging aan; bewaartermijn vastgelegd; maandelijkse export naar Documents\Logs (File History); routine 4b uitgevoerd 10-12-2026 |

### Overige eisen (21)

| Eis | Omschrijving | Stand | Waar / wat ontbreekt |
|---|---|---|---|
| GV.OC-03.1 | Wettelijke en reglementaire eisen geïdentificeerd | Aangetoond | beleid 00, deel 4 |
| GV.RM-03.1 | Strategie voor cyberrisico's | Aangetoond | beleid 00, deel 5 |
| GV.RR-04.1 | Personeel met toegang tot kritieke info geauthenticeerd | Gedeeltelijk | Persoonlijke accounts; MFA op mailbox en WordPress.com. Lokale Windows-accounts zonder MFA |
| GV.PO-01.1 | Beleid en procedures vastgelegd, goedgekeurd, gecommuniceerd | Aangetoond | beleid 00–05, goedgekeurd 03-12-2026; beleid 06, goedgekeurd 19-12-2026; jaarlijkse herziening |
| ID.AM-01.1 | Inventaris infrastructuur | Aangetoond | `inventaris.md`, deel 1; smartphone nagekeken 05-12-2026; firmware printer nog na te kijken |
| ID.AM-02.1 | Inventaris software en diensten | Aangetoond | `inventaris.md`, deel 2 |
| ID.AM-05.1 | Prioritering van middelen | Aangetoond | `inventaris.md` deel 4; beleid 00 deel 5 |
| ID.AM-07.1 | Gegevens geïdentificeerd | Aangetoond | `inventaris.md`, deel 3 |
| ID.RA-01.1 | Dreigingen en kwetsbaarheden geïdentificeerd | Aangetoond | beleid 00, deel 5 (10 dreigingen) |
| ID.RA-05.1 | Risicoanalyse | Aangetoond | beleid 00, deel 5: kans, impact, maatregel, restrisico |
| ID.IM-03.1 | Evaluatie na incident | Aangetoond | incidentcontactblad, "Na het incident" |
| PR.AA-03.1 | Wifi veilig ingesteld, beheerd en gemonitord | Gedeeltelijk | Instellingen aangetoond (Small punt 4); monitoring niet |
| PR.AA-06.1 | Fysieke toegang ("should") | Gedeeltelijk | beleid 06 fysieke toegang, goedgekeurd 19-12-2026; toepassing bij de klant (lab: geen kantoor); advies Small 5c |
| PR.AT-01.1 | Opleidingsprogramma | Aangetoond | 10 gouden regels aanvaard 03-12-2026; jaarlijkse herhaling en bij elke nieuwe gebruiker |
| PR.DS-01.9 | Veilige afvoer van toestellen | Aangetoond | `inventaris.md`, deel 5 |
| PR.PS-05.1 | Web- en e-mailfilters | Aangetoond | Edge SmartScreen; Gmail-spamfilter |
| DE.CM-01.1 | Firewall aan de netwerkgrens en op de endpoints | Aangetoond | Dit dossier, 21-11-2026 |
| DE.CM-03.1 | Gebruikersgedrag gemonitord | Aangetoond (Basic-niveau) | Endpoint: Defender met realtime- en cloudbescherming, Edge SmartScreen. Netwerk: AiProtection op de router. Geen EDR/NDR/ITDR: bewuste keuze zonder abonnement; de richtlijn zegt "should be considered" |
| RS.MA-01.1 | Incidentresponsplan met rollen en bevoegdheden | Aangetoond | incidentcontactblad: eerste handelingen, classificatie, wie beslist, wie gebeld wordt |
| RS.CO-02.1 | Incidentinformatie naar personeel | Aangetoond | incidentcontactblad (mondeling verwittigen) en evaluatie na incident |
| RC.RP-01.1 | Herstelproces voor rampen en incidenten | Aangetoond | beleid 04, deel 3: ransomware, defect/diefstal, brand/water/inbraak, mailbox, website |

### Telling

| | Alle 34 | Key measures (13) |
|---|---|---|
| Aangetoond | 30 | 12 |
| Gedeeltelijk | 4 | 1 |
| Afwezig | 0 | 0 |

## 4. Afspraken en open punten

- Verschil lab/klant: de ASUS hangt met zijn WAN-poort achter de thuisrouter (WAN IP 192.168.1.5), niet rechtstreeks aan internet. Bewijs: `bewijs/2026-11-21_asus-netwerkkaart-wan.png`. Bij een klant is de router de grens met internet.
- Het lab-verschil uit het Small-dossier (kantoor-pc via NAT van VirtualBox, niet achter de ASUS) is op 21-11-2026 weggewerkt: de pc hangt nu achter de ASUS, zoals bij een klant.
- **4a. Logcontrole 21-11-2026, bevindingen:** event 2042 "Windows Firewall With Advanced Security, Config Read Failed, Config 18, Access is denied", tweemaal bij elke start. Bekend Microsoft-probleem in Windows 11 24H2 sinds de preview-update van juni 2025; de firewall werkt (drie profielen aan). Genegeerd. Bron: Microsoft Q&A, november 2026. Service Control Manager 7023 "Downloaded Maps Manager": kaartendienst, niet in gebruik, genegeerd. DistributedCOM 10016, DeviceSetupManager 137, TPM-WMI 1040, User Device Registration 360: standaardruis bij opstarten. Geen Critical bij de herstart van 21-11-2026.
- **4b. Logcontrole, routine:** op de maandelijkse controledag (Small 5d), als beheerder: Event Viewer > Custom Views > Administrative Events, Errors en Criticals sinds de vorige controle duiden; Windows Logs > Security, mislukte aanmeldingen (4625) nakijken. Router: Systeemlogboek nakijken op onbekende aanmeldingen (`HTTPD: [LOGIN]`) en met Opslaan als bestand bewaren in Documenten\Logs (bestandsnaam = datum). Jaarlijks: archieven van het Security-log ouder dan twee jaar verwijderen. Uitgevoerd op 21/22-11-2026 door de dienstverlener.
- **4c. Back-up van de logs, gesloten 09-12-2026:** File History neemt `winevt\Logs` niet mee; daarom op elke controledag, als beheerder: `wevtutil epl Security C:\Users\David\Documents\Logs\Security-<datum>.evtx`. Het routerlog wordt op dezelfde dag opgeslagen als `asus-syslog-<datum>.txt` in dezelfde map (vanuit een browser in de kantoor-pc, anders landt het op het verkeerde toestel). File History neemt beide mee.
- **4d. Controledag 10-12-2026 (eerste uitvoering van 4b), door de dienstverlener als `labadmin`:**
  1. Windows Update: up to date, laatste controle 10-12 11:44.
  2. Defender: quick scan 10-12 11:41, 30.858 bestanden, 0 bedreigingen; definities 10-12 11:44.
  3. Administrative Events sinds 21-11 (331): alleen gekende ruis (2042 bij elke start, 10016, 7023 Maps, 1040 TPM, 360 Entra). **Bevinding:** Explorer.EXE crasht bij openen (event 1000, 0xc0000409, driemaal om 14:09); na herstart van de pc verholpen. Opvolgen bij de volgende controledag.
  4. Security-log, mislukte aanmeldingen (4625): 12 sinds 11-11, alle op werkmomenten van de zaakvoerder/dienstverlener (eigen typfouten); geen patroon van buitenaf.
  5. Routerlog: 14 dagen actief; één aanmelding op de beheerpagina (laptop dienstverlener, 192.168.50.241). **Bevinding:** 85.217.140.x klopt sinds 03-12 onafgebroken aan op wisselende poorten, elke paar seconden; alles DROP. Vast scanadres, geen actie. Log opgeslagen in Documents\Logs.
  6. File History: aan, laatste kopie 10-12 14:05, 747 GB vrij.
  Volgende controledag: januari 2027.
- Verschil lab/klant: een echte ping of scan van buiten komt niet in het routerlog, want het publieke adres hoort bij de thuisrouter ervóór. Bij een klant is dat anders.
- Herziening toegangsrechten: halfjaarlijks, op dezelfde dag als het incidentcontactblad en de restore-test (Small 5a, 5b).
- De printer Brother DCP-J1460DW hangt op het kantoornetwerk ElektroSelders (sinds 19-12-2026) en krijgt dezelfde behandeling als de router: standaardwachtwoord van de beheerpagina wijzigen, firmware bijwerken.
- Open: firmware van de printer nakijken; restore-test van de website-export (import op een testsite) plannen; klantgegevens van "Mijn Elektro" zitten niet in de export; de gebruiker met rol Klant op WordPress.com heeft geen MFA (WordPress.com biedt dat alleen per WordPress.com-account).
- Open na stap 5: restore-test website. De tweede back-upschijf buiten het gebouw is een aanbeveling aan de klant (beleid 04), geen open punt van dit dossier.
- Bevinding 02-12-2026: Gmail zet de meldingen van de eigen WordPress-site (nieuwe klant, nieuwe gebruiker) in Spam, omdat WordPress.com ze verstuurt namens het Gmail-adres. Bij een klant betekent dat gemiste afspraken. Mogelijke oplossing: één filter "never send to Spam" voor het afzenderadres van WordPress.com, en alleen dat; of de meldingen laten versturen vanaf een WordPress.com-adres. Nog te beslissen.
- **AiProtection, afweging en alternatieven (03-12-2026):** met AiProtection aan stuurt de router de domeinnamen van bezochte sites en app-verkeer naar Trend Micro (zie de Trend Micro EULA op de router; uit te schakelen via Beheer > Privacy). Niet de inhoud van pagina's of mails. De zaakvoerder heeft dat aanvaard voor de bescherming die het geeft. Alternatieven, te kiezen per klant: (a) AiProtection uit, alleen Edge SmartScreen op de pc; dan geen detectie van besmette toestellen op het netwerk; (b) beveiligde DNS op de router (bv. Quad9: blokkeert bekende kwaadaardige domeinen voor alle toestellen, stuurt alleen DNS-vragen naar een stichting zonder logging per gebruiker); (c) AiProtection aan. Bij een klant met gevoelige surfgegevens (advocaat, arts) eerder (b).
- Nog geen correctie in het Small-dossier voor UPnP en DNS Rebind: Small is afgesloten; de correctie staat hier.
- Verschil lab/klant: Memory integrity (Core isolation) staat uit en kan niet aan in de VirtualBox-VM. Bij een klant-pc: aan, en controleren op de controledag.
- Lab-wijziging 03-12-2026: DMZ op de thuisrouter naar de ASUS (WAN vast 192.168.1.5), zodat internetverkeer bij de ASUS aankomt. Zie `schema-lab-ip.md`.
- **Back-up van de website, nagekeken 11-12-2026.** Jetpack VaultPress Backup vraagt het plan Business; de site staat op Premium, dus er is geen terugzetbare back-up bij WordPress.com. Ook "Mediabestanden exporteren" verwijst naar die dienst. Wat wel kan en gedaan is: Tools > Exporteren > Gehele inhoud; het XML-bestand (9 pagina's, stijlen, navigatie; 159 KB) staat op de kantoor-pc in `Documents\Website-bacckup` en gaat mee met File History. Het bestand bevat geen mediabestanden (alleen verwijzingen) en geen klantgegevens. De pagina's gebruiken 6 mediabestanden; van de foto's en het logo staan de originelen in GitHub. Beleid 04 aangepast. Bewijs: `bewijs/2026-12-11_website-*.png`.
- **Bevinding mediabibliotheek (11-12-2026):** 27 van de 33 mediabestanden worden op geen enkele pagina gebruikt: voorbeeldafbeeldingen van een eerder geïmporteerd sjabloon, dubbels, en een video van 1,1 GB die niets met de site te maken heeft. Opruimen is aan de zaakvoerder.
- Volgende stap: verificatie voortzetten (`verificatie.md`).

## 5. Klantgegevens op de website

De klantenzone "Mijn Elektro" op lotusflow.net bewaart per klant naam, e-mail, telefoon, adres en installatiegegevens. Dat zijn persoonsgegevens onder de AVG (`inventaris.md`, deel 3). Geen wachtwoorden van klanten in eigen beheer, geen betaalgegevens.

Wie beschermt wat:
- **WordPress.com (Automattic)** host de site: servers, updates van WordPress en Jetpack, firewall, HTTPS, en de verwerkersovereenkomst (Automattic Data Processing Addendum, AVG-conform). Stand: aangevraagd en ontvangen op 11-12-2026, niet teruggestuurd (lab); de overeenkomst is dus niet gesloten. Bij een echte klant vult de klant ze zelf in en stuurt hij ze terug. Bewijs: `bewijs/2026-12-11_wordpress-dpa-aanvraag.png`, `bewijs/2026-12-11_wordpress-dpa-mail-automattic.png`. De meeste datalekken bij websites komen van niet-bijgewerkte zelf gehoste sites, lekke plugins of gestolen beheerderswachtwoorden. De eerste twee gelden hier niet (geen plugins, hoster werkt bij); de derde is gedekt door wachtwoord + MFA sinds 02-12-2026.
- **De zaakvoerder** is het zwakste punt: wie zijn WordPress.com-account overneemt, heeft alle klantgegevens. Bescherming: MFA, 10 gouden regels, phishingoefening (verificatie test 7).
- **De klantaccounts** op Mijn Elektro hebben een wachtwoord zonder MFA (niet mogelijk op dit plan). Een klant met een zwak wachtwoord riskeert zijn eigen gegevens, niet die van anderen.

Afspraak: **dataminimalisatie.** Alleen wat de klant online nodig heeft, staat in de klantenzone; adres en installatiedetails horen in Documenten op de kantoor-pc, tenzij de klant ze zelf online moet kunnen zien. Jaarlijks nakijken welke velden echt nodig zijn. Wat niet online staat, kan niet online lekken.

## 6. Bijlagen

- `bewijs/2026-11-21_*.png`, `bewijs/2026-11-22_*.png`: schermafbeeldingen (bestandsnaam = datum, onderwerp).
- `toegangsrechten.md`: accounts, rechten, kritieke informatie, herziening.
- `inventaris.md`: hardware, software en diensten, gegevens, prioriteit, afvoer.
- `verificatie.md`: tests van buitenaf en van binnenuit, met resultaat.
- `beleid/00` t.e.m. `05`: cyberbeveiligingsbeleid, wachtwoorden, netwerk, updates, back-up en herstel, 10 gouden regels.
- Small-dossier en bijlagen: `elektro-selders-cyfun-small.md`, `incidentcontactblad-sjabloon.md`, `schema-lab.html`.
