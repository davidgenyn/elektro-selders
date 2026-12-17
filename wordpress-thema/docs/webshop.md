# Testwebshop op lotusflow.net (WooCommerce)

Opgezet op 16 december 2026 op de WordPress.com-site van Elektro Selders (plan Premium), als proef voor de
dienst "webshop voor een klant". Dit document beschrijft wat er gedaan is, in de volgorde waarin je het bij
een klant opnieuw doet, en wat er onderweg misliep.

Alles in deze shop is fictief: bedrijf, producten, prijzen, verzendkosten en klantgegevens.

## 1. Stand

| Onderdeel | Stand op 16 dec 2026 |
|---|---|
| Plugin | WooCommerce 11.3.2, actief |
| Thema | Elektro Selders v2.13 (WooCommerce-ondersteuning sinds v2.10) |
| Adres | `https://lotusflow.net/webshop/` |
| Zichtbaarheid | afgeschermd: winkelpagina's tonen "binnenkort" aan wie niet ingelogd is; elke ingelogde gebruiker ziet de shop en kan bestellen (v2.13) |
| Producten | 20, in 5 categorieën, 3 met varianten |
| Afbeeldingen | 20 eigen tekeningen (PNG, 800 × 800) |
| Betaling | overschrijving, zonder rekeningnummer |
| Verzending | België € 6,95 of gratis afhalen in Achel |
| Btw | 21 %, prijzen inclusief |
| Testbestelling | nr. 4656, € 16,85, geslaagd |

## 2. Wat het kost

Opgezocht op 16 dec 2026. De prijspagina van WordPress.com zelf kon niet geopend worden; de bedragen komen van
andere sites en staan in dollar. De europrijs staat op de factuur van WordPress.com.

| Plan | Per maand bij jaarbetaling | Per maand bij maandbetaling |
|---|---|---|
| Personal | $4 | $9 |
| Premium (deze site) | $8 | $18 |
| Business | $25 | $40 |
| Commerce | $45 | $70 |

- Sinds 2 april 2026 mogen plugins op elk betalend plan, dus WooCommerce werkt op Premium. WooCommerce zelf is gratis.
- Staging en back-ups zitten pas vanaf Business in het plan.
- Commissie van WordPress.com op verkopen: 0 % op Business en Commerce. Voor Personal en Premium geen cijfer gevonden.
- Mollie: geen vaste maandkosten, wel een kost per geslaagde betaling. Het tarief voor Bancontact was op Mollies
  eigen pagina niet eenduidig (zowel 1,40 % + € 0,25 als € 0,39 stond er). Niet uitgezocht: testmodus en of een
  account zonder btw-nummer kan.

Bronnen: `theguidex.com/insights/woocommerce-on-wordpress-com`, `eseospace.com/blog/wordpress-com-plans/`,
`mollie.com/en/payments/bancontact`.

## 3. Stappen

### 3.1 Inloggen
- Het WordPress.com-account van deze site is `lotusflow.contact@gmail.com`, niet het persoonlijke adres.
- Het account heeft tweestapsverificatie. Na het wachtwoord vraagt WordPress.com een code uit de
  authenticator-app op de gsm. Die code komt niet per mail.
- Een inloglink uit een mail logt alleen de browser in waarin je hem opent.

### 3.2 WooCommerce installeren
Plugins → Nieuwe plugin → "WooCommerce" → Nu installeren → Activeren. Daarna start de wizard:

| Vraag van de wizard | Gekozen |
|---|---|
| Gebruiksgegevens delen met WooCommerce | uitgevinkt (stond aan) |
| "Welke van deze beschrijft je het beste" | overgeslagen |
| Winkelnaam | Elektro Selders |
| Sector | Anders |
| Land | België |
| Marketingmails van Woo | uitgevinkt |
| Extra plugins (WooPayments, PayPal, MailPoet, Google, TikTok, …) | stap overgeslagen, niets geïnstalleerd |

WooCommerce maakt zelf de pagina's Winkel, Winkelwagen, Afrekenen, Mijn account en een concept voor het
retourbeleid aan.

### 3.3 Naam en adres van de winkelpagina
De pagina "Winkel" is hernoemd naar **Webshop**, met adres `/webshop/` (pagina-ID 4621).

### 3.4 Afschermen
WooCommerce → Instellingen → Site zichtbaarheid → **Binnenkort beschikbaar** met
**Alleen op winkelpagina's toepassen**. De gewone site blijft zichtbaar; Webshop, Winkelwagen, Afrekenen en
Algemene voorwaarden tonen een "binnenkort"-bericht aan wie niet ingelogd is. De privélink staat uit.

**Probleem:** de knop "Wijzigingen opslaan" op die pagina bewaarde de keuze niet; na opslaan stond de winkel
telkens weer op Live. Oorzaak onbekend. Opgelost door de opties rechtstreeks te zetten via de REST-API van
WooCommerce (`/wc-admin/options`): `woocommerce_coming_soon = yes`, `woocommerce_store_pages_only = yes`.
Controleer na elke wijziging met een niet-ingelogde browser of de afscherming echt aanstaat.

### 3.5 Thema geschikt maken
Zonder aanpassing toonde de productpagina alleen titel en korte tekst, onder de kop "Archieven": geen prijs,
geen foto, geen bestelknop. Het thema had geen WooCommerce-ondersteuning. Wijzigingen:

**v2.10**
- `functions.php`: `add_theme_support( 'woocommerce' )` in `es_setup()`.
- `functions.php`: blok "Webshop (WooCommerce)" onderaan: eigen titelbalk en inhoudsbreedte rond de
  WooCommerce-sjablonen, geen zijbalk (`es_woo_hooks`, `es_woo_wrapper_start`, `es_woo_wrapper_end`).
  Een apart bestand `woocommerce.php` is daardoor niet nodig, wat goed uitkomt omdat de thema-editor geen
  nieuwe bestanden kan maken.
- `functions.php`: "Webshop" in het vaste menu (`es_fallback_menu`).
- `footer.php`: link "Webshop" in de lijst Pagina's.
- `style.css`: marges voor productpagina, winkelwagen en afrekenen.

**v2.11**
- `style.css`: hamburgermenu vanaf 880 px in plaats van 760 px. Met zes menuknoppen heeft het menu ongeveer
  853 px nodig; tussen 760 en 860 px brak het over twee regels.
- `style.css`: webshopknoppen in het blauw van de huisstijl met ronde hoeken, prijzen in donkerblauw.

**v2.12**
- `functions.php`: rij categorieknoppen boven de productlijst (`es_woo_categorie_knoppen`): "Alle producten"
  en één knop per categorie met producten; de actieve categorie is ingekleurd. Een categoriepagina heeft het
  adres `/product-categorie/<naam>/`.
- `style.css`: opmaak van die knoppen (`.es-woo-cats`).

**v2.13** (17 dec 2026)
- `functions.php`: elke ingelogde gebruiker ziet de afgeschermde winkel en kan bestellen
  (`es_woo_ingelogd_ziet_winkel` op het filter `woocommerce_coming_soon_exclude`). Aanleiding: WooCommerce laat
  bij "Binnenkort beschikbaar" alleen gebruikers door met het recht `manage_woocommerce` (beheerder,
  winkelbeheerder); de rol Klant (`bea`) en de klanten van Mijn Elektro kregen het "binnenkort"-bericht.
  Nagelezen in `woocommerce/src/Internal/ComingSoon/ComingSoonRequestHandler.php` (WooCommerce 11.3.2).
  De rechten van de rollen zijn niet gewijzigd: bestellen vraagt geen bijzondere rechten, producten en
  bestellingen beheren blijft voor de beheerder.

De drie bestanden in `wordpress-thema/elektro-selders/` zijn byte voor byte gelijk aan wat op de site staat
(SHA-256 vergeleken op 16 dec 2026).

### 3.6 Algemene instellingen
- Verkopen alleen naar België (WooCommerce → Instellingen → Algemeen → Verkooplocaties).
- Btw aan; prijzen ingevoerd inclusief btw; tonen inclusief btw; tarief BE 21 % "Btw 21%".
- Beoordelingen uit (Instellingen → Producten).

### 3.7 Verzending
Zone **België** met twee methodes: "Verzending in België" (vast tarief) en "Afhalen in Achel" (gratis).

**Let op:** verzendkosten voert WooCommerce altijd **exclusief** btw in, ook als de productprijzen inclusief
zijn. € 6,95 ingevuld gaf € 8,41 bij het afrekenen. Voor € 6,95 inclusief staat er nu 5,7438 (6,95 / 1,21).

### 3.8 Betaling
Alleen **Overschrijving** staat aan. Er is geen rekeningnummer ingevuld; de tekst zegt dat het een testwebshop
is en dat er niets betaald hoeft te worden. Bij een echte klant vult de klant zelf zijn rekeninggegevens in.

### 3.9 Producten
Aangemaakt via de REST-API van WooCommerce (`/wc/v3/products`), niet met de hand.

| Art.nr. | Product | Prijs incl. btw |
|---|---|---|
| ES-VL-001 | Ledlamp E27 9 W warmwit | € 4,95 |
| ES-VL-002 | Ledlamp GU10 5 W warmwit | € 3,95 |
| ES-VL-003 | Inbouwspot led rond wit 6 W | € 12,50 |
| ES-VL-004 | Buitenwandlamp led zwart IP44 | € 34,90 |
| ES-SM-001 | Schakelaar enkelpolig inbouw | € 6,90 |
| ES-SM-002 | Stopcontact met randaarde inbouw | € 7,50 |
| ES-SM-003 | Afdekplaat enkelvoudig — wit / crème / antraciet | € 3,20 / 3,20 / 4,80 |
| ES-SM-004 | Leddimmer inbouw 5-150 W | € 39,00 |
| ES-KD-001 | Installatiekabel XVB 3G2,5 — 10 / 25 / 50 / 100 m | € 19,90 / 44,90 / 84,90 / 159,00 |
| ES-KD-002 | Installatiedraad VOB 2,5 mm² blauw 100 m | € 42,00 |
| ES-KD-003 | Verlengsnoer 5 m 3G1,5 | € 11,90 |
| ES-KD-004 | Stekkerdoos 4-voudig met schakelaar | € 12,90 |
| ES-VK-001 | Automaat 2P 16 A | € 9,80 |
| ES-VK-002 | Automaat 2P 20 A | € 9,80 |
| ES-VK-003 | Differentieelschakelaar 2P 40 A 300 mA | € 49,00 |
| ES-VK-004 | Verdeelkast 2 rijen 36 modules | € 89,00 |
| ES-VC-001 | Rookmelder optisch 10 jaar | € 24,90 |
| ES-VC-002 | Draadloze deurbel met ontvanger | € 29,90 |
| ES-VC-003 | Bewegingsmelder opbouw 180° IP44 — wit / zwart | € 22,90 / 24,90 |
| ES-VC-004 | Slimme stekker wifi met energiemeting | € 16,90 |

Categorieën: Verlichting (VL), Schakelmateriaal (SM), Kabel en draad (KD), Verdeelkast (VK), Veiligheid en
comfort (VC). Geen merknamen. Prijzen en technische gegevens zijn verzonnen.

Een product met varianten is van het type "variabel": één eigenschap (Kleur of Lengte) met "gebruikt voor
variaties", en per waarde een variatie met eigen prijs en artikelnummer.

### 3.10 Afbeeldingen
Twintig eigen tekeningen in de kleuren van de huisstijl, één per product. Geen foto's van fabrikanten of andere
webshops: die zijn beschermd. De tekeningen zijn in de browser als SVG getekend, naar PNG omgezet (canvas) en via
de REST-API in de mediabibliotheek gezet (`/wp/v2/media`), met alt-tekst "<productnaam> (illustratie)".
Bestandsnamen: `es-vl-001-ledlamp-e27-9-w-warmwit.png` enzovoort. Bij een echte klant komen er foto's van de klant.

### 3.11 Wettelijke pagina's
| Pagina | Adres | Opmerking |
|---|---|---|
| Algemene voorwaarden | `/algemene-voorwaarden/` | gekoppeld aan het afrekenen; zit mee achter de afscherming |
| Retourneren en terugbetaling | `/retourneren-en-terugbetaling/` | concept van WooCommerce vervangen |
| Privacy | `/privacy/` | bestond niet; footer en afrekenen linkten naar een foutpagina |

Alle drie zijn voorbeeldtekst met fictieve gegevens en **niet juridisch nagekeken**. De alinea over cookies in
de privacytekst is algemeen en moet nog afgestemd worden op wat de site echt gebruikt.

### 3.12 Testbestelling
Bestelling 4656: 2 × Ledlamp E27 (€ 9,90) + verzending (€ 6,95) = € 16,85, waarvan € 2,93 btw, op naam
"Jan Testklant, Teststraat 1, 3930 Achel", betaalwijze overschrijving. De pagina "Bestelling ontvangen"
verscheen correct. Niet nagekeken: of de bevestigingsmails zijn aangekomen.

## 4. Getest

- Webshop-overzicht, productpagina, winkelwagen, afrekenen en bevestiging: in de huisstijl.
- Menu op 1280 px (volledig), 820 px en 375 px (hamburger).
- Variant kiezen bij de installatiekabel: prijs past zich aan, bestelknop wordt actief.
- Categorieknoppen: op `/webshop/` is "Alle producten" actief; `/product-categorie/kabel-en-draad/` toont 4 producten.
- Afscherming: zonder login tonen `/webshop/` en `/winkelwagen/` het "binnenkort"-bericht; Home en Diensten niet.

## 5. Open punten

| Punt | Status |
|---|---|
| Bij afrekenen stond het land voor het ingelogde account op Verenigde Staten | niet getest voor een nieuwe bezoeker |
| Knoppen "Doorgaan naar afrekenen" en "Bestelling plaatsen" in huisstijl | stijlregel staat erin, niet nagekeken |
| Bevestigingsmails van de testbestelling | niet nagekeken |
| "Mijn account" van WooCommerce naast de klantenzone "Mijn Elektro" | keuze nog te maken |
| Het "binnenkort"-bericht is standaardtekst van WooCommerce | aan te passen |
| Bestellen als gebruiker `bea` (rol Klant) en als klant van Mijn Elektro | door David te testen; niet getest door Claude |
| Privacytekst: alinea over cookies | af te stemmen op de site |
| Betaalprovider (Mollie) in testmodus | niet gedaan |
| Yoast SEO staat gedeactiveerd | zo gelaten |

## 6. Afbouw na de test

- Het plan Premium is op 16 dec 2026 verlengd. Het mag verder verlengd worden (beslist door David op 16 dec 2026);
  opzeggen gebeurt pas als de test en de demo afgerond zijn.
- WooCommerce deactiveren en verwijderen haalt de shop weg; de producten en bestellingen blijven in de database
  tot ze apart gewist worden.
- De regels in het thema hinderen niet als WooCommerce uit staat (`es_woo_hooks` doet dan niets), maar de
  menuknop "Webshop" moet dan weer uit `es_fallback_menu` en `footer.php`.
