# Lab — werkinstructies Weblotus

Interne procedures, opgebouwd op de testklant Elektro Selders. Het klantdossier staat in `dossier/`. Bij een echte klant: deze map kopiëren naar een privérepo, de testklant eruit halen, per klant een eigen `dossier/`.

## Bestanden

| Bestand | Inhoud |
|---|---|
| `procedure-cyfun-small.md` | De 7 punten van CyFun Small, met ASUS- en Windows-stappen en valkuilen |
| `procedure-cyfun-basic.md` | De 5 stappen van CyFun Basic 2025 (firewall, logs, toegangsrechten, inventaris, beleid), routerscan en AiProtection, filters, verificatietests, open poorten, toegang op afstand, valkuilen |

## Volgorde bij een nieuwe klant

1. **Intake** (1 uur, bij de klant): welke toestellen, welke online diensten, wat staat er op kantoor dat van thuis nodig is, wie werkt ermee. Scope vastleggen. Beslissen: Small of meteen Basic.
2. **Nulmeting**: routerscan, Windows Security Home, Protection history, WordPress.com-beveiliging, Gmail/M365-MFA. Schermafbeeldingen vóór.
3. **Small** (1 à 2 sessies): procedure-cyfun-small, punt 4 eerst (router), dan de pc.
4. **Basic stap 1–4** (3 à 4 sessies): technisch eerst, papier daarna.
5. **Basic stap 5**: beleid uit de CCB-sjablonen, inkorten, laten ondertekenen.
6. **Verificatie** (1 sessie): de 8 tests. De phishingtest en het routerlog zijn de twee die de klant overtuigen.
7. **Oplevering**: `dossier/README.md` als voorblad, hoofddossier, bewijs. Afspraak voor de maandelijkse controledag.
8. **Daarna**: maandelijks controledag (updates, logs, back-upstatus), halfjaarlijks toegangsrechten en inventaris en restore-test, jaarlijks beleid en phishingoefening.

## Vaste regels

- Geen wachtwoorden, sleutels, MAC-adressen, publieke IP's of telefoonnummers in het dossier. Schermafbeeldingen afsnijden of afdekken; op GRC-pagina's staat het IP op drie plaatsen.
- "Standaard aan" is geen bewijs. Elke maatregel: datum, bewijs, wie.
- Eerst opzoeken, dan duiden. Niet gokken over een logregel (event 2042).
- Menunamen opschrijven in de taal van de omgeving van de klant.
- Elke beslissing van de klant (AiProtection, dataminimalisatie, open poort) met zijn antwoord in het dossier.
- Alleen testen op het lab en op de eigen site van de klant, met zijn akkoord. Nooit elders.
