# Netwerkbeveiligingsbeleid — Elektro Selders

| Documentcontrole | |
|---|---|
| Auteur | Weblotus, David Genyn |
| Eigenaar | Zaakvoerder |
| Datum aangemaakt | 02-12-2026 |
| Herziening | jaarlijks |

| Versie | Datum goedkeuring | Goedgekeurd door | Wijziging |
|---|---|---|---|
| 1.0 | 03-12-2026 | Zaakvoerder Elektro Selders (goedkeuring in de werksessie met de dienstverlener) | eerste versie |

Gebaseerd op het CCB-sjabloon "Netwerkbeveiligingsbeleid". VLAN's, VPN, RADIUS en SLA's uit het sjabloon zijn niet van toepassing: één router, één pc, geen server, geen toegang op afstand. Dekt PR.IR-01.1, PR.IR-01.2, PR.AA-03.1, DE.CM-01.1.

## Regels

1. **De router is de grens** tussen kantoor en internet. Firewall aan, DoS-beveiliging aan, ping vanaf internet uit, pakketlogging aan. Beheer alleen vanaf het kantoornetwerk; beheer vanaf internet staat uit.
2. **Routerbeheerder** heeft een eigen naam (niet "admin") en een beheerderswachtzin, anders dan de wifi-sleutel.
3. **Firmware** van de router en van de printer wordt op de maandelijkse controledag nagekeken. Een router die geen updates meer krijgt, wordt vervangen.
4. **Wifi**: WPA2/WPA3-Personal met AES; WPS uit. De kantoorsleutel wordt met niemand buiten de zaak gedeeld.
5. **Gastnetwerk** voor bezoekers, gescheiden van het kantoornetwerk (toegang tot intranet uit). Alleen de gastsleutel wordt aan bezoekers gegeven. Getest bij installatie en na elke firmware-update.
6. **Toestellen die niet van de zaak zijn** komen op het gastnetwerk, nooit op het kantoornetwerk.
7. **Firewall op de pc** aan voor alle profielen; kantoornetwerk op profiel Privé.
8. **Fysiek**: de router staat op een plaats waar bezoekers er niet bij kunnen; het label met de standaardgegevens is afgedekt of verwijderd.
9. **Netwerkschema** (`schema-lab.html`) wordt bijgewerkt bij elke wijziging en afgedrukt bij het incidentcontactblad gelegd.
10. **Logs** van de router worden op de controledag nagekeken op onbekende aanmeldingen en opgeslagen op de pc (dossier Basic, 4b).
