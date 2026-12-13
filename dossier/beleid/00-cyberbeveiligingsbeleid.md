# Cyberbeveiligingsbeleid — Elektro Selders

| Documentcontrole | |
|---|---|
| Auteur | Weblotus, David Genyn (dienstverlener) |
| Eigenaar | Zaakvoerder Elektro Selders |
| Datum aangemaakt | 02-12-2026 |
| Laatst herzien door | zaakvoerder |
| Laatste herzieningsdatum | 03-12-2026 |
| Herziening | jaarlijks, en na elk incident |

| Versie | Datum goedkeuring | Goedgekeurd door | Wijziging |
|---|---|---|---|
| 1.0 | 03-12-2026 | Zaakvoerder Elektro Selders (goedkeuring in de werksessie met de dienstverlener) | eerste versie |

Gebaseerd op het sjabloon "Cyberbeveiligingsbeleid" van het Centrum voor Cybersecurity België (CyFun Basic), ingekort tot wat voor een eenmanszaak zonder IT-afdeling geldt. Dekt CyFun Basic 2025: GV.OC-03.1, GV.RM-03.1, GV.PO-01.1, ID.RA-01.1, ID.RA-05.1, ID.AM-05.1.

## 1. Waarom

Elektro Selders werkt met één kantoor-pc, een mailbox, een website en een router. Daarop staan de boekhouding, de facturen en de gegevens van klanten. Verlies, versleuteling of diefstal daarvan legt de zaak stil en raakt klanten. Dit beleid legt vast hoe we dat voorkomen en wat we doen als het toch gebeurt.

## 2. Toepassingsgebied

Alles wat in `inventaris.md` staat: toestellen, software en diensten, gegevens. Het geldt voor de zaakvoerder, elke latere medewerker, en de IT-dienstverlener.

## 3. Rollen

| Rol | Wie | Verantwoordelijk voor |
|---|---|---|
| Eigenaar van de beveiliging | zaakvoerder | beslissingen, goedkeuring van dit beleid, budget, melding van incidenten |
| IT-dienstverlener | Weblotus | uitvoering, maandelijkse controledag, advies, dossier |
| Gebruiker | iedereen die op de pc of in de mailbox werkt | de 10 gouden regels naleven, incidenten melden |

## 4. Wettelijke en contractuele eisen (GV.OC-03.1)

| Eis | Wat het voor ons betekent |
|---|---|
| AVG / GDPR | we bewaren klantgegevens (naam, adres, telefoon, installatie) alleen zolang nodig en zo weinig mogelijk online (dataminimalisatie, dossier Basic deel 5); verwerkersovereenkomst met WordPress.com (Automattic DPA) aangevraagd en ontvangen op 11-12-2026, niet teruggestuurd (lab); bij een datalek met risico voor de betrokkenen melden we binnen 72 uur bij de Gegevensbeschermingsautoriteit |
| Boekhoudwet | boekhoudstukken 7 jaar bewaren (10 jaar voor onroerend goed); daarom back-up met restore-test |
| NIS2 | niet van toepassing: micro-onderneming buiten de sectoren van de wet |
| Verzekering | aangifte bij de politie is nodig voor een cyberschadeclaim |

## 5. Risicostrategie en risicoanalyse (GV.RM-03.1, ID.RA-01.1, ID.RA-05.1)

Strategie: we beschermen ons tegen de veelvoorkomende aanvallen op kleine bedrijven (phishing, gekaapte mailbox, ransomware, gestolen of defect toestel) met de maatregelen van CyFun Basic. Restrisico's die overblijven, aanvaardt de zaakvoerder bewust; ze staan hieronder. Jaarlijks herzien.

| # | Dreiging | Kans | Impact | Maatregel | Restrisico |
|---|---|---|---|---|---|
| 1 | Phishing: wachtwoord van de mailbox afgetroggeld | hoog | hoog | MFA op mailbox en WordPress.com; 10 gouden regels; Gmail-spamfilter | laag |
| 2 | Ransomware op de kantoor-pc | middel | hoog | Defender, automatische updates, Standard user, offline back-up met restore-test | laag |
| 3 | Factuurfraude (vervalst rekeningnummer) | middel | hoog | bankrekening van leveranciers telefonisch verifiëren bij wijziging; bank bellen | middel |
| 4 | Defect of diefstal van de kantoor-pc | middel | hoog | back-up; herinstallatie uit procedure; geen gegevens enkel op de pc | laag |
| 5 | Website gekaapt of offline | laag | middel | WordPress.com-account met MFA; thema in GitHub; handmatige export van de inhoud naar de kantoor-pc (geen Jetpack-back-up op het plan Premium). Gebruikersnaam was publiek via de REST-API; sinds thema v2.9 (13-12-2026) afgesloten voor bezoekers. De eigenaar krijgt langs beide aanmeldwegen MFA gevraagd (getest 13-12-2026); gewone sitegebruikers (rol Klant, Mijn Elektro) melden aan met alleen een wachtwoord | middel (restore nog niet getest; sitegebruikers zonder MFA) |
| 6 | Router met standaardinstellingen misbruikt | laag | middel | beheerder hernoemd, firmware, firewall, geen beheer vanaf internet | laag |
| 7 | Verlies van de smartphone met authenticator | middel | middel | back-upcodes offline; schermvergrendeling | laag |
| 8 | Brand of waterschade in het kantoor | laag | hoog | back-upschijf buiten het gebouw (afspraak 5a Small) | middel: tweede schijf nog niet aanwezig |
| 9 | Medewerker of dienstverlener met te veel rechten | laag | middel | toegangsrechten vastgelegd en halfjaarlijks herzien | laag |
| 10 | Verouderde software zonder updates | laag | middel | inventaris; vervangen wat geen updates meer krijgt | laag |

Prioriteit bij uitval (ID.AM-05.1): 1. mailbox, 2. kantoor-pc met Documenten, 3. website, 4. router. In die volgorde herstellen.

## 6. Minimumeisen

- Inventaris van toestellen, software en gegevens, halfjaarlijks herzien (`inventaris.md`).
- Toegang volgens `toegangsrechten.md`: persoonlijke accounts, beheer gescheiden van dagelijks werk, MFA waar de dienst het aanbiedt.
- Wachtwoorden volgens `01-wachtwoordenbeleid.md`.
- Netwerk volgens `02-netwerkbeveiligingsbeleid.md`.
- Updates volgens `03-updatebeleid.md`.
- Back-up volgens `04-backup-en-herstelbeleid.md`.
- Incidenten volgens het incidentcontactblad.
- Elke gebruiker kent en ondertekent de `05-10-gouden-regels.md`.
- Logs worden maandelijks nagekeken op de controledag (dossier Basic, 4b).

## 7. Controle en herziening

De dienstverlener voert maandelijks de controledag uit en noteert dat in het dossier. De zaakvoerder herziet dit beleid jaarlijks en na elk incident, en keurt het goed door de versietabel te ondertekenen.
