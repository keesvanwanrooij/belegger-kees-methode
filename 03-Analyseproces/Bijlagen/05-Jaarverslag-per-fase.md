# Het jaarverslag per fase

Een jaarverslag telt al snel honderd tot vierhonderd pagina's. Ik lees het niet in één keer van voor naar achter, want dan ben ik aan het eind vergeten wat er aan het begin stond. Elk onderdeel heeft bij mij een vaste plek in de analyse, zodat ik het lees op het moment dat ik er iets mee kan. Zo weet ik ook zeker dat ik niets oversla.

Deze pagina gaat over de 10-K en de 20-F, de jaarverslagen die beursgenoteerde bedrijven bij de Amerikaanse toezichthouder SEC inleveren. Een 10-K is voor Amerikaanse bedrijven en een 20-F voor buitenlandse. Onderaan staat waar je hetzelfde vindt in een verslag uit Hongkong of Europa en in een prospectus.

## Zo gebruik ik deze pagina

In fase 3.0 zet ik elk onderdeel met de pagina op het tabblad leeswijzer van mijn [werkboek](../../05-Resources/Templates/README.md). Daarna noemt elke [prompt](../../05-Resources/AI-Prompts/prompts-library.md) de items die bij die fase horen, en vink ik ze af. De nummers in de kolom Fase zijn die van de prompts: 2.0 tot en met 2.9 is de [snelle analyse](../02-Snel-Analyseren.md) en 3.0 tot en met 3.11 de [uitgebreide analyse](../03-Uitgebreid-Analyseren.md).

- **Lezen** betekent dat ik het hele onderdeel lees. Alleen bij de risico's lees ik wat nieuw is, wat veranderde en wat echt bij dit bedrijf hoort.
- **Scannen** betekent dat ik een paar vaste punten opzoek.
- **Afvinken** is voor onderdelen die bijna altijd leeg zijn. Staat er toch iets, dan is dat juist een reden om het te lezen.

Verwijst een item naar een andere plek, dan lees ik die plek. In een 10-K gebeurt dat vooral bij item 3 en bij item 10 tot en met 14, want die verwijzen meestal naar een toelichting of naar de proxy statement. Dat is het document waarmee een Amerikaans bedrijf zijn aandeelhouders laat stemmen.

## Waar een reden om te stoppen staat

In de snelle analyse kijk ik eerst op deze tien plekken. Bij twee verslagen die ik liet natellen ging het om ongeveer tien en vijftien pagina's.

| Plek | 10-K | 20-F | Wat ik zoek | Prompt |
| --- | --- | --- | --- | --- |
| Vinkjes en soorten aandelen | Voorblad | Voorblad | Gecorrigeerde cijfers, of aandelen met veel meer stemrecht | 2.0 |
| Gebeurtenissen na de balansdatum | Laatste toelichtingen, nieuwste 10-Q | 8.B en de laatste toelichting | Een overname, lening of grote inkoop die de cijfers verandert | 2.0 |
| Oordeel van de accountant | 8 | 18 | Een voorbehoud, of twijfel of het bedrijf kan blijven bestaan | 2.1 |
| Interne controle en een nieuwe accountant | 9A, en onder de verklaring in 8 | 15, 16F | Een ernstige zwakte, of een wissel vlak voor het verslag | 2.1 |
| Groei door overnames | 7 en de toelichting over overnames | 5.A en dezelfde toelichting | Groei die verdwijnt als je de overnames eraf haalt | 2.0, 2.1 |
| Schuld en geld binnen de groep | 7, liquiditeit | 5.B, en 3 bij een Chinees bedrijf | Leningen die snel aflopen, of cash die niet bij de aandeelhouder kan komen | 2.2 |
| Grootste klanten | Toelichting over segmenten of omzet, en anders onder concentration of credit risk | Dezelfde toelichtingen, en 3.D | Eén klant of platform met een groot deel van de omzet | 2.2 |
| Zaken met eigenaren | 13, via de proxy statement | 7.B | Een eigenaar die verdient aan het bedrijf, buiten zijn aandelen om | 2.7 |
| Koppen van de risico's | 1A | 3.D, samenvatting | Eén wet, vergunning of persoon waar alles aan hangt | 2.8 |
| Rechtszaken | 3 en de toelichting over claims | 8.A en dezelfde toelichting | Een claim die veel groter is dan wat het bedrijf opzij heeft gezet | 2.8 |

## De 10-K, item voor item

| Item | Wat erin staat | Wat ik eruit haal | Hoe | Fase |
| --- | --- | --- | --- | --- |
| Voorblad | Beurs, boekjaar en het aantal aandelen per soort | Het aantal aandelen voor de marktwaarde | Scannen | 2.0, 3.10 |
| Forward-looking statements | De vaste tekst over verwachtingen | Welke oorzaken van een tegenvaller er nieuw bij staan | Scannen | 3.8 |
| 1. Business | Het bedrijf in eigen woorden | Strategie, producten, klanten, verkoop en personeel | Lezen | 2.2, 3.4 |
| | | Concurrentie, onderzoek, merken en patenten | Lezen | 2.3, 3.5 |
| | | De indeling in segmenten en het seizoen | Scannen | 3.1 |
| | | Bestuurders, overnames en hoeveel personeel er vertrekt | Scannen | 2.0, 3.7 |
| | | Regelgeving en duurzaamheid | Scannen | 2.2, 3.8 |
| | | Waar het bedrijf zijn stukken publiceert | Scannen | 3.0 |
| 1A. Risk Factors | Alle risico's die het bedrijf zelf meldt | In de snelle analyse de koppen, later alles wat nieuw is of veranderde | Lezen | 2.8, 3.3, 3.8 |
| 1B. Unresolved Staff Comments | Vragen van de SEC die nog openstaan | Bijna altijd leeg | Afvinken | 3.0 |
| 1C. Cybersecurity | Hoe het bedrijf zich beveiligt | Of er een inbraak was, en wie verantwoordelijk is | Scannen | 3.8 |
| 2. Properties | Kantoren, fabrieken en winkels | Of er ruimte is voor de groei in mijn forecast | Scannen | 3.4 |
| 3. Legal Proceedings | Rechtszaken | Het bedrag en de volgende datum. Dit item verwijst meestal naar een toelichting | Lezen | 2.8, 3.8 |
| 4. Mine Safety Disclosures | Veiligheid in mijnen | Alleen voor mijnbouwbedrijven | Afvinken | 3.0 |
| 5. Market for Common Equity | Dividend en de inkoop van het laatste kwartaal | Het dividend, en tegen welke prijs er het laatst is ingekocht. De inkoop per jaar staat in de toelichting over eigen vermogen | Lezen | 2.7, 3.7 |
| 6. Reserved | Tegenwoordig leeg | In oudere verslagen staat hier een tabel met vijf jaar cijfers | Scannen | 3.1 |
| 7. MD&A | De uitleg van het bestuur bij de cijfers | Waardoor de omzet en de kosten veranderden | Lezen | 2.1, 3.1 |
| | | De maatstaven en de resultaten per segment | Lezen | 2.1, 3.4 |
| | | Aangepaste cijfers en bijzondere posten. Ontbreken de aangepaste cijfers, dan staan ze in het persbericht of achter in de proxy statement | Lezen | 2.4, 3.6 |
| | | Liquiditeit, schuld, investeringen en verplichtingen | Lezen | 2.2, 3.4, 3.6 |
| | | Schattingen en belasting | Lezen | 3.6 |
| | | Wat het bestuur zelf ziet aankomen | Lezen | 3.3, 3.9 |
| 7A. Market Risk | Gevoeligheid voor rente en valuta | Wat een andere wisselkoers met de winst doet | Scannen | 3.8 |
| 8. Financial Statements | De jaarrekening, de toelichtingen en de verklaring van de accountant | Alle cijfers, en daarna elke toelichting | Lezen | 2.1, 3.1, 3.6, 3.10 |
| 9. Changes in and Disagreements with Accountants | Onenigheid met de accountant | Bijna altijd leeg, en anders belangrijk. Of er is gewisseld zie ik in 8, onder de verklaring | Scannen | 2.1, 3.6 |
| 9A. Controls and Procedures | De interne controle | Of het bestuur en de accountant die goedkeuren | Scannen | 2.1, 3.6 |
| 9B. Other Information | Vaste verkoopplannen van bestuurders | Wie zijn aandelen gaat verkopen | Scannen | 3.7 |
| 9C. Foreign Jurisdictions | Landen waar de accountant niet gecontroleerd kan worden | Bijna altijd leeg | Afvinken | 3.0 |
| 10. Directors and Corporate Governance | Bestuur en toezicht, via de proxy statement | Wie er toezicht houdt en wie echt onafhankelijk is | Lezen | 3.7 |
| 11. Executive Compensation | Beloning, via de proxy statement | De doelen achter de bonus | Lezen | 2.7, 3.7 |
| 12. Security Ownership | Grote aandeelhouders, via de proxy statement | Wie de macht heeft, en hoeveel aandelen erbij kunnen komen | Lezen | 2.0, 3.7 |
| 13. Related Transactions | Zaken met eigenaren en bestuurders, via de proxy statement | Wie er buiten zijn aandelen om aan het bedrijf verdient | Lezen | 2.7, 3.7 |
| 14. Principal Accountant Fees | Wat de accountant verdient, via de proxy statement | Hoeveel daarvan met ander werk | Scannen | 3.6 |
| 15. Exhibits and Schedules | De lijst met bijlagen | Leningen en contracten om op te halen, de tabel met voorzieningen, en de statuten met het stemrecht per soort aandeel | Scannen | 3.0, 3.6, 3.7 |
| 16. Form 10-K Summary | Een samenvatting die mag maar niet hoeft | Bijna altijd leeg | Afvinken | 3.0 |

## De 20-F, item voor item

| Item | Wat erin staat | Wat ik eruit haal | Hoe | Fase |
| --- | --- | --- | --- | --- |
| Voorblad en inleiding | Aandelen, ADS, IFRS of US GAAP en de definities van eigen maatstaven | Het aantal aandelen aan het eind van het jaar. Kijk ook wat er daarna is ingekocht | Lezen | 2.0, 2.1, 3.10 |
| Forward-looking statements | De vaste tekst over verwachtingen | Welke oorzaken van een tegenvaller er nieuw bij staan | Scannen | 3.8 |
| 1 en 2 | Gegevens bij een nieuwe aanbieding | Leeg in een jaarverslag | Afvinken | 3.0 |
| 3, begin | Bij Chinese bedrijven: de structuur, geld binnen de groep en vergunningen | Hoeveel cash het genoteerde bedrijf echt kan gebruiken | Lezen | 2.2, 3.6, 3.8 |
| 3.A | Tegenwoordig vaak leeg | In oudere verslagen staat hier een tabel met vijf jaar cijfers | Scannen | 3.1 |
| 3.B en 3.C | Kapitaal en reden van een aanbieding | Leeg in een jaarverslag | Afvinken | 3.0 |
| 3.D | Alle risico's die het bedrijf zelf meldt | Eerst de samenvatting, later alles wat nieuw is of veranderde | Lezen | 2.8, 3.3, 3.8 |
| 4.A | De geschiedenis van het bedrijf | Data voor mijn keerpunten | Scannen | 3.1 |
| 4.B | Het bedrijf in eigen woorden | Producten, klanten, verkoop en leveranciers | Lezen | 2.2, 3.4 |
| | | De markt, de concurrentie en de technologie | Lezen | 2.3, 3.5 |
| | | De indeling in segmenten en het seizoen | Scannen | 3.1 |
| | | Regelgeving, duurzaamheid, verzekering, data en rechtszaken | Scannen | 2.2, 3.8 |
| 4.C | De structuur van de groep | Welke dochter het geld verdient en van wie die is | Scannen | 3.6 |
| 4.D | Gebouwen, fabrieken en winkels | Of er ruimte is voor de groei in mijn forecast | Scannen | 3.4 |
| 4A | Vragen van de SEC die nog openstaan | Bijna altijd leeg | Afvinken | 3.0 |
| 5.A | De uitleg van het bestuur bij de cijfers | Waardoor de omzet en de kosten veranderden, en de maatstaven | Lezen | 2.1, 3.1, 3.4 |
| | | Aangepaste cijfers en belasting | Lezen | 2.4, 3.6 |
| | | Wat het bestuur per omzet- en kostenregel verwacht | Lezen | 3.3, 3.9 |
| 5.B | Liquiditeit, schuld en investeringen | Waar de cash staat, wanneer leningen aflopen, hoeveel er wordt geïnvesteerd en wat al is beloofd | Lezen | 2.2, 3.4, 3.6 |
| 5.C | Onderzoek en patenten | Uitgaven aan onderzoek naast die van concurrenten | Scannen | 3.5 |
| 5.D | Trends | Meestal één vaste zin of een verwijzing naar 5.A | Scannen | 3.9 |
| 5.E | Schattingen in de jaarrekening | Welke schatting de winst het meest kan veranderen. Onder IFRS staat dit vaak alleen in de toelichtingen | Lezen | 3.6 |
| 6.A | Bestuurders en hun achtergrond | Wie het bedrijf leidt en sinds wanneer | Lezen | 2.0, 3.7 |
| 6.B | Beloning | De doelen achter de bonus en het aantal opties | Lezen | 2.7, 3.7 |
| 6.C | De raad en zijn commissies | Wie de CEO kan tegenspreken | Lezen | 3.7 |
| 6.D | Personeel | Omzet per medewerker, en hoeveel personeel er vertrekt | Scannen | 3.4, 3.7 |
| 6.E | Aandelen van het bestuur | Hoeveel eigen geld erin zit | Lezen | 2.0, 3.7 |
| 6.F | Beloning die is teruggevorderd | Bijna altijd leeg | Afvinken | 3.0 |
| 7.A | Grote aandeelhouders | Wie de macht heeft | Lezen | 2.0, 3.7 |
| 7.B | Zaken met eigenaren en bestuurders | Wie er buiten zijn aandelen om aan het bedrijf verdient | Lezen | 2.7, 3.7 |
| 7.C | Belangen van adviseurs | Leeg in een jaarverslag | Afvinken | 3.0 |
| 8.A | Rechtszaken en dividendbeleid | Het bedrag van een claim, en wat het bedrijf over dividend belooft | Lezen | 2.7, 2.8, 3.7, 3.8 |
| 8.B | Wat er na het boekjaar gebeurde | Nieuwe leningen, overnames of inkoop | Lezen | 2.0 |
| 9.A en 9.C | De beurs waar het aandeel staat | Welk aandeel ik koop en in welke valuta | Scannen | 2.0 |
| 9.B, 9.D, 9.E en 9.F | Gegevens bij een aanbieding | Leeg in een jaarverslag | Afvinken | 3.0 |
| 10.A | Aandelenkapitaal | Meestal leeg | Afvinken | 3.0 |
| 10.B | Statuten | Stemrecht en bescherming tegen een overname | Scannen | 3.7 |
| 10.C | Grote contracten | Betalingen die nog komen | Scannen | 3.6 |
| 10.D | Regels voor geldverkeer in het land waar het bedrijf is opgericht | Vaak één zin, want bij Chinese bedrijven is dat meestal de Kaaimaneilanden. Of cash China uit mag staat in 3, begin, en in 4.B | Scannen | 3.6 |
| 10.E | Belasting voor de aandeelhouder | Hoeveel dividendbelasting ik betaal | Scannen | 3.9 |
| 10.F, 10.G, 10.I en 10.J | Vaste onderdelen | Meestal leeg. Noemt 10.J een tweede jaarverslag, dan haal ik dat op | Afvinken | 3.0 |
| 10.H | Waar de stukken te vinden zijn | Welke documenten er bestaan | Scannen | 3.0 |
| 11 | Gevoeligheid voor rente en valuta | Wat een andere wisselkoers met de winst doet | Scannen | 3.8 |
| 12.A, 12.B en 12.C | Andere effecten dan aandelen | Meestal leeg | Afvinken | 3.0 |
| 12.D | De kosten van een ADS | Wat de bewaarbank per jaar rekent | Scannen | 2.0 |
| 13 | Achterstand op schuld of dividend | Bijna altijd leeg, en anders ernstig | Afvinken | 3.0 |
| 14 | Gewijzigde rechten en de opbrengst van de beursgang | Waar dat geld echt heen ging | Lezen | 3.7 |
| 15 | De interne controle | Of het bestuur en de accountant die goedkeuren | Scannen | 2.1, 3.6 |
| 16, 16D, 16H en 16I | Vaste onderdelen | Bijna altijd leeg | Afvinken | 3.0 |
| 16A, 16B, 16G en 16J | Toezicht, gedragscode en regels voor handel door bestuurders | Waar het bedrijf afwijkt van de gewone regels | Scannen | 3.7 |
| 16C | De accountant | Wat die verdient, en hoeveel daarvan met ander werk | Scannen | 3.6 |
| 16F | De accountant | Of er is gewisseld | Scannen | 2.1, 3.6 |
| 16E | Inkoop van eigen aandelen | Aantal en prijs. Leg dit naast het kasstroomoverzicht | Lezen | 2.7, 3.7 |
| 16K | Cyberveiligheid | Of er een inbraak was | Scannen | 3.8 |
| 17 | De jaarrekening met minder toelichtingen | Bijna altijd leeg, met een verwijzing naar 18 | Afvinken | 3.0 |
| 18 | De jaarrekening, de toelichtingen en de verklaring van de accountant | Alle cijfers, en daarna elke toelichting | Lezen | 2.1, 3.1, 3.6, 3.10 |
| 19 | De lijst met bijlagen | Leningen en contracten om op te halen | Scannen | 3.0 |

## De toelichtingen bij de jaarrekening

De toelichtingen (notes) staan in item 8 van een 10-K en in item 18 van een 20-F, en in elk ander jaarverslag achter de jaarrekening. Ik lees ze allemaal. De meeste horen bij 3.6, maar een deel heb ik eerder nodig.

| Onderwerp | Waar ik op let | Fase |
| --- | --- | --- |
| Gebeurtenissen na de balansdatum | Verandert de cash, de schuld of het aantal aandelen? | 2.0 |
| Herziene cijfers en nieuwe regels | Welke versie van de oude jaren hoort in mijn tabel van tien jaar? | 3.1 |
| Tabel met vijf jaar en ongecontroleerde cijfers | Een snelle controle op mijn eigen reeks | 3.1 |
| Omzet | Wanneer wordt omzet geboekt, en verschuift dat naar voren? | 2.1, 3.4 |
| Segmenten, landen en grote klanten | Waar zit de winst, en hoe afhankelijk is het bedrijf van één klant? | 2.1, 2.2, 3.4, 3.5 |
| Kosten per soort en personeel | Welke kosten zijn vast en welke groeien mee? | 3.4 |
| Verklaring van de accountant | Wat was het moeilijkst te controleren, en is dat nieuw? | 2.1, 3.6 |
| Grondslagen en schattingen | Welke schatting kan de winst het meest veranderen? | 3.6 |
| Vooruitbetaalde omzet | Groeit die langzamer dan de omzet, dan is dat een vroeg signaal | 3.6 |
| Andere inkomsten, subsidies en rente | Welk deel van de winst komt niet van klanten? | 2.4, 3.6 |
| Eenmalige posten | Welke komen elk jaar terug? | 2.4, 3.6 |
| Belasting | Hoe lang duurt een laag tarief nog? | 3.6 |
| Cash en geblokkeerde cash | Waar staat het geld, en wie mag eraan komen? | 2.2, 3.6 |
| Debiteuren en voorraden | Lopen ze harder op dan de omzet? | 3.6 |
| Vaste activa | Is er meer geïnvesteerd dan afgeschreven? | 3.6 |
| Leases | Hoeveel huur ligt vast in een slecht jaar? | 2.1, 3.6 |
| Goodwill, merken en software | Welk onderdeel heeft geen ruimte meer boven de boekwaarde? | 3.6 |
| Belangen in andere bedrijven | Wat zijn ze waard, en tel ik ze één keer mee? | 2.4, 3.6 |
| Crediteuren en geld van anderen | Wordt er geleend via leveranciers? | 3.6 |
| Schuld en leningen | Welk deel loopt binnen twee jaar af, en onder welke voorwaarden? | 2.2, 3.6 |
| Pensioenen | Is er een tekort? | 3.6 |
| Verplichtingen en garanties | Wat is beloofd en staat niet op de balans? | 3.6 |
| Dochterbedrijven en de moeder apart | Kan het bedrijf dat ik koop zelf dividend en rente betalen? | 3.6 |
| Eigen vermogen, inkoop en dividend | Tegen welke gemiddelde koers is er ingekocht? | 2.7, 3.7 |
| Aandelenbeloning | Hoeveel aandelen komen er elk jaar bij? | 2.1, 2.7, 3.7 |
| Winst per aandeel | Het verwaterde aantal aandelen, en wat nog buiten de telling valt | 2.1, 3.7, 3.10 |
| Overnames en minderheidsbelangen | Hoeveel omzet kwam er door overnames bij? | 2.1, 3.7 |
| Verbonden partijen en beloning van bestuurders | Welke afspraken zijn er met eigenaren, en tot wanneer? | 2.7, 3.7 |
| Voorzieningen, rechtszaken en claims | Is de claim veel groter dan de voorziening? | 2.8, 3.8 |
| Financiële risico's | Wat doen valuta en rente met de winst? Onder IFRS staat hier bij liquidity risk ook wanneer alle schulden aflopen | 3.6, 3.8 |

## Waar een verslag zichzelf tegenspreekt

Een jaarverslag is geschreven door veel mensen, en soms zegt de ene plek iets anders dan de andere. AI vond in vier jaarverslagen elf van zulke plekken. Daarom lees ik deze onderdelen altijd samen:

| Lees | Samen met |
| --- | --- |
| Inkoop van aandelen (5 of 16E) | Het kasstroomoverzicht en de toelichting over eigen vermogen |
| Rechtszaken (3 of 8.A) | De toelichting over claims |
| Gebeurtenissen na het boekjaar (8.B) | De laatste toelichting |
| Verplichtingen (7 of 5.B) | De toelichting over verplichtingen |
| Beloning (11 of 6.B) | De toelichting over aandelenbeloning |
| Grote aandeelhouders (12 of 7.A) | De risico's en de statuten |
| Zaken met eigenaren (13 of 7.B) | De toelichting over verbonden partijen, en het stuk over leveranciers |
| Grote contracten (15 of 10.C) | Het contract zelf |

## Een verslag uit Hongkong of Europa, en het prospectus

Buiten de Verenigde Staten zijn er geen vaste nummers. Bijna alles staat er wel, alleen op een andere plek. Zit er een voorblad van de beurs van Hongkong op een 20-F, dan gebruik ik de tabel van de 20-F. Bestaat een item niet in een verslag, dan zet ik n.v.t. in de leeswijzer.

| Fase | Hongkong | Europa | Prospectus |
| --- | --- | --- | --- |
| 2.0 | Corporate Information, Interests of Directors, Substantial Shareholders | Kerncijfers, Corporate governance (namen), Het aandeel | |
| 2.1 | Financial Review, Consolidated Statements, Auditor's Report, Internal Control, Definitions | Geconsolideerde jaarrekening, Financiële resultaten, Controleverklaring, Bestuurdersverklaring, Begrippenlijst | |
| 2.2 | Business Review, Major Customers and Suppliers, Financial Review (liquiditeit) | Strategie en waardecreatie | Summary |
| 2.3 | Industry Overview | Markt | Industry Overview |
| 2.4 | Financial Review | Alternatieve prestatiemaatstaven | |
| 2.7 | Purchase of Listed Securities, Final Dividend, Connected Transactions | Bezoldigingsverslag (bonusdoelen), Het aandeel (inkoop en dividend) | |
| 2.8 | Principal Risks, Legal Proceedings | Risicomanagement (overzicht) | Risk Factors (koppen) |
| 3.0 | Inhoudsopgave | Inhoudsopgave of verwijzingstabel | Definitions, Glossary, Expected Timetable, Corporate Information, Structure of the Global Offering |
| 3.1 | Five-year Financial Summary, Financial Review | Meerjarenoverzicht, Financiële resultaten | Financial Information (resultaat), rapport van de accountant |
| 3.2 | | | Parties Involved: de banken bij de beursgang |
| 3.4 | Business Review, Major Customers and Suppliers, Employees | Strategie en waardecreatie, Eigen personeel in het duurzaamheidsverslag | Business: producten, verkoop, prijzen, productie, voorraad, leveranciers, klanten en personeel |
| 3.5 | Industry Overview, Business Review (onderzoek en merken) | Markt, Strategie en waardecreatie (onderzoek en merken) | Industry Overview, Business: onderzoek en merken |
| 3.6 | Financial Review (liquiditeit), Bank Borrowings, Equity-linked Agreements, Auditor's Report, Auditor's Remuneration, Internal Control, Continuing Disclosure Obligations | Controleverklaring, Toelichtingen, Enkelvoudige jaarrekening, Dochterondernemingen, Verklaring omtrent risicobeheersing | Financial Information (liquiditeit en schuld), Valuation Report |
| 3.7 | Chairman's Statement, Directors and Senior Management, Report of the Directors, Corporate Governance Report | Bericht van de CEO, Corporate governance, Verslag van de raad van commissarissen, Bezoldigingsverslag, Het aandeel, Overige gegevens, agenda van de algemene vergadering | History, Connected Transactions, Directors, Controlling Shareholders, Share Capital, Cornerstone Investors, Future Plans and Use of Proceeds, Waivers, Underwriting |
| 3.8 | Principal Risks, Legal Proceedings, Compliance with Laws, Risk Management Report, ESG Report | Risicomanagement, Duurzaamheidsverslag | Risk Factors, Regulatory Overview, Business: vergunningen en rechtszaken |
| 3.9 | Future Prospects, Final Dividend (belasting) | Vooruitblik | Taxation |

Een prospectus sla ik nooit over, ook niet als het bedrijf al jaren genoteerd is. Er staan vaak tabellen in die het bedrijf daarna niet meer publiceert, zoals de verkoop per nieuwe vestiging of de grootste leveranciers bij naam. Een Amerikaans prospectus heeft andere hoofdstukken, en die staan per fase op het tabblad leeswijzer.

## Na elk kwartaal: de 10-Q

Een 10-Q is het kwartaalbericht van een Amerikaans bedrijf. Een buitenlands bedrijf publiceert een persbericht of een halfjaarbericht. Bij nieuwe cijfers loop ik deze plekken langs:

| Onderdeel | Wat ik eruit haal | Prompt |
| --- | --- | --- |
| Voorblad | Het nieuwste aantal aandelen | 2.0 |
| Deel I, item 1: jaarrekening met toelichtingen | De cijfers, en nieuwe leningen of claims | 2.1, 3.6 |
| Deel I, item 2: uitleg van het bestuur | Waardoor de omzet en de kosten veranderden, en hoe het staat met cash en schuld | 2.1, 3.1, 3.6 |
| Deel I, item 3 en 4: marktrisico en interne controle | Alleen wat er veranderde | 3.6, 3.8 |
| Deel II, item 1 en 1A: rechtszaken en risico's | Nieuwe zaken en nieuwe risico's | 3.8 |
| Deel II, item 2, 5 en 6: inkoop, overig en bijlagen | Inkoop per maand, en verkoopplannen van bestuurders | 3.7 |
| Deel II, item 3: achterstand op schuld | Bijna altijd leeg, en anders ernstig | 3.6 |
| Deel II, item 4: mijnen | Bijna altijd leeg | 3.0 |

Tussen de kwartalen door meldt een Amerikaans bedrijf grote gebeurtenissen in een 8-K, zoals een nieuwe accountant of een vertrek in het bestuur. Een buitenlands bedrijf doet dat in een 6-K of een beursbericht. Die haal ik op in 3.0 en lees ik in 3.7.

## Hoe deze pagina is gemaakt

De indeling komt uit echte verslagen: twee 10-K's, vijf 20-F's, drie verslagen uit Hongkong, een Europees jaarverslag en twee prospectussen, uit 2022 tot en met 2026. AI heeft ze voor mij gelezen en naast elkaar gelegd. Welke fase bij een onderdeel hoort is mijn eigen keuze. Banken, verzekeraars, vastgoed en biotech hebben extra tabellen die hier nog niet in staan.

De content op Belegger Kees is uitsluitend bedoeld voor educatieve doeleinden en vormt geen persoonlijk beleggingsadvies. Beleggen brengt risico's met zich mee. De waarde van beleggingen kan fluctueren en je kunt je inleg verliezen. Resultaten uit het verleden bieden geen garantie voor de toekomst. Raadpleeg een erkende financieel adviseur voor advies op maat. Belegger Kees is geen geregistreerde beleggingsonderneming bij de AFM.

## Verder lezen

[Analyseproces](../README.md) · [Stap 2: Snel analyseren](../02-Snel-Analyseren.md) · [Stap 3: Uitgebreid analyseren](../03-Uitgebreid-Analyseren.md) · [De prompts](../../05-Resources/AI-Prompts/prompts-library.md) · [Welke cijfers ik uit het jaarverslag haal](../../02-Manifesto/06-DCF-Model.md#62-welke-cijfers-ik-uit-het-jaarverslag-haal)

---

Bijgewerkt: 24 december 2026. Auteur: Kees van Wanrooij, Belegger Kees. Status: Openbare werkversie; ik verbeter deze methode door haar te gebruiken en helder uit te leggen.
