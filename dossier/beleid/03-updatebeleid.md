# Beleid updates en kwetsbaarheden — Elektro Selders

| Documentcontrole | |
|---|---|
| Auteur | Weblotus, David Genyn |
| Eigenaar | Zaakvoerder |
| Datum aangemaakt | 02-12-2026 |
| Herziening | jaarlijks |

| Versie | Datum goedkeuring | Goedgekeurd door | Wijziging |
|---|---|---|---|
| 1.0 | 03-12-2026 | Zaakvoerder Elektro Selders (goedkeuring in de werksessie met de dienstverlener) | eerste versie |

Gebaseerd op het CCB-sjabloon "Beleid beheer kwetsbaarheden en patches", niveau Basic. Kwetsbaarheidsscans, pentests, IDS/IPS en CVDP zijn niet van toepassing. Dekt ID.AM-08.2, ID.RA-01.1.

## Regels

1. **Automatisch waar het kan**: Windows Update, Defender, Edge en de smartphone staan op automatische updates. Dat wordt niet uitgezet.
2. **Handmatig op de controledag** (maandelijks): firmware van router en printer; WordPress.com-dashboard (kern en Jetpack doet WordPress.com zelf; het thema werkt de dienstverlener bij via GitHub).
3. **Beveiligingsupdates** worden binnen de week geïnstalleerd; andere updates binnen de maand.
4. **Alleen ondersteunde software.** Software of een toestel dat geen beveiligingsupdates meer krijgt, wordt vervangen of van het netwerk gehaald. De inventaris vermeldt per toestel wie de updates levert.
5. **Alleen nodige software.** Installatie gebeurt enkel via `labadmin` en wordt in de inventaris genoteerd. Downloaden van onbekende sites is verboden (gouden regel 9).
6. **Kwetsbaarheden kennen**: de dienstverlener volgt de waarschuwingen van het CCB (Safeonweb@work) en van de leveranciers van router en printer, en handelt op de controledag of eerder als het dringend is.
7. **Bewijs**: elke controledag wordt genoteerd in het dossier, met datum en wat er is bijgewerkt.
