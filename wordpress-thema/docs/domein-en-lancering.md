# Eigen domein koppelen, site lanceren, Netlify stopzetten

Handleiding bij wat op 25 november 2026 gedaan is voor **lotusflow.net** → WordPress.com-site
`famous-pirate-blizzard.wpcomstaging.com` (Elektro Selders, plan Premium). Zo kun je het de volgende
keer zelf, voor een echte klant.

## Accounts en logins (geen wachtwoorden hier)

| Dienst | Waar | Account | Opmerking |
|---|---|---|---|
| WordPress.com (site, domeinkoppeling, Premium) | wordpress.com / lotusflow.net/wp-admin | lotusflow.contact@gmail.com (gebruikersnaam `lotusflow.contact`) | Klantaccount. Inloggen op wp-admin via de link "Login met gebruikersnaam en wachtwoord", niet via de blauwe WordPress.com-knop. Jetpack vraagt een rekensom. |
| Google Search Console | search.google.com/search-console | Google-account **lotusflow.contact@gmail.com** | In Chrome: profiel **"David • Lotusflow"**. In het persoonlijke profiel "David" (ander Google-account) toont Search Console een verificatiescherm — dan zit je in het verkeerde account; "Later verifiëren" klikken, niets verwijderen. |
| Bing Webmaster Tools | bing.com/webmasters | Google-account lotusflow.contact@gmail.com | Zelfde profiel als Search Console. |
| Cal.com (agenda Mijn Elektro) | app.cal.com | lotusflow.contact@gmail.com, gebruikersnaam `lotusflow` | Gratis plan, Google Agenda gekoppeld. |
| Vimexx (domein lotusflow.net, DNS) | my.vimexx.nl | eigen Vimexx-klantaccount van David | Domein opgezegd per 05-09-2027. |
| GitHub (code + documentatie) | github.com/davidgenyn/elektro-selders | davidgenyn | |
| Netlify (oude Decap-hosting) | app.netlify.com | login via GitHub (davidgenyn), team "Weblotus" | Project elektro-selders **verwijderd op 3 dec 2026**; team gaat op 9 dec 2026 naar Free. Zie §5. |
| DecapBridge (oude klantlogin Decap) | decapbridge.com | eigenaar: Google-login **persoonlijk Google-account van David (contact: info@weblotus.be)**; klantlogin: lotusflow.contact@gmail.com (e-mail) | **Afgesloten 3 dec 2026**: site Elektro Selders verwijderd, klantaccount verwijderd. Het eigenaarsaccount zelf gaf bij "Delete your account" een "unexpected error" en staat nog leeg; onschadelijk. |

Les (3 dec 2026): dit blok ontbrak en daardoor was niet meer terug te vinden onder welk Google-account Search Console
stond. Bij elke nieuwe dienst meteen hier een regel toevoegen.

Volgorde: **1 domein koppelen in WordPress.com → 2 DNS aanpassen bij de registrar → 3 wachten op
verificatie → 4 site lanceren → 5 oude hosting stopzetten.** Niet omgekeerd: zet je eerst de DNS om,
dan wijst het domein naar WordPress.com terwijl dat het domein nog niet kent.

Wat er vooraf stond bij Vimexx (DNS van lotusflow.net, nog naar Netlify):

![DNS bij Vimexx vóór de wijziging](domein/00_vimexx_dns_voor.png)

## 1. Domein koppelen in WordPress.com

1. Log in op WordPress.com met het account van de klant (hier: lotusflow.contact@gmail.com).
2. Ga naar `https://wordpress.com/domains/add/use-my-domain/<site-adres>` of via het dashboard:
   **Upgrades → Domeinen → Domein toevoegen → Gebruik een domein dat je al bezit**.
3. Scherm "Voer je domein in": typ het domein (`lotusflow.net`) → **Doorgaan**.
4. Scherm "Je domein instellen" met twee kaarten:
   - *Draag je domeinnaam over naar WordPress.com* — domein verhuist naar WordPress.com als registrar,
     duurt 5–7 dagen. **Niet gekozen.**
   - *Koppel je domeinnaam aan deze site* — domein blijft bij Vimexx, alleen DNS wijst naar
     WordPress.com. **Dit gekozen.** (Het koppelen zelf kostte niets op het Premium-plan.)
5. Je komt op **Verbindingsverificatie** (`my.wordpress.com/domains/<domein>/domain-connection-setup`).
   WordPress.com toont per record de *huidige* en de *verwachte* waarde. Dit zijn de waarden die je
   bij de registrar moet zetten; neem ze over van dit scherm, niet uit een handleiding.

![WordPress.com toont de verwachte DNS-records](domein/03_wpcom_verwachte_dns.jpg)

Voor lotusflow.net vroeg WordPress.com:

| Type | Naam | Waarde |
|---|---|---|
| A | @ | 192.0.78.154 |
| A | @ | 192.0.78.202 (tweede A-record, erbij) |
| CNAME | www | lotusflow.net |

## 2. DNS aanpassen bij Vimexx

my.vimexx.nl → **Mijn Domeinen** → het domein → sectie **DNS** → knop **DNS wijzigen**.

Wijzigen:
- het A-record `@` (stond op `75.2.60.5`, Netlify) → `192.0.78.154`
- het CNAME-record `www` (stond op `elektro-selders.netlify.app.`) → `lotusflow.net.`

Toevoegen (**Nieuw record toevoegen** onderaan de lijst): naam `@`, type `A`, content `192.0.78.202`,
TTL 24h. Dan **Opslaan**. Vimexx meldt "De DNS records zijn geupdate en binnen 2 a 4 uur actief".

**Niet aanraken** — die horen niet bij de website:
- `MX` (improvmx) en `TXT v=spf1…`, `_dmarc`, `_domainkey`: e-mail
- `NS` (zxcs): nameservers van Vimexx
- `TXT google-site-verification=…`: Google Search Console
- `CNAME …verify.bing.com.`: Bing Webmaster Tools
- `ftp`, `mail` A/AAAA: Vimexx-hosting, onschadelijk

Resultaat (het tweede A-record is daarna nog toegevoegd):

![DNS bij Vimexx na de wijziging](domein/04_vimexx_dns_na.png)

Let op bij Vimexx: bovenaan het domein stond **"Wordt opgezegd op 05-09-2027"** met een knop
"Opzegging annuleren". Dat betekent dat het domein niet automatisch verlengd wordt. Bij een echte
klant: nakijken.

## 3. Wachten op verificatie

Terug op het scherm Verbindingsverificatie in WordPress.com staat per record "Aan het verifiëren" of
"Geverifieerd". WordPress.com controleert zelf opnieuw en mailt als alles groen is; je hoeft niets te
doen. Vimexx zet de TTL op 24 uur, dus het kan tot een dag duren; WordPress.com noemt zelf 72 uur als
maximum.

![Verificatie: www al groen, A-records nog bezig (40 min na de wijziging)](domein/05_wpcom_verificatie.jpg)

## 4. Site lanceren

Zolang een WordPress.com-site niet gelanceerd is, staat hij op "Binnenkort beschikbaar": bezoekers
zien een wachtpagina en `robots.txt` is `Disallow: /`.

Lanceren: in het WordPress-dashboard (wp-admin) staat bovenaan de knop **Site lanceren**
(= `https://wordpress.com/setup/launch-site?siteSlug=<site-adres>`). Klik → "Je site is binnen enkele
ogenblikken live" → terug in het dashboard is de knop weg. Geen betaalstap op het Premium-plan.

Na lancering én domeinverificatie: controleer `https://<domein>/robots.txt` (mag niet meer
`Disallow: /` zijn) en bekijk de site in een privévenster.

## 5. Netlify stopzetten (oude Decap-hosting)

Beslissing 25 nov 2026: Netlify naar het **Free**-plan; de site mag blijven staan zolang hij gratis is.

app.netlify.com → team linksboven → **Usage & billing** → tab **Billing details** → bij plan Personal de
link **Free Plan →** → bevestigen. Op Free: 0 credits, de site gaat offline, geen kosten.
Let op: op het tabblad General staat alleen "Upgrade"; de downgrade-link staat op Billing details, in het vak
"Delete payment method". Gedaan op 25 nov 2026 (door David, in het david.genyn-profiel).
(Een site verwijderen: Site configuration → General → Danger zone → Delete site. Niet gedaan.)

**Vervolg 3 dec 2026 — project verwijderd.** Netlify mailde "You've used 75% of your credits on Weblotus". Het team
stond nog op het Personal-plan ($9/maand, 1000 credits) tot het einde van de factuurperiode (9 dec); de downgrade
naar Free was ingepland, niet al uitgevoerd. Usage & billing → Credits toonde dat vrijwel alle credits naar
**Production deploys** gingen: de Netlify-site was nog gekoppeld aan de GitHub-repo `elektro-selders`, en elke commit
(thema, documentatie, het cyberdossier van 2–3 dec) liet de oude Decap-site opnieuw bouwen. Pieken: 25 nov (±240
credits), 26 nov, 2 dec.

![Netlify: credits gaan naar builds](domein/16_netlify_credits.png)

Gedaan: Projects → elektro-selders → **Project configuration → Configuration → Danger zone → Delete this project**
(projectnaam typen ter bevestiging). Gevolg: geen builds, geen verbruik, geen mails meer; de code blijft in GitHub
(`netlify.toml`, `admin/` en de Decap-bestanden staan er nog als archief en doen niets). Het team Weblotus blijft
bestaan en wordt op 9 dec Free. DecapBridge is dezelfde dag afgesloten (zie Accounts bovenaan). Niet gedaan, kan later: de GitHub-app "Netlify"
loskoppelen (GitHub → Settings → Applications).

Les: een gratis of goedkoop hostingproject dat aan een actieve repo hangt, kost credits bij elke commit, ook als
niemand de site nog gebruikt. Bij een afgebouwde site het project verwijderen, niet alleen het plan verlagen.

## Na de verificatie: primair domein en vindbaarheid (gedaan 26 nov 2026)

Verificatie was op 26 nov om 12:24 volledig ("Actief", drie records "Geverifieerd"), ca. 20 uur na de DNS-wijziging.

![Primair domein gewijzigd](domein/08_primair_domein.jpg)

Gedaan op 26 nov:
1. WordPress.com → Domeinen → **Primaire websiteadres wijzigen** → lotusflow.net → Adres wijzigen.
   Melding: "alle domeinen verwijzen door naar lotusflow.net". Het wpcomstaging-adres stuurt nu door.
2. Instellingen → Zichtbaarheid site: WordPress.com had de twee vinkjes zelf al uitgezet bij het wisselen van het
   primaire adres; `robots.txt` op lotusflow.net is nu normaal (`Disallow: /wp-admin/`) en Jetpack noemt er zijn
   sitemap `https://lotusflow.net/sitemap.xml` in. (Beslissing: eerst een week vindbaar, dan terug aan.)
3. Search Console (domein-property lotusflow.net, bestond nog van de Decap-demo): sitemap
   `https://lotusflow.net/sitemap.xml` opnieuw ingediend — zelfde URL als vroeger, dus Google leest hem vers.
4. Search Console → Removals: het verzoek "Remove entire site" van 18 nov (afbouw Decap-demo) stond nog op
   "Temporarily removed" en zou de site zes maanden uit Google houden → **Cancel request**. Status "Request canceled".

![Verwijderingsverzoek geannuleerd](domein/09_search_console_removal_geannuleerd.jpg)

Les: bij het afbouwen van een demo op een domein dat later hergebruikt wordt, de verwijderingsverzoeken (Google
Removals, Bing Block URLs) noteren en ze bij de herlancering als eerste intrekken.

5. Bing Webmaster Tools (login: Google-account lotusflow.contact@gmail.com): **Configuration → Block URLs** →
   de blokkering van `https://lotusflow.net/` (18 nov, Directory) via ⋯ → Delete → bevestigen ("Block request deleted
   successfully"). **Sitemaps → Submit sitemap** → `https://lotusflow.net/sitemap.xml` (stond er al van 11 nov; opnieuw
   ingediend, status Processing).

![Bing: blokkering verwijderd](domein/10_bing_block_verwijderd.jpg)
![Bing: sitemap ingediend](domein/11_bing_sitemap.jpg)

Opgemerkt bij Domeinen: lotusflow.net toont "Wordt verlengd op 25 december 2026" — dat is WordPress.com's
domeinverbinding als product (Upgrades → Aankopen: "Inbegrepen bij abonnement", €0), niet de domeinnaam bij Vimexx.

**Kosten en einddatum (beslist 26 nov 2026):** WordPress.com Premium loopt **maandelijks aan € 18 excl. btw**
(niet de jaarprijs van ca. $8/maand uit de eerdere vergelijking). Vandaag verlengd tot 26 december 2026;
automatische verlenging daarna **uitgezet**. Na 26 december valt de site terug op het gratis plan: domeinverbinding
weg, eigen thema en plugins verwijderd, 13 GB opslag weg. Alles staat op GitHub; herbouwen = thema opnieuw via de
thema-editor + pagina's uit de patronen (zie README). Wie de demo langer wil, moet vóór 26 december verlengen.

**Agenda:** ~~3 december~~ ~~10 december~~ **gedaan op 13 december 2026** — de twee vinkjes terug aan (demo uit
Google en AI-crawlers), zie "Omkering" hieronder. Volgende datum: **26 december 2026**, Premium verloopt.

## SEO: bewijs dat het werkt (controle 3 dec 2026, 7 dagen na lancering)

Dit is wat je een klant toont als hij vraagt "wordt mijn site gevonden?". Twee controles, allebei gratis.

**Controle 1 — Google zelf.** In Google zoeken op `site:lotusflow.net`. Resultaat op 3 dec: 5 pagina's, met de
titels en beschrijvingen die het thema levert (Home, Diensten, Contact, Over ons, Mijn Elektro).

![Google: site:lotusflow.net op 3 dec 2026](domein/12_google_site_lotusflow.png)

**Controle 2 — Search Console** (Google-account lotusflow.contact@gmail.com, zie Accounts bovenaan).
Overview → Indexing: **5 geïndexeerd, 11 niet**. Pages → "Why pages aren't indexed" geeft de redenen:

![Search Console: overzicht](domein/13_search_console_overzicht.png)
![Search Console: redenen niet geïndexeerd](domein/14_search_console_redenen.png)

| Reden | Aantal | Betekenis |
|---|---|---|
| Page with redirect | 3 | adressen die doorsturen (http→https, www, wpcomstaging) — normaal |
| Excluded by 'noindex' tag | 2 | oude Decap-adressen — normaal |
| Not found (404) | 2 | oude Decap-adressen — normaal |
| Blocked by robots.txt | 1 | /wp-admin — normaal |
| Discovered – currently not indexed | 3 | `/diensten/installatie/`, `/diensten/storingen/`, `/diensten/energie/`: Google kent ze (sinds 14 nov, Decap-periode) maar heeft ze nog nooit opgehaald ("Last crawled: N/A") |

![Search Console: de drie dienstpagina's](domein/15_search_console_discovered.png)

`/afspraak/` (aangemaakt 26 nov) komt nergens voor: Google heeft die nog niet ontdekt.

**Conclusie:** 5 van de 9 pagina's staan na 7 dagen in Google. Dat is normaal voor een nieuwe, kleine site;
Google haalt de rest in zijn eigen tempo op. SEO (titels, beschrijvingen, sitemap, FAQ-structuur) werkt.

**Versnellen (gedaan 3 dec):** Search Console → veld "Inspect any URL" → adres plakken → **Request indexing**,
voor de vier ontbrekende pagina's. Google haalt ze dan meestal binnen enkele dagen op. Daarom de omkering
(vinkjes aan) een week uitgesteld naar 10 dec: dan controle herhalen (`site:lotusflow.net` → verwacht 9).

## Omkering: site weer uit de zoekmachines (gedaan 13 dec 2026)

Wat eerst is nagekeken: WordPress.com stuurt in "Klassieke stijl" elke instellingenlink naar wp-admin, dus
`wordpress.com/settings/general/…` komt uit op `wp-admin/options-general.php`. De juiste plek is dan
**wp-admin → Instellingen → Lezen → Zichtbaarheid site**: daar staan onder "Openbaar" de twee vinkjes.

Gedaan: beide vinkjes aan ("Zoekmachines ontmoedigen om deze site te indexeren" en "Delen met derden
voorkomen"), site blijft Openbaar → **Wijzigingen opslaan**.

![Instellingen → Lezen, beide vinkjes aan](domein/17_vinkjes_aan_13dec.png)

Controle, en wat erbij hoort:
- `https://lotusflow.net/robots.txt`: het tweede vinkje zet AI-bots (GPTBot, ClaudeBot, Google-Extended,
  PerplexityBot, …) op `Disallow: /`. Voor `User-agent: *` blijft alleen `/wp-admin/` geblokkeerd — het eerste
  vinkje werkt op WordPress.com **niet** via robots.txt.
- `view-source:https://lotusflow.net/` → regel 7: `<meta name='robots' content='noindex, nofollow' />`. Dát is
  het eerste vinkje; Google haalt de pagina's bij de volgende crawl uit de index.

![robots.txt: AI-bots geblokkeerd](domein/18_robots_ai_bots.png)
![noindex-tag in de broncode](domein/19_noindex_tag.png)

Stand in Google op 13 dec (vlak vóór de omkering): Home, Diensten, Contact, Over ons én de drie
dienstpagina's (installatie, storingen, energie) — de indexeringsverzoeken van 3 dec hebben dus gewerkt,
binnen 10 dagen. Daarnaast twee bijlagepagina's (`/elektrologo/`, `/favicon/`) die WordPress voor
mediabestanden aanmaakt; onschuldig, maar bij een echte klant beter uitschakelen (bijlagepagina's
doorsturen naar het bestand). Mijn Elektro staat onderaan pagina 1 van de resultaten; er is een pagina 2 (Afspraak vermoedelijk daar, niet
nagekeken). Van de 9 echte pagina's zijn er dus minstens 8 bevestigd in Google na 17 dagen.

![Google op 13 dec 2026 (boven)](domein/20_google_13dec.png)
![Google op 13 dec 2026 (dienstpagina's)](domein/21_google_13dec_dienstpaginas.png)

Terugdraaien (site weer vindbaar maken): zelfde plek, beide vinkjes uit, opslaan; daarna sitemap opnieuw
indienen in Search Console en Bing.

**Bij een echte klant:** dezelfde twee controles 1–2 weken na lancering, screenshot bewaren. Zeg erbij dat
Google weken kan nemen voor alle pagina's en dat "gevonden worden op de bedrijfsnaam" eerder komt dan
"gevonden worden op *elektricien Achel*" (daarvoor tellen concurrentie en ouderdom van de site mee).
Search Console → Performance toont later op welke zoekwoorden de site vertoond en aangeklikt wordt.

### Oorspronkelijke instructie (geschreven vóór de verificatie)

Zolang het primaire domein het wpcomstaging-adres is, staan in WordPress.com → Instellingen →
Zichtbaarheid site de vinkjes **"Zoekmachines ontmoedigen"** en **"Voorkom delen door derden"** vast aan
(grijs, niet te wijzigen) en is `robots.txt` `Disallow: /`. Daarom, zodra alle records "Geverifieerd" zijn:

1. WordPress.com → Domeinen → lotusflow.net → **Als primair domein instellen**.
2. Instellingen → Zichtbaarheid site → beide vinkjes **uit** → Opslaan. (Beslissing 25 nov 2026: de site
   eerst een week vindbaar laten zijn, daarna de vinkjes terug aan.)
3. Controleer `https://lotusflow.net/robots.txt`.

## Wat nog volgt na de domeinkoppeling

- Search Console: de bestaande domein-property `lotusflow.net` blijft geldig (TXT-record staat nog);
  nieuwe sitemap indienen: `https://lotusflow.net/wp-sitemap.xml`. Noindex van de Decap-demo geldt
  niet voor de WordPress-site.
- Bing Webmaster Tools: zelfde, sitemap opnieuw indienen.
- PageSpeed en Rich Results Test pas op `https://lotusflow.net` draaien (op het wpcomstaging-adres
  blokkeert robots.txt beide).
