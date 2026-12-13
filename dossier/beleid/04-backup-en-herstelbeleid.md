# Back-up- en herstelbeleid — Elektro Selders

| Documentcontrole | |
|---|---|
| Auteur | Weblotus, David Genyn |
| Eigenaar | Zaakvoerder |
| Datum aangemaakt | 02-12-2026 |
| Herziening | jaarlijks |

| Versie | Datum goedkeuring | Goedgekeurd door | Wijziging |
|---|---|---|---|
| 1.0 | 03-12-2026 | Zaakvoerder Elektro Selders (goedkeuring in de werksessie met de dienstverlener) | eerste versie |

Gebaseerd op het CCB-sjabloon "Back-up en herstelbeleid". GFS-rotatie uit het sjabloon is niet van toepassing; de 3-2-1-regel wel. Dekt PR.DS-11.1, RC.RP-01.1.

## 1. Wat, hoe, waar

| Gegevens | Hoe | Waarheen | Hoe vaak | Bewaren |
|---|---|---|---|---|
| Documenten, Bureaublad, Afbeeldingen op de kantoor-pc | File History | externe schijf WD Elements (offline, afgesloten kast) | elk uur als de schijf aangesloten is; schijf aansluiten op de wekelijkse back-updag | versies tot de schijf vol is |
| Opgeslagen routerlogs | in Documenten\Logs | mee met File History | maandelijks | 2 jaar |
| Mailbox | Google bewaart; geen lokale kopie | — | — | **open**: export (Google Takeout) halfjaarlijks overwegen |
| Website | Geen automatische back-up: Jetpack VaultPress Backup zit pas in het plan Business, de site staat op Premium (nagekeken 11-12-2026). Daarom handmatig: Tools > Exporteren > Gehele inhoud (XML: pagina's, stijlen, navigatie). Thema en originele afbeeldingen in GitHub | kantoor-pc, `Documents\Website-bacckup` (mee met File History); GitHub | maandelijks op de controledag, en na elke grote wijziging aan de site | laatste 3 exports. **Niet gedekt**: klantgegevens van "Mijn Elektro" en de mediabibliotheek als geheel (het XML-bestand bevat alleen verwijzingen). **Open**: restore-test (import op een testsite) nog niet gedaan |
| Routerconfiguratie | handmatig: Beheer > Instellingen opslaan | Documenten\Router | na elke wijziging | laatste 3 |

3-2-1: drie kopieën (pc, schijf 1, schijf 2), twee media, één buiten het gebouw. **Schijf 2 buiten het gebouw is een aanbeveling aan de klant**; aankoop en wisselritme (tweewekelijks) beslist de zaakvoerder (Small 5a). Zonder schijf 2 liggen pc en back-up in hetzelfde gebouw.

## 2. Hersteldoelen

- **RPO** (maximaal gegevensverlies): 1 week voor Documenten (wekelijkse back-updag); 1 dag als de schijf dagelijks wordt aangesloten.
- **RTO** (maximale hersteltijd): 1 werkdag voor de pc (herinstallatie Windows + File History terugzetten); 1 uur voor de mailbox (wachtwoord resetten via back-upcodes); 1 werkdag voor de website.

## 3. Herstel bij rampen (RC.RP-01.1)

| Scenario | Wie beslist | Eerste stap | Herstel |
|---|---|---|---|
| Ransomware / versleutelde pc | zaakvoerder, met dienstverlener | netwerk af, back-upschijf niet aansluiten (incidentcontactblad) | pc opnieuw installeren, File History terugzetten vanaf de schijf die niet aangesloten was |
| Defect of gestolen pc | zaakvoerder | aangifte bij diefstal; wachtwoorden wisselen | nieuwe pc, zelfde procedure |
| Brand, water, inbraak | zaakvoerder | verzekeraar en politie | schijf 2 van buiten het gebouw; nieuwe pc en router. Pas gedekt als de klant schijf 2 aanschaft; tot dan is bij brand, water of inbraak ook de back-up verloren |
| Mailbox gekaapt | zaakvoerder | bank bellen als er geld in het spel is | Google-herstel met back-upcodes; MFA opnieuw instellen |
| Website gekaapt of offline | zaakvoerder, met dienstverlener | WordPress.com-wachtwoord wisselen | inhoud opnieuw importeren uit het laatste exportbestand (Tools > Importeren); thema en afbeeldingen uit GitHub |

## 4. Bewaking en test

- Op de maandelijkse controledag: File History-status nakijken ("laatste back-up" datum), schijf veilig verwijderd.
- Restore-test **halfjaarlijks**: één bestand verwijderen en terugzetten, met schermafbeelding. Laatst: 11-11-2026.
- Jaarlijks: volledige restore-oefening op een lege VM of tweede pc, en restore-test van de website.
