# Incidentcontactblad — sjabloon

CyberFundamentals Small, punt 7 (slotaanbevelingen), Centrum voor Cybersecurity België. Uitgebreid op 02-12-2026 voor CyFun Basic: classificatie, wie beslist, datalekmelding, evaluatie na incident (RS.MA-01.1, RS.CO-02.1, ID.IM-03.1).

## Doel en gebruik

Dit blad is het eerste wat je pakt bij een cyberincident: een versleutelde pc, een gekaapte mailbox, een verdachte overschrijving, een verloren laptop. Het staat op papier omdat de pc en de mailbox dan net onbruikbaar kunnen zijn.

- Druk het af en leg het in een afgesloten kast, samen met de back-upschijf en de MFA-back-upcodes. Niet op de pc, niet in de mailbox.
- Vul alle velden in, ook de klantnummers; bij een incident is er geen tijd om ze op te zoeken.
- Kijk het elke zes maanden na en bij elke wissel van leverancier of medewerker.

Dit blad is een voorbereiding, geen incidentrespons. Wie het incident afhandelt, staat in het eerste contact hieronder.

## Gegevens van het bedrijf

| Gegeven | Invullen |
|---|---|
| Bedrijfsnaam | |
| Adres | |
| Ondernemingsnummer | |
| Verantwoordelijke bij incident (naam, gsm) | |
| Plaatsvervanger (naam, gsm) | |
| Aantal pc's / laptops | |
| Belangrijkste toepassingen (boekhouding, mail, website, kassa) | |

## Wie bel je

Bel in deze volgorde. De eerste regel is de IT-dienstverlener; die coördineert de rest.

| Wie | Waarvoor | Naam / dienst | Telefoon | Klantnummer / account | Bereikbaar |
|---|---|---|---|---|---|
| IT-dienstverlener | Eerste contact bij elk incident | | | | |
| Internetprovider | Lijn afsluiten, router vervangen | | | | |
| Domein en website | Domein blokkeren, website offline halen | | | | |
| E-mailprovider | Mailbox herstellen, wachtwoord resetten | | | | |
| Bank | Rekening en kaarten blokkeren, verdachte overschrijving tegenhouden | | | | 24/7 |
| Card Stop | Bankkaarten blokkeren | Card Stop | 078 170 170 | | 24/7 |
| Boekhouder | Facturatie, btw, aangiftes bij verlies van gegevens | | | | |
| Verzekeraar | Cyberpolis of bedrijfsverzekering | | | Polisnummer: | |
| Politie | Aangifte (verplicht voor verzekering, nodig voor CCB) | Lokale politiezone | | | |
| CCB | Melding cyberincident | Centrum voor Cybersecurity België | | https://ccb.belgium.be/report-incident · incident@ccb.belgium.be | Kantooruren |
| Safeonweb | Verdachte e-mails doorsturen | | | verdacht@safeonweb.be | |

Bij een gekaapte mailbox of verdachte overschrijving: eerst de bank, dan de rest. Bij versleutelde pc's: eerst de IT-dienstverlener, pc's uitzetten, dan de rest.

## Wat men je zal vragen

Hou dit bij de hand voor je belt. Schrijf de antwoorden hier op zodra je ze weet; elke volgende partij stelt dezelfde vragen.

| Vraag | Antwoord |
|---|---|
| Wat is er gebeurd? (versleuteling, gekaapte mail, phishing, verloren toestel, verdachte betaling) | |
| Wanneer is het voor het eerst opgemerkt? (datum en uur) | |
| Welke toestellen zijn getroffen? | |
| Is er een losgeldbericht? Wat staat erin? (foto nemen, niet antwoorden) | |
| Is er geld overgemaakt of zijn er bankgegevens doorgegeven? | |
| Is er een back-up? Van wanneer? Waar ligt hij? | |
| Wie heeft toegang tot de getroffen accounts? | |
| Wat is er al gedaan sinds de ontdekking? | |

## Eerste handelingen

Doe dit vóór je belt, in deze volgorde. Het doel is de schade stoppen, niet oplossen.

1. Trek de netwerkkabel uit het getroffen toestel of zet de wifi uit. Zet het toestel **niet** uit als het nog aanstaat: de IT-dienstverlener kan er nog sporen op vinden.
2. Koppel de back-upschijf **niet** aan. Als hij aangesloten is: veilig verwijderen en wegleggen.
3. Verander vanaf een ander, schoon toestel (gsm) het wachtwoord van de mailbox en zet de MFA-codes klaar.
4. Bel de bank als er geld in het spel is of kan zijn.
5. Bel de IT-dienstverlener.
6. Betaal geen losgeld en antwoord niet op het bericht. Maak er een foto van.
7. Noteer alles wat je doet, met uur. Dat vraagt de politie en de verzekeraar.

Verwittig de medewerkers mondeling, niet via de getroffen mailbox.

## Hoe erg is het, en wie beslist

| Klasse | Voorbeeld | Wie beslist | Wie wordt gebeld |
|---|---|---|---|
| Laag | één phishingmail herkend en verwijderd; mislukte aanmeldpoging in het log | zaakvoerder | niemand; noteren in het dossier |
| Hoog | pc versleuteld, mailbox gekaapt, geld overgemaakt, toestel met klantgegevens gestolen, website gekaapt | zaakvoerder, met de dienstverlener | lijst hierboven; politie voor aangifte |
| Datalek | klantgegevens bij een derde beland (gestolen pc zonder versleuteling, gekaapte mailbox met klantmails) | zaakvoerder | Gegevensbeschermingsautoriteit **binnen 72 uur** (gegevensbeschermingsautoriteit.be, melding datalek); de betrokken klanten als er risico voor hen is |

Elk hoog incident wordt gemeld bij het CCB (lijst hierboven). NIS2-meldplicht is niet van toepassing.

## Na het incident

Binnen twee weken na elk hoog incident bespreken zaakvoerder en dienstverlener: wat is er gebeurd, hoe is het ontdekt, wat werkte, wat niet, welke maatregel of regel passen we aan. Het verslag komt in het dossier; aanpassingen gaan in het beleid en de procedure.

| Datum | Incident | Klasse | Wat geleerd | Wat aangepast |
|---|---|---|---|---|
| | | | | |

## Waar ligt wat

Geen wachtwoorden of codes op dit blad; alleen waar ze liggen en wie erbij kan.

| Wat | Waar | Wie heeft toegang |
|---|---|---|
| Back-upschijf 1 | | |
| Back-upschijf 2 (buiten het gebouw) | | |
| MFA-back-upcodes (mailbox, andere diensten) | | |
| Beheerderswachtwoord van de pc en van de router | | |
| Sleutels en alarmcodes van het gebouw | | |
| Dit blad (origineel en kopie) | | |

## Beheer van dit blad

| Gegeven | Invullen |
|---|---|
| Opgesteld door | |
| Datum | |
| Volgende herziening (elke 6 maanden) | |
| Gewijzigd op / door | |
