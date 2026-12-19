# Dossier cyberbeveiliging — Elektro Selders

**Leesvolgorde:** deze pagina, dan `elektro-selders-cyfun-basic.md`. De rest is onderbouwing.

## Samenvatting

| | |
|---|---|
| Klant | Elektro Selders, elektricien, Achel. Testklant: fictief bedrijf, echt lab |
| Dienstverlener | Weblotus, David Genyn |
| Kader | CyberFundamentals (CyFun) van het Centrum voor Cybersecurity België |
| Niveau Small | Afgerond 11-11-2026. 7 punten, alle conform |
| Niveau Basic | CyFun 2025, versie 2025-10-01: 34 eisen, 13 key measures. Stand 11-12-2026: **30 aangetoond, 4 gedeeltelijk, 0 afwezig**. 12 van 13 key measures volledig |
| Beleid | 6 documenten, gebaseerd op de CCB-sjablonen, goedgekeurd door de zaakvoerder op 03-12-2026 |
| Verificatie | 10 tests uitgevoerd (van buitenaf, van binnenuit, herstel, mens, website). 6 geslaagd, 4 met bevinding |
| Bewijs | 72 schermafbeeldingen in `bewijs/`, bestandsnaam = datum + onderwerp; wachtwoorden, sleutels, adressen en publieke IP's afgedekt |
| Periode | 10-11-2026 tot 11-12-2026, elf werksessies |

Wat er beveiligd is: één router (ASUS RT-AX55), één kantoor-pc (Windows 11), één back-upschijf, één zakelijke mailbox (Gmail), één website (WordPress.com), één smartphone, één printer. Geen server, geen toegang op afstand, geen Microsoft 365.

## Bestanden

| Bestand | Wat | Voor wie |
|---|---|---|
| `elektro-selders-cyfun-basic.md` | Het hoofddossier Basic: scope, uitgevoerde maatregelen met bewijs, toets per eis, open punten, klantgegevens op de website | verificateur, klant |
| `elektro-selders-cyfun-small.md` | Het afgeronde Small-dossier (nulmeting, maatregelen, afspraken) | verificateur |
| `verificatie.md` | De 10 tests met resultaat en gevolg | verificateur, klant |
| `zelfevaluatie-voorbereiding.md` | Maturiteitsscores (documentatie/uitvoering, 1–5) per eis, met het resultaat van de officiële CCB-tool | dienstverlener |
| `CyFun2025_Self-Assessment_BASIC_Elektro-Selders_2026-12-11_TEST.xlsx` | De officiële CCB-zelfevaluatietool (CyFun 2025 Basic), ingevuld op 11-12-2026; gemarkeerd als testlabo | dienstverlener |
| `inventaris.md` | Hardware, software en diensten, gegevens, prioriteit, afvoer | klant (bijhouden) |
| `toegangsrechten.md` | Accounts, rechten, kritieke informatie, least privilege, herziening | klant (bijhouden) |
| `incidentcontactblad-sjabloon.md` | Wie bellen, eerste handelingen, classificatie, datalekmelding, evaluatie | klant (afdrukken, in de kast) |
| `beleid/00` t.e.m. `06` | Cyberbeveiligingsbeleid (met risicoanalyse), wachtwoorden, netwerk, updates, back-up en herstel, 10 gouden regels, fysieke toegang | klant (ondertekenen, jaarlijks) |
| `schema-lab.html`, `schema-lab-ip.md` | Netwerkschema, met adressen | dienstverlener |
| `bewijs/` | Schermafbeeldingen | verificateur |

## Stand per eis (CyFun Basic 2025)

Volledige tabel met toelichting: hoofddossier, deel 3. Hier alleen de 4 die niet volledig zijn, met reden:

| Eis | Wat ontbreekt | Waarom nog open |
|---|---|---|
| PR.IR-01.2 segmentatie | Alleen gast/kantoor gescheiden | Meer is er niet te segmenteren bij één pc |
| GV.RR-04.1 authenticatie | Lokale Windows-accounts zonder MFA | Vraagt Microsoft Entra (Microsoft 365 Business); bewuste keuze zonder abonnement |
| PR.AA-03.1 wifi | Monitoring | AiProtection dekt het deels sinds 03-12; geen aparte wifi-monitoring |
| PR.AA-06.1 fysiek | Beleid 06 goedgekeurd 19-12-2026; toepassing bij de klant | "Should", geen harde eis; in het lab geen kantoor |

## Verificatie in één oogopslag

| Test | Resultaat |
|---|---|
| UPnP vanaf internet | Router antwoordt niet |
| Poortscan 1056 poorten vanaf internet | Alle poorten stealth; ping beantwoord door de providerrouter (niet de ASUS) |
| Routerlog na DMZ | 20 inbraakpogingen van 13 adressen in 110 seconden, alle geweigerd |
| Gastnetwerk | Router, kantoor-pc en gastgateway onbereikbaar |
| Antimalware (EICAR) | Defender detecteert en quarantineert |
| Restore uit back-up | Bestand terug binnen één minuut |
| Phishingmail | Komt in Inbox (niet Spam); 2 van 6 kenmerken herkend → jaarlijkse oefening |
| Website gebruikersnamen | Aanmeldnaam was zichtbaar via REST-API; sinds thema v2.9 (13-12) afgesloten voor bezoekers |
| Website aanmeldpagina | Open op het eigen domein, twee aanmeldwegen; de eigenaar krijgt langs beide de code van de authenticator gevraagd. Gewone sitegebruikers (rol Klant, Mijn Elektro) hebben geen MFA |
| Website beveiligingsheaders | Van D naar A: vier headers toegevoegd in thema v2.8; alleen Content-Security-Policy ontbreekt |

## Wat bij een echte klant anders is

- De providerrouter is de grens, of een eigen router met DMZ/bridge erachter. In het lab hangt de ASUS achter de thuisrouter van de dienstverlener.
- De kantoor-pc is fysiek; in het lab een VM. Gevolgen: Memory integrity kan aan, back-upschijf zit rechtstreeks in de pc, geen gedeelde map.
- De printer hangt op het kantoornetwerk en krijgt dezelfde behandeling als de router: standaardwachtwoord van de beheerpagina wijzigen, firmware bijwerken.
- Beleid wordt op papier ondertekend; hier is de goedkeuring in de werksessie vastgelegd.
- AiProtection (Trend Micro) is een keuze van de klant; alternatieven staan in het hoofddossier, deel 4.

## Tijdlijn

| Datum | Wat |
|---|---|
| 10-11-2026 | Small punt 4: router (reset, beheerder, wifi, gast, WPS, firmware) |
| 11-11-2026 | Small punten 1, 2, 3, 5, 6, 7: MFA mailbox, updates, Defender, back-up met restore, accounts, incidentcontactblad. Small afgerond |
| 21-11-2026 | Basic stap 1: firewall router en pc; pc achter de router gehangen. Stap 2 gestart: Windows-logs |
| 22-11-2026 | Stap 2: Security-log bewaartermijn, routerlog. Stap 3: toegangsrechten |
| 29-11 / 02-12-2026 | Stap 4: inventaris; WordPress.com-account beveiligd (wachtwoord, MFA, herstel). Stap 5: beleid uit CCB-sjablonen; filters; lockout |
| 03-12-2026 | Routerscan, UPnP uit, AiProtection; beleid goedgekeurd; DMZ; verificatie tests 1–8; klantgegevens website |
| 09–11-12-2026 | Back-up Windows-logs; eerste controledag (routine 4b) met twee bevindingen; zelfevaluatie voorbereid en in de officiële CCB-tool ingevuld; Automattic DPA aangevraagd en ontvangen; Play Protect op de smartphone aangetoond |

## Nog te doen

Zelfevaluatie in de officiële CCB-tool (11-12-2026, bijgewerkt 19-12-2026): Total Maturity level 2,83; 12 key measures op 3,0 en PR.AA-05.1 op 2,5 (drempel 2,5).

Na de fiber-installatie (december 2026): DMZ en vast IP op de nieuwe box, scans herhalen, IPv6-scan. Verder: printer afwerken, restore-test website. Automattic DPA: aangevraagd en ontvangen op 11-12-2026, niet teruggestuurd (lab); bij een echte klant vult de klant zelf in en stuurt hij ze terug. Volgend niveau: Microsoft 365 Business Premium met Entra (MFA op Windows, Intune, Defender for Business) als stap naar CyFun Important.
