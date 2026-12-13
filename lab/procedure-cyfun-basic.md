# Procedure CyFun Basic bij een micro-kmo

Stand: 5 december 2026. Gebaseerd op CyFun Basic, CyFun 2025, versie 2025-10-01 (CCB). Basic 2025 telt 34 eisen (6 functies, met de nieuwe functie Govern) en 13 key measures. Versie 2023-03-01 blijft tijdelijk naast 2025 bestaan; daarna aanvaardt het CCB alleen nog 2025. Werk dus op 2025.

Dit is de interne werkinstructie van Weblotus. Het klantdossier staat apart in `dossier/`. Vooraf: Small volledig afgerond en gedocumenteerd; Basic bouwt daarop verder.

## Volgorde

1. Firewall-bewijs (PR.IR-01.1, DE.CM-01.1) — kwartier.
2. Logs (PR.PS-04.1, DE.AE-03.1) — nieuw tegenover Small, twee key measures.
3. Toegangsrechten (PR.AA-05.1, 05.2, 05.3) — één tabel voor een micro-kmo.
4. Inventaris en gegevens (ID.AM-01.1, 02.1, 07.1).
5. Beleid, risicoanalyse, overige papieren eisen (Govern, ID.RA, PR.AT, RS, RC).

Technisch eerst, papier daarna: het beleid schrijf je af van wat je in de techniek hebt vastgesteld.

## Stap 1 — Firewall (PR.IR-01.1, DE.CM-01.1)

Wat het CCB vraagt: firewalls op alle netwerken, geconfigureerd en actief onderhouden (PR.IR-01.1), én firewalls aan de netwerkgrens inclusief op de endpoints (DE.CM-01.1). "Standaard aan" volstaat niet; er moet bewijs zijn van configuratie.

### Router (ASUS RT-AX55)

Geavanceerde instellingen > Firewall > tabblad Algemeen. Eerst een schermafbeelding vóór (nulmeting), dan:

- Firewall inschakelen: Ja (standaard).
- DoS-beveiliging inschakelen: **Ja** (standaard Nee).
- Logged packets type: **Beide** (standaard Geen). Zonder dit houdt de router geen firewall-log bij. Dit is meteen de aanzet voor DE.AE-03.1.
- Respond ICMP Echo (ping) Request from WAN: Nee (standaard).
- IPv6-firewall inschakelen: Ja (standaard).
- Toepassen, dan schermafbeelding ná.

### Kantoor-pc (Windows 11)

Windows-beveiliging > Firewall en netwerkbeveiliging. Drie profielen (Domein, Privé, Openbaar), elk met "Firewall is ingeschakeld". Eén schermafbeelding van dat overzicht. Niet aanmelden als beheerder; het overzicht is leesbaar als Standard user.

Let op welk profiel actief is. Op het kantoornetwerk hoort Privé: Instellingen > Netwerk en internet > Ethernet > Netwerkprofieltype: Privé. Lukte als Standard user zonder beheerdersvraag. Schermafbeelding.

### Lab: VM achter de router hangen

Met VirtualBox op NAT (standaard) zit de VM op 10.0.2.x met VirtualBox als gateway; de ASUS is dan geen firewall voor de VM. Omzetten:

1. Laptop verbinden met het klantnetwerk (ElektroSelders), niet met de thuiswifi: een bridged VM volgt het netwerk van de kaart waaraan ze hangt.
2. VM afsluiten. Settings > Network > Adapter 1 > Attached to: Bridged Adapter; Name: de wifi-kaart van de laptop (Intel Wi-Fi 6 AX201). OK.
3. VM starten, `ipconfig`: adres 192.168.50.x, gateway 192.168.50.1. Website openen als internettest.

Bridged over wifi werkte op deze laptop. Werkt het niet (adres 169.254.x.x of nog 10.0.2.x): kabel van laptop naar ASUS en de Ethernet-kaart kiezen.

## Stap 2 — Logs (PR.PS-04.1, DE.AE-03.1)

Wat het CCB vraagt: logs bijhouden, documenteren en monitoren (PR.PS-04.1); logging van beveiligingstools aan, logs geback-upt, een vooraf bepaalde bewaartermijn, en regelmatig nakijken (DE.AE-03.1). Techniek is het kleine deel; de routine (wie, wanneer, wat) is de eis.

### Kantoor-pc (Windows 11)

1. Nulmeting als Standard user: Event Viewer openen, overzicht. Security-log toont N/A en Administrative Events geeft "Access is denied". Schermafbeelding: dat is bewijs voor least privilege (PR.AA-05.3).
2. Afmelden, aanmelden als beheerder. Event Viewer > Custom Views > Administrative Events. Elke Error en Critical aanklikken en duiden. Opzoeken wat je niet kent; niet gokken.
3. Windows Logs > Security > rechtsklik > Properties. Maximum log size op 102400 KB; "Archive the log when full, do not overwrite events". OK. Schermafbeelding vóór en ná.
4. Noteer in het dossier: wat genegeerd wordt en waarom (met bron), wat de bewaartermijn is, wie wanneer nakijkt.

### Router (ASUS RT-AX55)

Systeemlogboek > Algemeen logboek. Sinds "Logged packets type: Beide" (stap 1) staan er `kernel: DROP`-regels in, plus `HTTPD: [LOGIN]` voor aanmeldingen op de beheerpagina. Knop **Opslaan** downloadt het log als bestand; dat is de enige manier om het te bewaren. "Externe logboekserver" leeg laten bij een micro-kmo.

### Routine voor de klant

Op de maandelijkse controledag: Administrative Events en Security nakijken als beheerder; routerlog nakijken op onbekende aanmeldingen en opslaan in Documenten\Logs. Staat in het dossier als afspraak.

## Stap 3 — Toegangsrechten (PR.AA-05.1, 05.2, 05.3)

Wat het CCB vraagt: rechten bepaald, beheerd, afgedwongen en herzien; wie heeft toegang tot bedrijfskritieke informatie en hoe; least privilege.

Voor een micro-kmo is dit één document (`dossier/toegangsrechten.md`), vier delen:
1. Tabel per systeem: account, wie, rechten, waarvoor, hoe aanmelden. Ook de wifi-sleutels en de back-upschijf, want dat zijn toegangen zonder account.
2. Bedrijfskritieke informatie: waar staat ze, wie kan erbij, hoe.
3. Least privilege: per account wat het níet kan.
4. Beheer: wat gebeurt bij wijziging en vertrek; halfjaarlijkse herziening; wijzigingslog.

Vul het in vanuit wat er al is: Small punt 6 (accounts), punt 4 (wifi), punt 5 (back-up), stap 2 (Standard user leest het Security-log niet). Geen wachtwoorden in het document.

Eigen account voor de dienstverlener: bij deze testklant niet; je werkt met het beheerdersaccount van de klant onder toezicht. Bij een echte klant is een eigen account traceerbaar en intrekbaar, maar het is een extra account dat beheerd moet worden. Beslissing per klant, en ze staat in deel 1.

## Stap 4 — Inventaris (ID.AM-01.1, 02.1, 07.1)

Wat het CCB vraagt: een inventaris van hardware, van software en (cloud)diensten, en van de gegevens, elk met eigenaar en herziening.

Eén document (`dossier/inventaris.md`), drie tabellen. Vraag de klant letterlijk af: welke toestellen (ook smartphone en printer), welke online diensten (website, domein, afspraken, boekhouding, e-mail), welke gegevens en waar ze staan. Alles wat een aanmelding heeft, komt ook in `toegangsrechten.md`.

Elke online dienst die je tegenkomt, krijgt meteen een nulmeting van het account: wachtwoord, MFA, herstel. Bij deze testklant bleek het WordPress.com-account, eigenaar van site en domein, zonder wachtwoord en zonder MFA te werken (aanmelding via e-maillink). Dat is het type vondst waarvoor de inventaris dient.

### WordPress.com
Mijn WordPress.com-account > Beveiliging: wachtwoord instellen, tweestapsverificatie met authenticator-app (back-upcodes offline), herstel-e-mail. Schermafbeelding vóór en ná.

### WordPress.com: back-up van de website
Eerst nakijken wat het plan van de klant bevat: cloud.jetpack.com/backup/<domein>. Staat daar "Upgraden naar het Business abonnement", dan is er geen terugzetbare back-up (Jetpack VaultPress Backup zit pas in Business). Niet aannemen dat een betaald plan een back-up heeft.

Zonder Business, op de controledag:
1. wp-admin > **Tools** > **Exporteren** > **Gehele inhoud** > **Exportbestand downloaden**. Levert één XML-bestand met pagina's, berichten, menu's, stijlen en sjablonen.
2. Het bestand op de kantoor-pc in Documents zetten (hier: `Documents\Website-bacckup`), zodat File History het meeneemt. Downloaden in een browser op de kantoor-pc zelf, of overzetten; een export die op de laptop van de dienstverlener blijft staan is geen back-up van de klant.
3. Thema en originele afbeeldingen horen in GitHub (of een andere plek buiten WordPress.com).

Wat de export niet bevat: de mediabestanden zelf (alleen naam en adres), en gebruikers of klantgegevens van een klantenzone. Het exportbestand openen en nakijken leert ook wat er aan ongebruikte media op de site staat.

### WordPress.com: verwerkersovereenkomst (DPA)
De DPA (Data Processing Addendum) is het contract waarin Automattic vastlegt hoe het de persoonsgegevens van de sitebezoekers verwerkt; de AVG vraagt zo'n overeenkomst met elke verwerker. Het is geen vinkje maar een aanvraag met een document dat terug moet.

1. Aangemeld met het account dat eigenaar is van de site: my.wordpress.com/me > **Voorkeuren** > **Privacy** > kader **Addendum gegevensverwerking**. Schermafbeelding, dan **Een DPA aanvragen**. Rechtstreeks adres: my.wordpress.com/me/privacy.
2. Binnen enkele minuten komt er een mail van Privacy Team (privacypolicyupdates@automattic.com) op het adres van het account, met de DPA als pdf (13 pagina's, door Automattic al getekend via Docusign).
3. De klant vult op pagina 6 het kader USER in: Name, Address, Email, Date. Een aparte handtekeninglijn is er niet. De pdf heeft geen invulbare velden: afdrukken en met de hand invullen, of de tekst er met een pdf-programma op zetten.
4. Terugsturen met **Reply** op die mail, pdf als bijlage. Schermafbeelding van de verzonden mail als bewijs. Een "privacy representative" alleen opgeven als de klant er een heeft.

De klant is de partij in het contract, niet de dienstverlener: naam en adres van de klant, en de klant stuurt terug. In het lab (11-12-2026) is alleen stap 1 en 2 uitgevoerd; de DPA is niet teruggestuurd.

### Smartphone (Android, Samsung)
De gsm hoort in de inventaris zodra er een authenticator-app of zakelijke mail op staat. Vier controles, elk een schermafbeelding. Menunamen zoals op een Samsung in het Nederlands (One UI, Android 15):

1. **Patchniveau**: Instellingen > Info telefoon > Software-informatie > "Niv. Android-beveiligingspatch". Ouder dan twee maanden: Instellingen > Software-update > Downloaden en installeren, daarna opnieuw kijken. Waarom: zonder patches blijven bekende lekken open (ID.AM-08.2).
2. **Play Protect**: Play Store > rond profielicoon rechtsboven (naast het belletje) > Play Protect. Moet "Geen schadelijke apps gevonden" tonen, met het tijdstip van de laatste scan. Daarna het tandwiel rechtsboven (Instellingen voor Play Protect): "Apps scannen met Play Protect" moet aan staan. Twee schermafbeeldingen: het eerste scherm bewijst alleen dat er nu een scan liep, het tweede dat het scannen automatisch gebeurt. Werkt per toestel, het actieve Google-account maakt niet uit. Waarom: dit is de antimalware van Android (DE.CM-01.2).
3. **Schermvergrendeling**: Instellingen > Vergrendelscherm en AOD > "Schermvergrendeling en biometrie" toont het type. Pincode, patroon of wachtwoord, eventueel met vingerafdruk. Waarom: wie de gsm vindt, heeft anders de tweede factor in handen. Alleen het type vastleggen, nooit de code.
4. **Wifi**: Instellingen > Verbindingen > Wi-Fi. Zakelijke gsm op het kantoornetwerk, niet op het gastnetwerk; bezoekers omgekeerd. De schermafbeelding afsnijden onder "Huidig netwerk": de lijst eronder toont netwerken van buren.

## Stap 5 — Beleid en papieren eisen

Het CCB biedt negen Word-sjablonen voor Basic (cyfun.eu > Toolbox > Policy templates, ook in het Nederlands). Ze zijn geschreven voor een bedrijf met IT-afdeling, AD, VLAN's en een CIRT. Voor een micro-kmo: inkorten tot wat geldt, en per sjabloon één zin waarom de rest niet van toepassing is. Documentcontrole en versietabel van het CCB overnemen, zodat de verificateur de structuur herkent.

Wat ervan gemaakt is bij deze testklant (`dossier/beleid/`):
- 00 Cyberbeveiligingsbeleid: rollen, wettelijke eisen, risicostrategie, risicoanalyse als tabel van 10 dreigingen, prioritering. Dekt in één document zes eisen.
- 01 Wachtwoorden, 02 Netwerk, 03 Updates, 04 Back-up en herstel (met RPO/RTO en rampscenario's), 05 10 gouden regels (te ondertekenen).
- Toegangsbeleid en Assetmanagement niet apart: `toegangsrechten.md` en `inventaris.md` aangevuld met wat in het sjabloon stond en bij ons ontbrak.
- Cyber Incident Response Plan niet overgenomen (18 pagina's): het incidentcontactblad uitgebreid met classificatie, wie beslist, datalekmelding en evaluatie na incident.

Het beleid telt pas als de zaakvoerder het goedkeurt en ondertekent. Zonder handtekening blijft GV.PO-01.1 "gedeeltelijk".

## Web- en e-mailfilters (PR.PS-05.1)

Menunamen in het Engels; de Windows-evaluatieversie en Gmail staan bij deze testklant in het Engels.

Edge, als gewone gebruiker: Settings > Privacy, search, and services > Security. Aanzetten en schermafbeelding: "Protect from harmful sites and downloads (SmartScreen)", "Block potentially unwanted apps" (standaard uit), "Website typo protection", "Automatically switch to more secure connections with Automatic HTTPS" (standaard uit), "Enhance your security on the web" op Balanced (standaard uit). Laten staan: Scareware blocker (preview), Edge Secure Network (VPN, niet nodig).

Gmail: map Spam (bewijs dat de filter werkt) en Settings > See all settings > Filters and Blocked Addresses (bewijs dat er geen uitzonderingen zijn). Eigen filters "never send to Spam" zijn een bekende manier waarop phishing toch binnenkomt; alleen toestaan voor één afzenderadres, met reden in het dossier.

## Routerscan en AiProtection (DE.CM-03.1, PR.IR-01.1)

De ASUS heeft onder AiProtection een gratis beveiligingsscan ("Beoordeling van routerbeveiliging"). Altijd draaien, vóór en ná: hij controleert 14 à 15 punten (standaardwachtwoord, WPA, WPS, UPnP, beheer vanaf WAN, ping, DMZ, port forwarding, FTP, AiProtection). Bij deze testklant vond hij na Small nog **UPnP aan**; dat was in Small gemist. Uitzetten: WAN > Internetverbinding > UPnP inschakelen: Nee. Op dezelfde pagina: Enable DNS Rebind protection: Ja.

AiProtection (Trend Micro) is het netwerkdeel van DE.CM-03.1 zonder abonnement. Het vraagt een EULA: domeinnamen en app-verkeer gaan naar Trend Micro. Dat is een beslissing van de klant; zo voorleggen: "De router kan bekende kwaadaardige sites en besmette toestellen blokkeren, maar dan gaan de adressen van de sites die u bezoekt naar Trend Micro. Wilt u dat?" Drie opties, met het antwoord in het dossier:
- AiProtection aan (meeste bescherming, meeste gegevens naar een derde).
- Beveiligde DNS op de router (WAN > DNS-server > Toewijzen > Quad9 of Cloudflare for Families): blokkeert kwaadaardige domeinen voor alle toestellen, kleinere privacyprijs, geen detectie van besmette toestellen.
- Alleen Edge SmartScreen op de pc.

Let op: de hoofdschakelaar "Ingeschakeld AiProtection" moet op ON; de twee onderdelen eronder kunnen op ON staan terwijl de hoofdschakelaar uit is, en dan doen ze niets. De scan blijft dan oranje.

## Verificatie van buitenaf (testfase)

Eerst de opstelling: hangt de te testen router achter een providerrouter, dan op die providerrouter **DMZ-host** naar het WAN-adres van de eigen router zetten (Proximus b-box: Access Control > Firewall > DMZ Host), en op de eigen router het WAN op een **vast IP** (anders wijst de DMZ morgen naar een ander toestel). Zonder DMZ test je de providerrouter, niet de eigen router. Bij een klant met alleen een providerrouter: geen DMZ, je test die router zelf.

Tests, vanuit een pc achter de router (de scanner scant het adres van de bezoeker):
1. grc.com/shieldsup > Proceed > **GRC's Instant UPnP Exposure Test**. Moet: "did not respond".
2. Zelfde pagina, blauwe balk > **All Service Ports**. Moet: alle 1056 groen (Stealth). Onder het raster "TruStealth Analysis": TCP, unsolicited, ping. Ping "received" achter een providerrouter is meestal die router, niet de eigen; noteren, niet als fout van de eigen router.
3. Routerlog nakijken: DROP-regels van de scanner (4.79.142.192–207) én van willekeurige internetadressen. Dat laatste is het sterkste klantargument: zoveel pogingen per minuut, allemaal geweigerd.

Op elke GRC-pagina staat het publieke IP meerdere keren (vak, lopende tekst, reverse DNS onderaan). Alles afdekken voor het dossier.

Na een nieuwe providerrouter (bv. overstap naar fiber): DMZ en vast IP opnieuw, scans herhalen, nulmeting van de nieuwe box eerst.

## Verificatie van binnenuit: gastnetwerk

Laptop (niet de VM) op het gastnetwerk, **kabel eruit**. `ipconfig` (gast krijgt bij ASUS een eigen subnet, 192.168.102.x), dan `ping` naar de router (LAN-adres), de kantoor-pc en de gastgateway, en `http://<gastgateway>` in de browser. Alles moet mislukken; alleen `ping 8.8.8.8` moet lukken. Eén schermafbeelding met alle resultaten.

## Verificatie van binnenuit: antimalware (EICAR)

Als gewone gebruiker in Notepad de EICAR-teststring (68 tekens, eicar.org) plakken en opslaan als eicar.txt in Documents. Defender moet detecteren als Virus:DOS/EICAR_Test_File. Niet op een pop-up wachten: Windows Security > Protection history. Staat er "action needed": op het blok klikken > Actions > Remove. Bewijs: het blok "Threat quarantined" met datum. Het bestand is onschadelijk; het is de afgesproken teststring die elke antivirus herkent.

## Windows Security Home nalopen

Na de EICAR-test: Windows Security > Home. Elk geel uitroepteken afhandelen en noteren: App & browser control "Turn on" (PUA in Defender; staat standaard uit, aanzetten); Device security "Memory integrity" (aanzetten op een fysieke pc; in een VM lukt het niet door stuurprogramma's, noteren als lab-beperking); Account protection "Sign in with Microsoft" (Dismiss: lokale accounts zijn een bewuste keuze); Virus & threat protection "Set up OneDrive" (Dismiss: back-up is File History naar offline schijf, tot er Microsoft 365 is).

## Verificatie: phishingtest

Eén nagemaakte mail, verstuurd tussen twee eigen adressen (nooit naar derden, nooit met een echt bedrijfsdomein van een ander): factuurfraude met link, onbestaand afzenderdomein in de handtekening, tijdsdruk, verzoek om bankgegevens, verzonnen factuurnummer. Twee metingen: komt hij in Inbox of Spam (filter), en welke kenmerken benoemt de gebruiker zelf, zonder voorzeggen (mens). Noteer het aantal herkende kenmerken en welke gemist zijn; de gedragskenmerken worden bijna altijd gemist. Resultaat gaat in beleid 05 als startpunt van de jaarlijkse oefening.

## Verificatie: website (WordPress)

Zonder aanmelding, in de browser: `/wp-json/wp/v2/users`, `/?author=1` en `/wp-sitemap-users-1.xml`. Toont de site gebruikersnamen, dan weet een aanvaller de aanmeldnaam. Draait de site op een eigen thema, dan sluit het thema ze af voor niet-aangemelde bezoekers (`rest_pre_dispatch`, `template_redirect`, `wp_sitemaps_add_provider`; zie thema v2.9). Dat kan ook op WordPress.com Premium: "geen plugins" betekent niet "geen eigen code". Zonder eigen thema: weergavenaam op de bedrijfsnaam en webadres op het eigen domein (my.wordpress.com/me/account), rest aanvaarden met MFA. Bij zelf gehoste WordPress: beveiligingsplugin of dezelfde code. Daarna `/wp-login.php` en `/wp-admin/`: noteren welke aanmeldwegen er zijn. Op WordPress.com zijn dat er twee: "Login met WordPress.com" (MFA van het account) en "Login met gebruikersnaam en wachtwoord" (geen MFA, wel een rekensom van Jetpack). De tweede is nodig voor gewone sitegebruikers; nagaan wie ze gebruikt en met welk wachtwoord. Laat de eigenaar beide wegen één keer proberen: bij Elektro Selders vroeg ook de tweede weg de code van de authenticator (13-12-2026), dus de MFA van het WordPress.com-account is niet te omzeilen. Die test doet de klant zelf, de dienstverlener vult geen wachtwoorden in. `xmlrpc.php` is op WordPress.com altijd actief (Jetpack). Na een wijziging 5 minuten wachten: antwoorden van de REST-API zitten ook in de cache. Staat "Zoekmachines ontmoedigen" aan, dan geeft `/wp-sitemap.xml` een 404; dat is geen fout van het thema. Headers: securityheaders.com met het domein. Ontbreken er headers en draait de site op een eigen thema, dan kan het thema ze meesturen (`send_headers` in `functions.php`): X-Frame-Options SAMEORIGIN, X-Content-Type-Options nosniff, Referrer-Policy, Permissions-Policy. Dat werkt ook op WordPress.com Premium (13-12-2026: van D naar A). Na de wijziging 5 minuten wachten voor de herscan: WordPress.com en de scanner tonen eerst nog een kopie uit de cache. Content-Security-Policy apart aanpakken en testen; te streng breekt ingebedde diensten.

## Poort handmatig openzetten (alleen als het echt moet)

Eerst vragen: moet het via een open poort? Cloud-oplossing (toestel belt zelf naar buiten) of VPN gaat voor. Zo ja:
1. Toestel vast IP geven: LAN > DHCP-server > Handmatig toegewezen IP (MAC + IP).
2. WAN > Virtuele server / Poort doorsturen: naam, externe poort, interne poort, intern IP, protocol. Toepassen.
3. Van buiten testen dat het werkt, en met ShieldsUP dat alleen die poort open is.
4. Dossier: poort, toestel, reden, datum, aanvrager. Risicoanalyse: toestel is bereikbaar van internet, dus firmware en geen standaardwachtwoord.

UPnP blijft uit; de klant krijgt geen pop-up en merkt niets, want niets wat een micro-kmo gebruikt heeft een open poort nodig.

## Toegang op afstand

De vraag aan de klant is niet "wil je een VPN" maar "wat staat er op kantoor dat je van thuis nodig hebt". Meestal niets (mail, boekhouding, documenten in de cloud): dan geen toegang op afstand, en zo in de scope. Staat er wel iets: Documenten naar de cloud verhuizen gaat voor op VPN + extern bureaublad. VPN op de ASUS kan (WireGuard/OpenVPN), maar CyFun vraagt dan MFA op die toegang, en dat kan de router niet zelf.

## Valkuilen

- ShieldsUP op de gsm openen scant de gsm, niet het netwerk. Altijd vanuit een pc achter de router.
- Zonder Guest Additions geen klembord tussen laptop en VM; VirtualBox > Devices > Insert Guest Additions CD Image, installeren als beheerder, dan Devices > Shared Clipboard > Bidirectional.

- Routerscan na Small draaien: hij vindt wat je zelf gemist hebt (UPnP).

- Meldingen van de eigen WordPress.com-site belanden in Gmail-Spam (verstuurd namens het Gmail-adres). Bij elke klant met Gmail + WordPress nakijken.
- De Spam-map bevat adressen en telefoonnummers: schermafbeelding afsnijden boven de berichtenlijst.

- De cyfun.eu-site blokkeert geautomatiseerde opvragingen; de sjablonen zelf downloaden in de browser.
- Het CCB-wachtwoordsjabloon bevat nog een verplichte periodieke wissel; dat is achterhaald (NIST SP 800-63B) en het sjabloon zegt dat zelf in de inleiding. Niet overnemen.

- Een WordPress.com-account kan bestaan zonder wachtwoord (magic link via e-mail). Dan is de hele site zo veilig als de mailbox. Altijd wachtwoord én MFA zetten.
- Na het wijzigen van wachtwoord of MFA weigert WordPress.com gevoelige wijzigingen met "A fresh access token must be used to access this endpoint". Uitloggen, opnieuw inloggen, dan de herstel-e-mail invullen.
- Een gebruiker met rol Klant op de site (geen WordPress.com-account) krijgt geen MFA. Noteren als beperking.
- WordPress.com Premium heeft geen Jetpack-back-up, en "Tools > Mediabestanden exporteren" is op dat plan alleen een doorverwijzing naar Jetpack VaultPress Backup (Business). In het dossier stond eerst dat Premium een back-up bevatte; dat was niet nagekeken. Altijd op het scherm controleren.
- De Engelse helppagina's van WordPress.com geven voor de DPA een ander menupad (**Privacy** rechtstreeks in het zijmenu). In het huidige dashboard zit Privacy onder Voorkeuren. Eerst op het scherm van de klant kijken, dan pas het pad noteren.
- De gebruikersnaam op WordPress.com staat rechtsboven in het dashboard ("Hallo …") en in het profielmenu (@…). Niet uit het hoofd noteren.

- Als Standard user zie je het Security-log niet en geeft Administrative Events een foutmelding. Niet proberen te omzeilen; aanmelden als beheerder.
- Regedit en Event Viewer-instellingen: ook als beheerder werkt een wijziging soms pas met "Run as administrator" (UAC).
- Event 2042 "Config Read Failed, Config 18, Access is denied", tweemaal bij elke start: bekend Microsoft-probleem (Windows 11 24H2, sinds juni 2025), firewall werkt. Niet als defect noteren. Eerst opzoeken, dan duiden: de eerste lezing "komt door de netwerkwissel" was fout.
- Het routerlog staat in het geheugen van de router en verdwijnt bij herstart. Opslaan als bestand, of het is weg.
- Het routerlog bevat MAC- en IP-adressen. Schermafbeelding afsnijden boven het logvenster voor het dossier; het opgeslagen logbestand blijft bij de klant.
- Een aanmelding vanaf een onbekend adres in het routerlog kan een tweede toestel van jezelf zijn (laptop naast VM). Nakijken met `ipconfig`, dan pas concluderen.
- Zoeken naar "what is my public ip" in Bing toont het adres van Bings eigen bot (Microsoft, msnbot), niet het jouwe. Rechtstreeks een IP-site openen (ifconfig.me). Het publieke adres van een klant is herleidbaar: afdekken in het dossier.
- Een router die via zijn WAN-poort achter een andere router hangt (lab: thuisrouter) is niet de grens met internet. Het WAN IP op de Netwerkkaart verraadt dit (privé-adres 192.168.x.x). Bij de klant nakijken of de providerrouter nog een eigen firewall heeft; dan zijn er twee.
- De firewallpagina van ASUS toont geen wachtwoorden of sleutels; schermafbeeldingen kunnen zonder afdekken.

## Nog niet in deze procedure

Alle vijf stappen uitgewerkt. Open punten staan in het dossier, deel 4.
