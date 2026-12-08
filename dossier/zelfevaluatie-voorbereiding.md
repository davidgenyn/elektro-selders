# Zelfevaluatie CyFun Basic — voorbereiding

Voorlopige scores op de schaal van de CCB-zelfevaluatietool, ingevuld vanuit dit dossier op 08-12-2026. Over te nemen in de officiële Excel van het CCB zodra die beschikbaar is (cyfun.eu was op 08-12-2026 in onderhoud). Bij verificatie telt alleen de officiële tool.

## De schaal (CCB Conformity Assessment Scheme)

Elke eis krijgt twee scores van 1 tot 5:

| Niveau | Documentatie | Uitvoering |
|---|---|---|
| 1 Initial | geen procesdocumentatie, of niet formeel goedgekeurd | geen standaardproces |
| 2 Repeatable | goedgekeurde documentatie, maar niet herzien in de laatste 2 jaar | proces bestaat, ad hoc en informeel |
| 3 Defined | goedgekeurde documentatie, uitzonderingen gedocumenteerd en goedgekeurd | formeel proces, uitgevoerd, bewijs beschikbaar |
| 4 Managed | idem, en gemeten en herzien | uitzonderingen < 0,5 % van de tijd |
| 5 Optimizing | continu verbeterd | |

Minimum voor Basic: gemiddeld ≥ 2,5, én elke key measure afzonderlijk ≥ 2,5.

Uitgangspunten bij het scoren: beleid 00–05 is op 03-12-2026 goedgekeurd (documentatie 3 waar het beleid de eis dekt); een maatregel met bewijs én test staat op uitvoering 3; een routine die nog niet één keer gelopen heeft staat op 2; niveau 4 pas na meerdere controledagen.

## Scores per eis

KM = key measure. D = documentatie, U = uitvoering.

| Eis | KM | D | U | Gem. | Onderbouwing |
|---|---|---|---|---|---|
| GV.OC-03.1 wettelijke eisen | | 3 | 3 | 3,0 | beleid 00 deel 4; DPA WordPress.com nog te aanvaarden |
| GV.RM-03.1 risicostrategie | | 3 | 3 | 3,0 | beleid 00 deel 5 |
| GV.RR-04.1 authenticatie personeel | | 3 | 2 | 2,5 | MFA op mailbox en website; lokale Windows-accounts zonder MFA |
| GV.PO-01.1 beleid | | 3 | 3 | 3,0 | beleid 00–05 goedgekeurd 03-12-2026 |
| ID.AM-01.1 inventaris hardware | | 3 | 3 | 3,0 | inventaris deel 1 |
| ID.AM-02.1 inventaris software | | 3 | 3 | 3,0 | inventaris deel 2 |
| ID.AM-05.1 prioritering | | 3 | 3 | 3,0 | inventaris deel 4, beleid 00 |
| ID.AM-07.1 gegevens | | 3 | 3 | 3,0 | inventaris deel 3 |
| ID.AM-08.2 patches | KM | 3 | 3 | 3,0 | beleid 03; bewijs Small; routerscan |
| ID.RA-01.1 dreigingen | | 3 | 3 | 3,0 | beleid 00 deel 5 |
| ID.RA-05.1 risicoanalyse | | 3 | 3 | 3,0 | beleid 00 deel 5 |
| ID.IM-03.1 evaluatie na incident | | 3 | 2 | 2,5 | incidentcontactblad; nog nooit uitgevoerd (geen incident) |
| PR.AA-01.1 identiteiten en wachtwoorden | KM | 3 | 3 | 3,0 | toegangsrechten, beleid 01, lockout |
| PR.AA-03.1 wifi | | 3 | 3 | 3,0 | beleid 02; bewijs Small; gasttest; AiProtection |
| PR.AA-03.2 MFA op afstand | KM | 3 | 3 | 3,0 | geen toegang op afstand (scope); MFA mailbox |
| PR.AA-05.1 toegangsrechten beheerd | KM | 3 | 2 | 2,5 | toegangsrechten deel 4; eerste halfjaarlijkse herziening nog niet gedaan |
| PR.AA-05.2 toegang kritieke info | KM | 3 | 3 | 3,0 | toegangsrechten deel 2 |
| PR.AA-05.3 least privilege | KM | 3 | 3 | 3,0 | toegangsrechten deel 3; bewijs Security-log |
| PR.AA-05.4 geen admin dagelijks | KM | 3 | 3 | 3,0 | Small punt 6 |
| PR.AA-06.1 fysieke toegang | | 2 | 2 | 2,0 | advies 5c; geen eigen document; "should" |
| PR.AT-01.1 opleiding | | 3 | 2 | 2,5 | 10 gouden regels aanvaard; phishingtest 2/6; jaarlijkse oefening nog niet gelopen |
| PR.DS-01.9 afvoer | | 3 | 2 | 2,5 | inventaris deel 5; nog nooit toegepast |
| PR.DS-11.1 back-up | KM | 3 | 3 | 3,0 | beleid 04; restore getest 11-11 en 03-12 |
| PR.PS-04.1 logs bijhouden en monitoren | KM | 3 | 2 | **2,5** | routine 4b vastgelegd; eerste controledag nog niet uitgevoerd |
| PR.PS-05.1 web- en mailfilters | | 3 | 3 | 3,0 | bewijs Edge en Gmail |
| PR.IR-01.1 firewall | KM | 3 | 3 | 3,0 | beleid 02; bewijs; poortscan en UPnP-test |
| PR.IR-01.2 segmentatie | KM | 3 | 3 | 3,0 | gastnetwerk; gasttest |
| DE.CM-01.1 firewall grens en endpoint | | 3 | 3 | 3,0 | bewijs; tests |
| DE.CM-01.2 antimalware | KM | 3 | 3 | 3,0 | Defender; EICAR-test; Play Protect smartphone |
| DE.CM-03.1 gebruikersgedrag | | 3 | 3 | 3,0 | Defender, SmartScreen, AiProtection; EDR bewust niet |
| DE.AE-03.1 logging bewaard en nagekeken | KM | 3 | 2 | **2,5** | bewaartermijn vastgelegd; routerlog opgeslagen; Windows-logs niet geback-upt (4c); routine niet gelopen |
| RS.MA-01.1 incidentresponsplan | | 3 | 2 | 2,5 | incidentcontactblad; nooit geoefend |
| RS.CO-02.1 personeel informeren | | 3 | 2 | 2,5 | idem |
| RC.RP-01.1 herstel | | 3 | 3 | 3,0 | beleid 04 deel 3; restore getest |

## Resultaat

| | Documentatie | Uitvoering | Gemiddeld |
|---|---|---|---|
| Alle 34 | 2,97 | 2,71 | **2,84** |
| 13 key measures | 3,00 | 2,77 | **2,88** |
| Laagste key measure | | | 2,5 (PR.PS-04.1, DE.AE-03.1) |

Boven het minimum van 2,5, maar twee key measures staan er precies op. Eén lagere score bij verificatie (bv. uitvoering 1 omdat de routine nog nooit gelopen heeft) zet ze eronder.

## Vóór het invullen van de officiële tool

1. **Eerste controledag uitvoeren en documenteren** (datum, wat nagekeken, wat gevonden): zet PR.PS-04.1 en DE.AE-03.1 op uitvoering 3.
2. **Back-up van de Windows-logs** regelen (bv. maandelijks `wevtutil epl Security` naar Documenten\Logs, mee met File History): sluit open punt 4c.
3. **Automattic DPA** aanvaarden op WordPress.com.
4. Eerste halfjaarlijkse herziening van toegangsrechten en inventaris kan pas in mei 2027; tot dan blijft PR.AA-05.1 op 2,5.

Daarna verwacht: gemiddeld ≈ 2,9, geen key measure onder 3.
