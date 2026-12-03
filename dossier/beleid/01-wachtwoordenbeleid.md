# Wachtwoordenbeleid — Elektro Selders

| Documentcontrole | |
|---|---|
| Auteur | Weblotus, David Genyn |
| Eigenaar | Zaakvoerder |
| Datum aangemaakt | 02-12-2026 |
| Herziening | jaarlijks |

| Versie | Datum goedkeuring | Goedgekeurd door | Wijziging |
|---|---|---|---|
| 1.0 | 03-12-2026 | Zaakvoerder Elektro Selders (goedkeuring in de werksessie met de dienstverlener) | eerste versie |

Gebaseerd op het CCB-sjabloon "Wachtwoordenbeleid", aangepast: geen verplichte periodieke wissel (achterhaald volgens NIST en het CCB-sjabloon zelf), wel wisselen bij vermoeden van lek. Dekt PR.AA-01.1.

## Regels

1. **Wachtzin, niet wachtwoord.** Minstens 3 willekeurige woorden of 14 tekens. Beheerdersaccounts (`labadmin`, router, WordPress.com-eigenaar): minstens 4 woorden of 16 tekens.
2. **Elk account zijn eigen wachtzin.** Nooit hergebruiken, ook niet tussen werk en privé.
3. **MFA aan** op elke dienst die het aanbiedt (mailbox, WordPress.com). Methode: authenticator-app, geen sms. Back-upcodes offline.
4. **Standaardwachtwoorden** (router, printer, nieuwe toestellen) worden bij installatie gewijzigd.
5. **Bewaren:** offline op papier in de afgesloten kast (zie incidentcontactblad), of in een wachtwoordmanager die de zaakvoerder kiest. Niet in de browser, niet in een mail, niet in een notitie op de pc.
6. **Nooit delen**, ook niet met de dienstverlener. De dienstverlener werkt onder toezicht met de account van de klant; de klant typt het wachtwoord zelf.
7. **Wisselen** meteen bij vermoeden van lek, na elk incident, en als iemand die het kende de zaak verlaat (gedeelde wifi-sleutel, routerbeheerder).
8. **Mislukte aanmeldingen:** na 10 mislukte pogingen is het account 10 minuten vergrendeld (Windows-standaard sinds 2022, aanbevolen door Microsoft en NIST; vastgesteld 02-12-2026). WordPress.com en Gmail doen dit zelf.
9. **Beginwachtwoorden** die de dienstverlener instelt, wijzigt de gebruiker bij de eerste aanmelding.
10. **Ongebruikte accounts** worden na 90 dagen uitgeschakeld, bij de halfjaarlijkse herziening.
