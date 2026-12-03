# Verificatie — Elektro Selders

Tests die bewijzen dat de maatregelen werken, niet alleen dat ze ingesteld staan. Elke test: wat getest, welke eis, resultaat, wat ermee gedaan. Alleen op het eigen lab en de eigen site.

| # | Datum | Test | Eis | Resultaat | Gevolg |
|---|---|---|---|---|---|
| 1 | 03-12-2026 | **UPnP vanaf internet** (GRC Instant UPnP Exposure Test, 10 SSDP-pakketten naar het publieke IPv4-adres) | PR.IR-01.1 | Geslaagd: "did not respond to our UPnP probes" | UPnP-uitschakeling van 02-12-2026 bevestigd van buitenaf |
| 2 | 03-12-2026 | **Poortscan vanaf internet** (GRC ShieldsUP, All Service Ports, TCP 0–1055, 87 s) | PR.IR-01.1, DE.CM-01.1 | 1056/1056 poorten Stealth; geen ongevraagde pakketten terug. **Ping beantwoord (TruStealth: failed)** | Ping wordt beantwoord door de Proximus b-box vóór de ASUS, niet door de ASUS (daar staat ping vanaf WAN uit). Beperking van het lab; te herhalen na de overstap naar fiber (nieuwe box, mogelijk bridge-modus) |
| 3 | 03-12-2026 | **Routerlog na DMZ** (Systeemlogboek ASUS, 12:48–12:50) | DE.AE-03.1, DE.CM-03.1 | 20 geweigerde verbindingspogingen van 13 verschillende internetadressen in 110 seconden, alle DROP | Bewijs dat (a) de DMZ verkeer doorstuurt, (b) de ASUS-firewall weigert, (c) elk publiek adres continu gescand wordt. Te gebruiken in klantgesprekken |

Opstelling tijdens de tests: Proximus b-box (ADSL, oud model) met DMZ-host 192.168.1.5 → ASUS RT-AX55 (WAN vast 192.168.1.5, LAN 192.168.50.1) → VM Win11-Lab 192.168.50.245. De tests zijn uitgevoerd vanuit de VM (ShieldsUP scant het adres van de bezoeker). Publieke adressen zijn in de bewijzen afgedekt.

Nog uit te voeren: IPv6-poortscan (DMZ geldt alleen voor IPv4; inkomend IPv6 hangt af van de IPv6-firewall van b-box en ASUS); scans herhalen na fiber; test vanaf het gastnetwerk; Defender-test met EICAR; restore-oefening met tijdmeting tegen de RTO; phishingtest op de mailbox; test van de website.

Bewijs: `bewijs/2026-12-03_test_*.png`.
