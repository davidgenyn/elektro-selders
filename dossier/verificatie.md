# Verificatie — Elektro Selders

Tests die bewijzen dat de maatregelen werken, niet alleen dat ze ingesteld staan. Elke test: wat getest, welke eis, resultaat, wat ermee gedaan. Alleen op het eigen lab en de eigen site.

| # | Datum | Test | Eis | Resultaat | Gevolg |
|---|---|---|---|---|---|
| 1 | 03-12-2026 | **UPnP vanaf internet** (GRC Instant UPnP Exposure Test, 10 SSDP-pakketten naar het publieke IPv4-adres) | PR.IR-01.1 | Geslaagd: "did not respond to our UPnP probes" | UPnP-uitschakeling van 02-12-2026 bevestigd van buitenaf |
| 2 | 03-12-2026 | **Poortscan vanaf internet** (GRC ShieldsUP, All Service Ports, TCP 0–1055, 87 s) | PR.IR-01.1, DE.CM-01.1 | 1056/1056 poorten Stealth; geen ongevraagde pakketten terug. **Ping beantwoord (TruStealth: failed)** | Ping wordt beantwoord door de Proximus b-box vóór de ASUS, niet door de ASUS (daar staat ping vanaf WAN uit). Beperking van het lab; te herhalen na de overstap naar fiber (nieuwe box, mogelijk bridge-modus) |
| 3 | 03-12-2026 | **Routerlog na DMZ** (Systeemlogboek ASUS, 12:48–12:50) | DE.AE-03.1, DE.CM-03.1 | 20 geweigerde verbindingspogingen van 13 verschillende internetadressen in 110 seconden, alle DROP | Bewijs dat (a) de DMZ verkeer doorstuurt, (b) de ASUS-firewall weigert, (c) elk publiek adres continu gescand wordt. Te gebruiken in klantgesprekken |
| 4 | 03-12-2026 | **Segmentatie vanaf het gastnetwerk** (laptop op ElektroSelders-Gast; ping en browser naar router, kantoor-pc en gastgateway) | PR.IR-01.2, PR.AA-03.1 | Gast krijgt eigen subnet 192.168.102.x. Ping naar 192.168.50.1 (router), 192.168.50.245 (kantoor-pc) en 192.168.102.1 (gastgateway): 100% verlies. http://192.168.102.1: connection timed out. Internet (8.8.8.8) werkt, maar niet eenduidig via gast: de laptop had nog een kabel naar de thuisrouter | Geslaagd. Bezoekers komen nergens bij, ook niet bij de router op zijn gastadres. Internet-vanaf-gast herhalen zonder kabel |
| 5 | 03-12-2026 | **Antimalware** (EICAR-testbestand aangemaakt in Documents als Standard user) | DE.CM-01.2, DE.AE-03.1 | Defender detecteert: "Threat found, Severe" om 17:38, Virus:DOS/EICAR_Test_File; na "Actions > Remove": "Threat quarantined". Geen pop-upmelding verschenen; detectie alleen zichtbaar in Protection history | Geslaagd. PUA-blokkering in Defender daarna aangezet |
| 6 | 03-12-2026 | **Restore-oefening** (één bestand uit Documents verwijderd, Prullenbak geleegd, teruggezet met File History) | PR.DS-11.1, RC.RP-01.1 | Bestand terug binnen één minuut. RTO voor een enkel bestand: minuten; RTO uit beleid 04 (1 werkdag voor de hele pc) ruim gehaald voor dit scenario | Geslaagd. Volledige herinstallatie-oefening (lege VM + File History terugzetten) blijft op de jaarlijst |
| 7 | 03-12-2026 | **Phishingtest** (nagemaakte factuurfraude-mail, verstuurd tussen twee eigen adressen: betwisting factuur, bankgegevens "bevestigen" via link, 24 uur, juridische dienst, afwijkend afzenderdomein in de handtekening) | PR.AT-01.1, PR.PS-05.1 | Gmail: in **Inbox**, niet in Spam. Zaakvoerder herkent 2 van 6 kenmerken (link, e-mailadres); mist afzender ≠ handtekening, tijdsdruk, het verzoek zelf, onbestaand factuurnummer | Deels geslaagd. Bevinding 1: de spamfilter vangt gerichte fraude zonder kwaadaardige link niet; de mens is het vangnet. Bevinding 2: de gedragskenmerken worden gemist. Gevolg: jaarlijkse oefening met drie voorbeeldmails toegevoegd aan beleid 05 |

Opstelling tijdens de tests: Proximus b-box (ADSL, oud model) met DMZ-host 192.168.1.5 → ASUS RT-AX55 (WAN vast 192.168.1.5, LAN 192.168.50.1) → VM Win11-Lab 192.168.50.245. De tests zijn uitgevoerd vanuit de VM (ShieldsUP scant het adres van de bezoeker). Publieke adressen zijn in de bewijzen afgedekt.

Lab-beperking: de back-upschijf hangt aan de laptop en bereikt de VM als gedeelde map (VBOXSVR), niet als USB-schijf in de VM; bij een klant zit de schijf rechtstreeks in de pc en is loskoppelen fysiek.

Lab-beperking: een bridged VM krijgt geen adres op het ASUS-gastnetwerk (AP-isolatie); de gasttest is met de laptop zelf gedaan.

Nog uit te voeren: IPv6-poortscan (DMZ geldt alleen voor IPv4; inkomend IPv6 hangt af van de IPv6-firewall van b-box en ASUS); scans herhalen na fiber; restore-oefening met tijdmeting tegen de RTO; phishingtest op de mailbox; test van de website.

Bewijs: `bewijs/2026-12-03_test_*.png`.
