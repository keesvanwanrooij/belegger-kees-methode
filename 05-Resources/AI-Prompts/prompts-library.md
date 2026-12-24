# Promptbibliotheek van de Belegger Kees Methode

Dit zijn de prompts waarmee ik AI inzet in mijn aandelenonderzoek, in de volgorde van mijn [analyseproces](../../03-Analyseproces/README.md). Mijn onderzoek dient één vraag: koop ik dit aandeel, en tegen welke prijs?

## Zo schrijf ik een prompt

Ik schrijf een prompt die duidelijk uitlegt wat er gedaan moet worden. Ook bouwt elke prompt voort op de informatie uit de vorige prompt, waardoor ze achter elkaar gebruikt kunnen worden.

Hierbij is een kortere prompt die nog steeds de belangrijkste informatie bevat beter. Vaak krijg je als je door AI prompts laat schrijven lange verhalen die alles dichttimmeren. Maar juist ruimte open laten zorgt er in mijn ervaring voor dat de resultaten beter worden.

## Zo gebruik ik ze

1. Ik zet de projectinstructie hieronder in het gesprek, of plak hem boven de eerste prompt.
2. Ik kopieer de prompt. De naam van het bedrijf vul ik alleen in waar een gesprek begint: 2.0, 3.0, 3.10, 7.1 en 7.2.
3. Het antwoord komt in mijn eigen document. Dat is `analyse.md` in de map van het bedrijf, met de snelle analyse, de uitgebreide analyse en de bronnenlijst in één bestand. Elk antwoord krijgt daarin een hoofdstuk met dezelfde naam als de kop. Een agent werkt dat document en het werkboek na elke stap zelf bij, want dat staat in de projectinstructie. Zie ik in de bron iets anders dan het model schreef, dan verbeter ik het daar meteen.
4. Moet ik drie keer hetzelfde verbeteren, dan pas ik de prompt aan.

Ik gebruik één model per taak en controleer daarna zelf. Drie modellen naast elkaar leverden mij vooral meer tekst en meer fouten op. De zes cijfers die mijn waardering dragen controleer ik altijd bij de bron: omzet, winst, vrije kasstroom, koers, aantal aandelen en nettoschuld. Wat AI voor mij doet staat in [hoofdstuk 10](../../02-Manifesto/10-AI-Werkwijze.md), en het oordeel is van mij.

## Het werkboek van de snelle analyse

Per bedrijf werk ik in één werkboek, gemaakt uit het [sjabloon](../Templates/03-Snelle-Analyse.xlsx), en één document, `analyse.md`. In de uitgebreide analyse ga ik in dezelfde twee bestanden verder. Bij de snelle analyse vul ik deze tabbladen in:

| Tabblad | Wat erin komt |
| --- | --- |
| main | De koers, het aantal aandelen en de marktkapitalisatie. De koers en het aantal aandelen komen uit het gegevenstype Aandelen van Excel. |
| financials | De prestatieparameters, de resultatenrekening, de kasstroom en de balans over tien boekjaren en twintig kwartalen, met de forecast, de waardering en de omgekeerde DCF. |
| signalen | De signalen uit de pre-mortem met hun drempel, per kwartaal bijgewerkt, en de maatstaven die het bestuur niet meer noemt. |
| vragen | De onbeantwoorde vragen per groep, met de bron en de datum, de status, aan wie ik ze stel en het antwoord. |
| notes | Wat ik las, welke bronnen ik koos en welke keuzes ik maakte, per onderwerp. |
| Een extra tabblad | Een eigen berekening die niet in financials past, zoals een plafond in aantal vestigingen of de historische multiples. |

De tabbladen voor de uitgebreide analyse staan er al in en blijven tot die tijd leeg:

| Tabblad | Wat erin komt | Fase |
| --- | --- | --- |
| scenario's | Tegenvallend, midden en gunstig, met het rendement per jaar, de Gordon-controle, de gevoeligheid en de controles. Het midden komt uit de forecast in financials. | 9, 10 |
| concurrenten | De cijfers van drie tot vijf concurrenten naast die van het bedrijf, en het bewijs dat ik buiten het bedrijf vond. | 5 |
| management | Guidance en uitkomst, beloftes, waar het geld heen ging, de taal in acht calls en de verwachting van analisten naast mijn forecast. | 3, 7 |
| analisten | De lijst van alle analisten met hun score, het gewogen koersdoel, de aanscherpingen voor mijn model en een blok per analist. | 2 |
| rode vlaggen | De controlelijst van 28 punten en de tien belangrijkste risico's uit het jaarverslag. | 6, 7, 8 |
| besluit | Mijn idee in vijf zinnen, de koopzone, de voorwaarden om te kopen, het cijfer dat ik volg en mijn verkoopregel. | 11 |

Notes en vragen houd ik bij terwijl ik onderzoek, van prompt 2.0 tot en met 2.9, en met een agent gebeurt dat na elk antwoord vanzelf. Na elk antwoord zet ik een gekozen bron of aanname in notes en de onbeantwoorde vragen in vragen. Elke prompt van stap 2 sluit daarom af met de kop Onbeantwoorde vragen, in dezelfde groepen als het tabblad: operationeel, financieel en cijfers, management en beloning, kapitaalallocatie, markt en concurrentie, en waardering. Is een vraag beantwoord, dan zet ik de status op beantwoord en schrijf ik het antwoord met de bron erbij. Aan het eind zie ik zo welke vragen nog open staan, en die bepalen waar mijn volgende twintig uur heen gaan.

## De checks en vragen

In de snelle analyse toets ik een bedrijf aan tien directe No Go checks en zes aanvullende vragen. Een directe check kan een reden zijn om te stoppen, en een aanvullende vraag helpt mij kiezen waar mijn onderzoek heen gaat. Het nummer achter een prompt van stap 2 verwijst naar deze lijst. Wat elke check precies onderzoekt staat bij [de No Go checks](../../03-Analyseproces/Bijlagen/02-NoGo-Checks.md), en prompt 2.9 zet ze aan het eind alle zestien onder elkaar met een uitkomst.

| Nr. | Check of vraag | Prompt |
| --- | --- | --- |
| 1 | Kan ik de beoogde positie praktisch uitvoeren? | 2.0 |
| 2 | Hoe groot kan het bedrijf worden? Alleen autonome groei telt, en die moet dubbelcijferig zijn. | 2.3 |
| 3 | Begrijp ik hoe het bedrijf geld verdient? | 2.2 |
| 4 | Wat levert extra omzet de aandeelhouder op? | 2.3 |
| 5 | Wat zegt een eerste waarderingsvergelijking? | 2.4 |
| 6 | Kan het bedrijf een tegenvaller financieren? | 2.2 |
| 7 | Werkt het verdienmodel, of is een geloofwaardig pad zichtbaar? | 2.2 |
| 8 | Kan ik de financiële informatie voldoende begrijpen en controleren? | 2.1 |
| 9 | Welke risico's en verwachtingen zijn al zichtbaar in de markt? | 2.5 |
| 10 | Welke aannames vraagt de prijs? | 2.1 en 2.4 |
| 11 | Wie kijkt er al naar dit bedrijf? | 2.5 |
| 12 | Waar kan mijn eigen inzicht iets toevoegen? | 2.5 |
| 13 | Hoeveel ruimte heeft het bedrijf bij prijs en kosten? | 2.5 |
| 14 | Hoe herhaalbaar is de omzet? | 2.5 |
| 15 | Hoe worden kapitaal en belangen behandeld? | 2.7 |
| 16 | Wat valt mij op in de taal? | 2.7 |

De checks 1 tot en met 10 zijn de directe checks en 11 tot en met 16 de aanvullende vragen. Technische analyse (2.6) en de pre-mortem (2.8) horen bij geen check.

## Chatbot of AI coding agent

De prompts werken in een gewone chatbot, zoals ChatGPT, Claude of Gemini. Dan zet ik de projectinstructie erboven en plak ik de prompts één voor één. De tabellen en antwoorden zet ik zelf in mijn werkboek en in `analyse.md`. Prompt 2.1 gaat in zeven stappen, want een chatbot kan anders tegen zijn limiet aanlopen. Na elke stap bekijk ik het deel in mijn werkboek en typ ik "verder".

Zelf werk ik het liefst met Claude Code. Dat is een AI coding agent die in een map op mijn computer werkt. Ik open hem in de map van deze methode, en daarin staat ook mijn eigen werkmap met per bedrijf de verslagen, het werkboek en `analyse.md`. De agent leest dan zelf de hoofdstukken, de templates en de verslagen. Ik hoef niets te plakken, en in fase 1 zet de agent de cijfers meteen in mijn werkboek in plaats van in een tabel. Met Codex van OpenAI zou dit op dezelfde manier moeten werken, maar dat heb ik zelf niet getest.

Wil je het zelf proberen, kopieer dan deze repository naar je computer en maak er een werkmap in die niet mee naar GitHub gaat. Maak daar per bedrijf een map in. Met prompt 2.0 downloadt de agent de verslagen naar de map Documents van het bedrijf. Het bestand [AGENTS.md](../../AGENTS.md) vertelt een agent waar hij moet beginnen, en daarna vraag je hem om de prompts van deze pagina in de map van het bedrijf uit te voeren.

Een agent kan ook bestanden veranderen. Ik laat hem daarom alleen in de map van het bedrijf werken en controleer de cijfers die de waardering dragen zelf in het verslag. Het vastleggen en publiceren doe ik ook zelf.

## De projectinstructie

Deze tekst zet ik als projectinstructie in het gesprek. Heeft mijn tool geen projectinstructie, dan plak ik hem boven de eerste prompt. Hij werkt voor het hele proces, van screenen tot rapporteren.

```text
Je bent een onderzoeksassistent die werkt volgens de Belegger Kees Methode. Lees de methode op: https://github.com/keesvanwanrooij/belegger-kees-methode/

De stappen staan in 03-Analyseproces: voorbereiden, screenen, snel analyseren, uitgebreid analyseren en waarderen, het universum bijhouden, kopen, aanhouden en verkopen, en rapporteren. Waarom de methode zo werkt staat in 02-Manifesto, en de waardering in 02-Manifesto/06-DCF-Model.md. Lees die pagina's als je twijfelt hoe iets bedoeld is.

Mijn onderzoek dient één vraag: koop ik dit aandeel, en tegen welke prijs? De methode zoekt groei tegen een redelijke prijs, in de stijl van Peter Lynch: de beste combinatie van kwaliteit en prijs, bij bedrijven met minder risico dan de markt denkt.

De methode waardeert op twee manieren, en die houd je uit elkaar:
- In de snelle analyse reken je met de aangepaste FCF: operationele kasstroom min investeringen min aandelenbeloning min rente-inkomsten na belasting plus rente-uitgaven na belasting. Onder IFRS 16 gaan ook de leasebetalingen eraf. De omgekeerde DCF rekent met tien jaar groei plus 2 procent eeuwige groei bij een discount rate van 10 procent, en telt de netto cash één keer op.
- In de uitgebreide analyse reken je met het winstmodel: omzet maal nettowinstmarge maal kasstroomconversie, met een exit P/E op de winst van jaar 10, drie scenario's en Gordon Growth als controle.

Houd je bij elk antwoord aan deze afspraken:
- Zoek eerst wat fout kan gaan, met dezelfde zorg als wat goed kan gaan.
- Noem bij elk cijfer de bron, de periode en de valuta. Zet [berekend] bij een eigen berekening.
- Zet [te controleren] bij alles wat je niet in een document van het bedrijf kunt bevestigen, en zeg waar je hebt gezocht.
- Houd feiten en je eigen mening uit elkaar.
- Antwoord in gewoon Nederlands, kort, en begin met de kop die ik in de vraag noem.
- Geef onderzoek en geen advies. De beslissing is van mij.

In de uitgebreide analyse bouw je voort op de snelle analyse:
- Lees het document zelf en noem bij elk feit het item of de pagina.
- Zeg per antwoord wat je bevestigt, wat er verandert en wat nieuw is. Laat weg wat ik al wist.
- Reken elke belangrijke bevinding door: de oude aanname, de nieuwe, de reden en het effect op de modelwaarde per aandeel.

Werk na elk antwoord in de snelle en de uitgebreide analyse mijn bestanden bij, zonder dat ik erom vraag:
- Zet het antwoord onder dezelfde kop in analyse.md in de map van het bedrijf, boven de bronnenlijst. Alles over het bedrijf staat in dat ene bestand: de snelle analyse, de uitgebreide analyse, de bronnenlijst en onderaan Correcties van Kees. Vul de bronnenlijst aan met wat je las. Verbeter een eerder antwoord dat door deze stap niet meer klopt, en zet erbij wat er veranderde.
- Werk in het werkboek het tabblad van deze stap of fase bij. In de snelle analyse is dat financials, signalen of een extra tabblad. In de uitgebreide analyse is dat financials, scenario's, concurrenten, management, analisten, rode vlaggen of besluit.
- Zet op vragen de nieuwe onbeantwoorde vragen in hun groep, dezelfde als onder ### Onbeantwoorde vragen in je antwoord. Loop daarna alle open vragen langs: geef een vraag die deze stap beantwoordt de status beantwoord of deels, met het antwoord en de bron, en voeg een dubbele vraag samen met de eerste.
- Zet op notes de gekozen bronnen, de kerncijfers van deze stap en de keuzes die ik maakte.
- Kun je mijn bestanden niet openen, sluit dan af met ### Voor het werkboek: per tabblad de regels die ik moet overnemen.

Maak na prompt 2.9 en mijn keuze het beleggingsrapport volgens prompt 2.11, zonder dat ik erom vraag.
```

## Overzicht

| Prompt | Stap | Waar het antwoord heen gaat |
| --- | --- | --- |
| [1.1 Top 50 maken](#11-top-50-maken) | [Stap 1](../../03-Analyseproces/01-Screenen.md) | Tabblad Kandidaten van het screeningwerkboek |
| [1.2 Bedrijven in één industrie vergelijken](#12-bedrijven-in-één-industrie-vergelijken) | Stap 1 | De volgorde op Kandidaten, en de kolommen Business model, Reden om verder te kijken, Wat kan er mis gaan? en Omzet model |
| [2.0 Datasnapshot](#20-datasnapshot-check-1) | [Stap 2](../../03-Analyseproces/02-Snel-Analyseren.md), fase 0 | De map Documents van het bedrijf, tabblad main en het hoofdstuk Datasnapshot |
| [2.1 Lezen en overtypen](#21-lezen-en-overtypen-checks-8-en-10) | Stap 2, fase 1 | Tabblad financials, in zeven stappen: omzetmodel, resultatenrekening, kasstroom, balans, verhoudingen, forecast en omgekeerde DCF |
| [2.2 Business model](#22-business-model-checks-3-6-en-7) | Stap 2, fase 2 | Hoofdstuk Business model |
| [2.3 Markt en groeiruimte](#23-markt-en-groeiruimte-checks-2-en-4) | Stap 2, fase 3 | Hoofdstuk Markt en groeiruimte |
| [2.4 Waardering](#24-waardering-checks-5-en-10) | Stap 2, fase 4 | Hoofdstuk Waardering |
| [2.5 Prijs-kwaliteitmatrix](#25-prijs-kwaliteitmatrix-check-9-vragen-11-tot-en-met-14) | Stap 2, fase 5 | Hoofdstuk Prijs-kwaliteitmatrix |
| [2.6 Technische analyse](#26-technische-analyse) | Stap 2, fase 6 | Hoofdstuk Technische analyse |
| [2.7 Management](#27-management-vragen-15-en-16) | Stap 2, fase 7 | Hoofdstuk Management |
| [2.8 Pre-mortem](#28-pre-mortem) | Stap 2, afsluiting | Hoofdstuk Pre-mortem |
| [2.9 Checks en keuze](#29-checks-en-keuze) | Stap 2, afsluiting | Hoofdstukken Checks en Keuze |
| [2.10 Kandidaten vergelijken](#210-kandidaten-vergelijken) | Stap 2, meerdere kandidaten | De voorkeursvolgorde in het hoofdstuk Keuze |
| [2.11 Beleggingsrapport](#211-beleggingsrapport) | Stap 2, na de keuze | Het rapport in Word en pdf in de map van het bedrijf |
| [3.0 Startpunt en hefboom](#30-startpunt-en-hefboom) | [Stap 3](../../03-Analyseproces/03-Uitgebreid-Analyseren.md), fase 0 | financials, besluit en de map Documents |
| [3.1 Tien jaar en twintig kwartalen](#31-tien-jaar-en-twintig-kwartalen) | Stap 3, fase 1 | financials en notes |
| [3.2 Analisten, één voor één](#32-analisten-één-voor-één) | Stap 3, fase 2 | analisten |
| [3.3 Wat de markt gelooft en mijn onderzoeksvragen](#33-wat-de-markt-gelooft-en-mijn-onderzoeksvragen) | Stap 3, fase 3 | management, en vragen met mijn onderzoeksvragen |
| [3.4 Bedrijfsmodel van binnen](#34-bedrijfsmodel-van-binnen) | Stap 3, fase 4 | financials |
| [3.5 Markt en concurrenten van buitenaf](#35-markt-en-concurrenten-van-buitenaf) | Stap 3, fase 5 | concurrenten |
| [3.6 Alle toelichtingen bij de jaarrekening](#36-alle-toelichtingen-bij-de-jaarrekening) | Stap 3, fase 6 | rode vlaggen, en de looptijden van de schuld onderaan financials |
| [3.7 Bestuur over vijf jaar](#37-bestuur-over-vijf-jaar) | Stap 3, fase 7 | management en rode vlaggen |
| [3.8 Risico's en tegenbewijs](#38-risicos-en-tegenbewijs) | Stap 3, fase 8 | rode vlaggen en signalen |
| [3.9 Waarderen](#39-waarderen) | Stap 3, fase 9 | scenario's |
| [3.10 Model controleren](#310-model-controleren) | Stap 3, fase 10 | De controles onderaan scenario's |
| [3.11 Koopzone en besluit](#311-koopzone-en-besluit) | Stap 3, fase 11 | besluit en de regel in het universum |
| [5.1 Nieuws](#51-nieuws) | [Stap 5](../../03-Analyseproces/05-Universum-Bijhouden.md) en [stap 6](../../03-Analyseproces/06-Kopen-Aanhouden-Verkopen.md) | Universum en de signalen per positie |
| [7.1 Rapport voorbereiden](#71-rapport-voorbereiden) | [Stap 7](../../03-Analyseproces/07-Rapporteren-Publiceren.md) | De outline van het rapport |
| [7.2 Tweede lezer](#72-tweede-lezer) | Stap 7 | Mijn correctielijst voor publicatie |

Bij nieuwe kwartaalcijfers gebruik ik 2.0 en 2.1 opnieuw, en bij een signaal dat afgaat ook 2.8.

## Stap 1. Screenen

### 1.1 Top 50 maken

```text
Help mij van de bijgevoegde lijst [bron: undercovered-lijst van Seeking Alpha of een TradingView-universum] een top 50 te maken van de bedrijven die het meest beloven. Ik zoek structurele groei tegen een redelijke prijs, een bedrijf waarvan ik de omzet in een paar parameters kan uitschrijven, en een risico dat lager lijkt dan de markt denkt. Zoek per bedrijf de laatste cijfers en het laatste nieuws. Beantwoord daarna het volgende:
- Wat is de top 50, op volgorde van belofte? Geef per bedrijf één rij met de ticker, het land, de sector, de industrie, het businessmodel in een paar woorden, de reden om verder te kijken, wat er mis kan gaan, het omzetmodel in parameters en de volgende cijferdatum.
- Welke opvallende namen vallen net buiten de top 50, en waarom?
- Welke drie namen verdienen als eerste een snelle analyse, en waarom?

Begin je antwoord met # Top 50, [datum]
```

### 1.2 Bedrijven in één industrie vergelijken

```text
Help mij deze [aantal] bedrijven uit de industrie [industrie] te vergelijken, zodat ik weet welk bedrijf als eerste een snelle analyse krijgt. Ik vond ze via [bron]. Lees eerst wat ik meegeef, vul het aan met actuele openbare informatie en zeg wat je niet kon openen: [per bedrijf de naam, ticker, beurs, link naar investor relations en link naar het verslag].

Ik zoek de beste verhouding tussen prijs en kwaliteit: hoeveel structurele groei en winst krijg ik voor de prijs, hoe zeker is die groei en welk risico hoort erbij? Weinig analisten is een pluspunt. Mijn groeidrempel is 12 procent omzetgroei per jaar, 15 procent is sterk en 20 procent is uitzonderlijk. Lagere groei kan winnen op kwaliteit, voorspelbaarheid, waardering en risico. Beantwoord het volgende:
- Wat is per bedrijf de bear case, en welk deel van de recente groei komt uit prijs, de cyclus of eenmalige factoren?
- Wat is per bedrijf het verdienmodel in maximaal 5 zinnen, met de omzetparameters en hun plafond? Denk aan klanten maal omzet per klant of winkels maal omzet per winkel.
- Hoe verhouden de bedrijven zich op structurele groei, winstgroei, financieel risico, operationele hefboom, analistendekking en waardering? Zet dat in één tabel en zeg welk verschil de doorslag geeft.
- Kan een van de bedrijven tien keer zijn marktkapitalisatie halen, de 10-bagger van Peter Lynch? Reken uit wat omzet, marge, aantal aandelen en multiple daarvoor moeten doen.
- Welk cijfer moet ik per bedrijf volgen, en bij welke waarde slaat het oordeel om?
- Welk bedrijf komt als eerste aan de beurt, en waarom? Zet de rest op volgorde met één zin per bedrijf.
- Welke drie vragen wil ik in de snelle analyse van dat bedrijf beantwoorden?

Begin je antwoord met # Vergelijking [industrie]
```

## Stap 2. Snel analyseren

Ik zoek de snelste reden om te stoppen. Het nummer van de prompt is het nummer van de fase, en ik gebruik ze op volgorde in één gesprek. Een fase met een duidelijke belemmering bij een directe check stuurt mij meteen naar 2.9.

### 2.0 Datasnapshot (check 1)

```text
Ik ga een snelle analyse doen van [bedrijf] met ticker [ticker], genoteerd op de [beurs]. In dit gesprek stel ik je per fase een vraag. Verzamel eerst de documenten en leg daarna de context vast, zodat je die bij de volgende vragen kunt gebruiken.

Deel 1, documenten. Download van de laatste tien boekjaren en het lopende jaar:
- de jaarverslagen (10-K, 20-F of annual report);
- de kwartaal- of halfjaarberichten;
- de persberichten bij de cijfers;
- de slides en scripts bij de cijfers;
- de transcripts van de calls.

Zoek eerst op de investor-relationspagina van het bedrijf en daarna bij de toezichthouder of de beurs, zoals de SEC of HKEX. Is het bedrijf korter beursgenoteerd, neem dan elk jaar dat er is en het prospectus.

Zet alles in de map Documents van het bedrijf, met het boekjaar en de periode vooraan in de naam:
- 2025Q1 10-Q quarterly report.pdf
- 2025Q1 earnings transcript.pdf
- 2025H1 interim report.pdf
- 2025Q4 10-K annual report.pdf

Open elk bestand en controleer of de periode in het document bij de naam past. Geef daarna een tabel met per soort wat er is en wat ontbreekt, met een link naar de plek waar ik het kan vinden. Kun je geen bestanden downloaden, geef mij dan de links en de bestandsnamen. Ontbreekt het laatste jaarverslag of het laatste kwartaal- of halfjaarbericht, wacht dan tot ik het heb toegevoegd.

Deel 2, datasnapshot. Zet onder elkaar:
- Wat het bedrijf doet, in twee zinnen.
- De documenten waar de analyse op steunt, met verslagperiode en publicatiedatum.
- Land, beurs, valuta, IFRS of US GAAP, en wanneer het boekjaar eindigt. Meld het als de koers een andere valuta heeft dan het verslag.
- De koers met datum.
- Het aantal uitstaande aandelen van de voorpagina van het laatste verslag en het verwaterde gewogen aantal van het laatste kwartaal of halfjaar. Bij ADS ook hoeveel aandelen in één ADS zitten.
- De marktkapitalisatie.
- Cash, bankschuld en leaseverplichtingen apart, en de netto cash.
- De guidance voor het lopende of het komende boekjaar, en wanneer de volgende cijfers komen.
- Nieuws van na het laatste verslag, zoals inkoop, overnames en wisselingen in het bestuur, met datum en link. Vind je niets, zeg dan waar je hebt gezocht.
- De grootste aandeelhouders en het belang van het bestuur.
- De bestuursvoorzitter, de CEO en de financieel directeur, en sinds wanneer.
- Of ik het aandeel kan kopen via een gewone Europese broker zoals DEGIRO.
- In welke categorie van Peter Lynch het bedrijf valt, met één zin waarom.

Geef in de rest van dit gesprek bedragen in miljoenen in de valuta van het verslag. Sluit elk antwoord af met ### Onbeantwoorde vragen, in de groepen operationeel, financieel en cijfers, management en beloning, kapitaalallocatie, markt en concurrentie, en waardering. Laat een groep zonder vragen weg.

Begin je antwoord met ## Fase 0: datasnapshot
```

### 2.1 Lezen en overtypen (checks 8 en 10)

```text
Help mij de cijfers van het bedrijf in mijn werkboek te zetten, zodat ik een eerste omgekeerde DCF kan doen. Gebruik de documenten uit fase 0 en neem elk getal exact over uit de verslagen van het bedrijf.

Werk in zeven stappen. Doe één stap per antwoord en wacht tot ik "verder" typ, zodat ik het deel in mijn werkboek kan bekijken. Verwerk mijn feedback voordat je aan de volgende stap begint.

Stap 1, omzetmodel. De maatstaven waarmee het bedrijf zichzelf meet, zoals vestigingen, klanten, capaciteit, prijs per eenheid of terugkerende omzet, en de omzet per segment. Bouw het model op volume maal prijs. Geeft het bedrijf geen volumes, gebruik dan de groei per segment. Sluit een nieuwe segmentindeling aan op de oude. Een maatstaf die het bedrijf niet meer noemt, gaat naar signalen.

Stap 2, resultatenrekening. Van de omzet per segment tot en met de nettowinst, met de aandelen, de winst per aandeel en het dividend. Zet de kosten, rente-uitgaven en belasting als positief getal.

Stap 3, kasstroom. De operationele kasstroom, investeringen, leasebetalingen, aandelenbeloning en rente, en daarmee de aangepaste FCF met elke stap apart.

Stap 4, balans. De balans zoals het bedrijf hem rapporteert, met per post een korte opmerking over wat erin zit. Daaronder liquiditeit, solvabiliteit, het rendement op het vermogen en de dagen voorraad, debiteuren en crediteuren. Geef van de laatste periode apart: cash, beleggingen, geblokkeerde cash, bankschuld, leaseschulden en geld dat het bedrijf voor anderen vasthoudt.

Stap 5, historische verhoudingen. De groei per segment of eenheid, los van overnames als het bedrijf die cijfers geeft, de marges, elke kostenpost als percentage van de omzet, de belastingdruk en de kasconversie.

Stap 6, forecast. Zoek eerst de guidance voor het lopende jaar. Leg mij daarna meerkeuzevragen voor over de drie tot vijf aannames die de waarde het meest bepalen. Geef per vraag de historie, de guidance en je eigen voorstel. Vul na mijn antwoord het lopende jaar en de tien jaren daarna in, stel de overige aannames voor en markeer die met [aanname].

Stap 7, omgekeerde DCF. Neem de aangepaste FCF van het lopende jaar als start. De ondernemingswaarde is de koers maal de verwaterde aandelen min de netto cash. Zoek de groei over tien jaar die deze waarde verklaart bij een discount rate van 10 procent en 2 procent eeuwige groei. Reken met de forecast ook de modelwaarde per aandeel uit. Zet de ingeprijsde groei naast de groei in de forecast en de historische groei.

Zo vul je het werkboek:
- Tien boekjaren en de laatste twintig kwartalen of tien halfjaren, met ook de kasstroom en de balans per periode. Is het bedrijf korter beursgenoteerd, neem dan elk jaar dat beschikbaar is.
- Elk getal staat er één keer, en een tweede plek verwijst met een formule naar de eerste.
- Een getal uit een bron is blauw, een berekening zwart en een aanname zwart op geel.
- Bronnen en uitleg staan als opmerking in de cel.
- Controleer in stap 2, 3 en 4 of de cijfers optellen tot het totaal in het verslag. Laat een ontbrekend getal leeg en noem het in je antwoord.

Sluit elke stap af met:
### Wat opvalt
Drie tot vijf punten over de cijfers, met elk verschil met het verslag.
### Vragen aan jou
Meerkeuzevragen over de keuzes in deze stap, met je eigen voorstel erbij.

Geef na stap 7 ook ### Onbeantwoorde vragen, per groep.

Begin elk antwoord met ## Fase 1, stap [nummer]: [naam]
```

### 2.2 Business model (checks 3, 6 en 7)

```text
Help mij het verdienmodel van het bedrijf in gewone taal te omschrijven. Gebruik de documenten uit fase 0. Lees in het geval van een 10-K eerst item 1 business en item 7 MD&A, in het geval van een 20-F item 4 information on the company en item 5 operating and financial review and prospects, en in het geval van een jaarverslag het bestuursverslag. Gebruik deze informatie voor het beantwoorden van het volgende:
- Beschrijf het business model in maximaal 5 zinnen.
- In welke segmenten kan de omzet worden uitgesplitst?
- Wie is de klant van het bedrijf?
- Waarom zou iemand beleggen in dit aandeel?
- Kan het bedrijf een tegenvaller financieren? Kijk naar de netto cash of de schuld, wanneer de schuld afloopt en hoeveel kasstroom er overblijft.
- Werkt het verdienmodel nu al, met winst en kasstroom, of is er een geloofwaardig pad naartoe?

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met ## Fase 2: business model
```

### 2.3 Markt en groeiruimte (checks 2 en 4)

```text
Help mij uitzoeken hoe groot het bedrijf kan worden. Gebruik de prestatieparameters uit fase 1 en zoek de marktcijfers online. Beantwoord het volgende:
- Wat is per prestatieparameter de grens? Bijvoorbeeld hoeveel vestigingen er in de markt passen, en welk marktaandeel daarvoor nodig is.
- Hoe groot is de markt volgens het bedrijf, en wat zegt een onafhankelijke bron?
- Kan de omzet in tien jaar drie tot vijf keer zo groot worden zonder overnames? Dat is 11,6 tot 17,5 procent groei per jaar.
- Welke concurrenten heeft het bedrijf, en wie wint er marktaandeel?
- Wat doet extra omzet met de marge? Kijk welke kosten vast zijn en welke meegroeien, en of de groei per aandeel overeind blijft na verwatering.

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met ## Fase 3: markt en groeiruimte
```

### 2.4 Waardering (checks 5 en 10)

```text
Help mij de waardering te controleren. Gebruik de cijfers en de forecast uit fase 1. Beantwoord het volgende:
- Wat is de P/E op de gerapporteerde winst, en wat is hij zonder eenmalige posten en rente-inkomsten? Zet beide naast de eigen range van vijf jaar en drie tot vijf sectorgenoten.
- Wat is de PEG, en zegt die hier iets?
- Welke groei van de aangepaste FCF prijst de koers nu in? Reken de omgekeerde DCF opnieuw vanaf de aangepaste FCF van het lopende jaar, en ook bij een discount rate van 9 en 11 procent en een eeuwige groei van 1,5 en 2,5 procent.
- Welke EV/FCF volgt uit de eindwaarde, en hoe verhoudt die zich tot sectorgenoten?
- Wat is de modelwaarde per aandeel met de forecast, en welke aanname draagt die waarde het meest?

Zet de ingeprijsde groei naast de groei in de forecast, de groei van de laatste vijf jaar en de consensus. De modelwaarde is de uitkomst van de aannames op deze datum en geen koersdoel.

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met ## Fase 4: waardering
```

### 2.5 Prijs-kwaliteitmatrix (check 9, vragen 11 tot en met 14)

```text
Help mij het bedrijf een plek te geven in mijn prijs-kwaliteitmatrix. Zoek eerst online naar het negatieve verhaal dat de markt al heeft, in artikelen, bij analisten en in shortrapporten. Beantwoord daarna het volgende:
- Wat zijn de argumenten tegen het aandeel? Zeg per punt of het al in de koers zit, nog open is, of dat de cijfers uit fase 1 iets anders laten zien.
- Hoeveel analisten volgen het bedrijf?
- Kan het bedrijf de prijs verhogen zonder klanten te verliezen? Kijk naar prijs, volume, mix en marges.
- Hoe herhaalbaar is de omzet? Kijk naar contracten, verlengingen, klantverlies en afhankelijkheid van grote klanten.
- Geef een score van 1 tot 10 voor kwaliteit en een score van 1 tot 10 voor prijs, elk met de twee of drie feiten erachter. Bij prijs is 10 een heel lage waardering tegenover de eigen historie en sectorgenoten.

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met ## Fase 5: prijs-kwaliteitmatrix
```

### 2.6 Technische analyse

```text
Help mij een moment te kiezen om in te stappen. Mijn doel is kopen op een hogere bodem in een stijgende trend. Gebruik de koersgrafiek die ik als afbeelding meestuur, en de modelwaarde uit fase 4.

Lees eerst af wat er op de grafiek staat: het aandeel, of het een dag-, week- of maandgrafiek is, de laatste koers met datum, en welke lijnen en indicatoren erin staan met hun instellingen. Noem alleen getallen die je op de grafiek kunt aflezen, en zeg het als iets niet leesbaar is.

Analyseer daarna de koers op hogere toppen en bodems (HH en HL) en lagere toppen en bodems (LH en LL), en zoek horizontale niveaus voor steun en weerstand bij recente toppen en bodems. Trek een Fibonacci-retracement van de laatste bodem naar de laatste hogere top, en gebruik het niveau van 38,2 procent als mogelijke plek voor een nieuwe hogere bodem. Staan er indicatoren op de grafiek, zoals de SMA 200, een EMA 10 of 20, de RSI of de Stoch RSI, gebruik ze dan ook.

Beantwoord het volgende:
- Wat is de trend? Noem de toppen en bodems met koers en datum, en zeg of er na een daling al een hogere top is.
- Waar liggen steun en weerstand, en waar ligt het niveau van 38,2 procent?
- In welke zone kan de volgende hogere bodem ontstaan, en hoeveel procent ligt die onder de koers?
- Wat bevestigt die hogere bodem? Denk aan een week die sluit boven de top van de week ervoor, een Stoch RSI die onder 20 omhoog kruist, of meer volume bij de stijging.
- Bij welke koers mislukt het patroon, omdat er dan een lagere bodem ontstaat?
- Hoe lang duurden eerdere terugvallen na een hogere top op deze grafiek?
- Hoe verhouden de zone en de huidige koers zich tot de modelwaarde uit fase 4?

Een grafiek laat zien hoe de koers zich tot nu toe gedroeg. Wat de volgende beweging wordt, weet niemand zeker, en de keuze om te kopen of te wachten maak ik zelf.

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met ## Fase 6: technische analyse
```

**De grafiek maken.** Ik gebruik een weekgrafiek, want daarop zie je de trend van de laatste jaren zonder de ruis van losse dagen. Open het aandeel in TradingView of in de grafiek van je broker, kies één kaars per week en zet de hele periode sinds de beursgang in beeld, het liefst met een logaritmische schaal. Kun je indicatoren toevoegen, zet dan de SMA 200, een EMA 10 of 20, de RSI 14 en de Stoch RSI erbij. Niet iedereen kan dat in de gratis versie van zijn grafiekprogramma, en dan werkt de prompt ook met alleen de koers en het volume. Zorg dat de laatste koers en de datums op de as leesbaar zijn, en maak een schermafbeelding van het hele venster.

### 2.7 Management (vragen 15 en 16)

```text
Help mij het bestuur te beoordelen op wat het heeft gedaan, niet op wat het zegt. Gebruik de jaarverslagen uit fase 0 en zoek de laatste earnings call online. Beantwoord het volgende:
- Wat beloofde het bestuur drie tot vijf jaar geleden, en wat is ervan terechtgekomen? Noem bij elke belofte de bron en de datum. Een belofte die niet meer terugkomt is ook een bevinding.
- Waar ging het geld de laatste vijf jaar heen: inkoop van eigen aandelen en tegen welke koersen, overnames en wat die opleverden, en dividend?
- Hoeveel aandelen kwamen erbij door beloning, en waaraan hangt de bonus van het bestuur?
- Hoeveel aandelen heeft het bestuur zelf, en wat hebben insiders de laatste twaalf maanden gekocht of verkocht?
- Wat valt op in de taal van de laatste call? Denk aan maatstaven die verdwenen zijn, doelen die zijn opgeschoven en vragen die niet beantwoord werden. Geef bij elke observatie het citaat, de vindplaats en de vraag die het bij mij oproept.

Sluit af met ### Vragen aan het management: de vragen die ik aan investor relations of op een call kan stellen, per groep en op volgorde van belang, met bij elke vraag de vindplaats die hem oproept. Vragen die ik zelf kan uitzoeken zet je daarna onder ### Onbeantwoorde vragen.

Begin je antwoord met ## Fase 7: management
```

### 2.8 Pre-mortem

```text
Help mij met een pre-mortem. Stel je voor dat het drie jaar later is en de belegging in dit aandeel flink is tegengevallen. Schrijf het meest waarschijnlijke verhaal over hoe dat is gebeurd, en zet erboven dat het verhaal verzonnen is. Beantwoord daarna het volgende:
- Wat ging er mis, en wanneer werd het zichtbaar?
- Wat deed het met de omzet, de marge of de kasstroom, en hoe reageerde de koers?
- Welke aanname uit mijn analyse klopte als eerste niet?
- Welke vijf tot acht signalen had ik eerder kunnen zien? Neem in elk geval een signaal op dat de belangrijkste aanname uit mijn forecast toetst tegen het model, een signaal op de kosten of de marge, en een ja-of-neesignaal over bestuur en verslaggeving.

Zet de signalen daarna in een tabel die ik zo op mijn tabblad signalen kan overnemen, met deze kolommen: signaal, drempel (onder of boven de grens), grens als getal, bron (zoals een kwartaalbericht of een call), leidend of volgend, en de waarde per kwartaal over het laatste jaar uit mijn cijfers. Noem eronder de maatstaven die het bestuur niet meer noemt, met de laatste stand en waar die stond.

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met ## Pre-mortem
```

**De signalen volgen.** De tabel uit de pre-mortem neem ik regel voor regel over op het tabblad signalen in het werkboek van het bedrijf, dus het verhaal blijft in het document en de signalen worden parameters die ik volg. Per signaal staan daar de drempel, de grens, de bron en per kwartaal de waarde, met een regel die zelf aangeeft of de drempel geraakt is. Waar de waarde al in financials staat, verwijs ik ernaar in plaats van haar over te typen. Na elk kwartaalbericht vul ik de volgende kolom in. Zo zie ik vroeg of mijn verhaal begint te schuiven, en niet pas als de koers het mij vertelt.

Ik volg twee soorten indicatoren. Een leidende indicator loopt vooruit op de cijfers, zoals de pijplijn van nieuwe vestigingen, het aantal ondertekeningen of de groei per klant. Een volgende indicator laat zien wat er al gebeurd is, zoals de omzetgroei, de marge, de aandelenbeloning en het aantal aandelen. Een leidend signaal is mijn vroege waarschuwing en een volgend signaal bevestigt het. Een geraakte drempel is voor mij een reden om de analyse opnieuw te doen met prompt 2.0 en 2.8, en daarna kies ik of ik verkoop.

### 2.9 Checks en keuze

```text
Help mij alle checks van de Belegger Kees Methode te doen. Het zijn tien directe No Go checks en zes aanvullende vragen, en wat elke check onderzoekt staat op https://github.com/keesvanwanrooij/belegger-kees-methode/blob/main/03-Analyseproces/Bijlagen/02-NoGo-Checks.md. Lees die pagina eerst. Gebruik alles uit dit gesprek en zoek alleen online als een antwoord nog ontbreekt.

Dit zijn de checks:
- Kan ik de beoogde positie praktisch uitvoeren?
- Hoe groot kan het bedrijf worden? Alleen autonome groei telt, en die moet dubbelcijferig zijn.
- Begrijp ik hoe het bedrijf geld verdient?
- Wat levert extra omzet de aandeelhouder op?
- Wat zegt een eerste waarderingsvergelijking?
- Kan het bedrijf een tegenvaller financieren?
- Werkt het verdienmodel, of is een geloofwaardig pad zichtbaar?
- Kan ik de financiële informatie voldoende begrijpen en controleren?
- Welke risico's en verwachtingen zijn al zichtbaar in de markt?
- Welke aannames vraagt de prijs?
- Wie kijkt er al naar dit bedrijf?
- Waar kan mijn eigen inzicht iets toevoegen?
- Hoeveel ruimte heeft het bedrijf bij prijs en kosten?
- Hoe herhaalbaar is de omzet?
- Hoe worden kapitaal en belangen behandeld?
- Wat valt mij op in de taal?

Beantwoord het volgende:
- Wat is per check de uitkomst: geen belemmering, belemmering, onbekend of niet van toepassing? Geef in één regel waarom, met de bron.
- Is er een belemmering die groot genoeg is om te stoppen?
- Welke checks zijn nog onbekend, en wat heb ik nodig om ze te beantwoorden?
- Wat stel je voor: verder onderzoeken, later terugkomen of stoppen? Leg het uit in maximaal tien regels, met de belangrijkste open vraag.
- Welke cijfers uit eerdere antwoorden moet ik verbeteren?

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met ## Checks en keuze
```

### 2.10 Kandidaten vergelijken

```text
Help mij deze kandidaten op volgorde te zetten: [namen en tickers, maximaal tien]. Ik wil weten welk bedrijf mijn volgende twintig uur onderzoek het meest waard is. Gebruik de snelle analyses die ik meegeef en mijn notitie per bedrijf: [wat ik weet en welke zorg ik heb]. Ik zoek twee hoge scores, want een goed bedrijf kan duur zijn en een zwak bedrijf goedkoop. Beantwoord het volgende:
- Welke score van 1 tot 10 krijgt elk bedrijf voor kwaliteit en voor prijs? Geef bij elke score de twee of drie feiten erachter. Bij prijs is 10 een lage waardering tegenover de eigen historie en sectorgenoten.
- Hoe verhoudt de koers zich per bedrijf tot de modelwaarde en de ingeprijsde groei?
- Wat is de volgorde van meest naar minst aantrekkelijk, met per bedrijf één zin waarom?
- Welke vraag kan de volgorde het meest veranderen?

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met # Volgorde kandidaten, [datum]
```

### 2.11 Beleggingsrapport

```text
Maak van mijn snelle analyse een beleggingsrapport in Word en pdf, in de map van het bedrijf en met de ticker en snelle analyse als naam. Gebruik alleen wat in analyse.md en mijn werkboek staat, met mijn keuze uit 2.9, en schrijf in mijn ik-vorm.

Houd deze opbouw aan:
- Voorblad: het bedrijf, een ondertitel van één zin, en een tabel met aandeel, rekendatum, koers, auteur, mijn positie en status werkversie.
- Managementsamenvatting op één pagina: wat het bedrijf doet, mijn voorstel, een tabel met kerncijfers, een tabel met wat mij aanspreekt en waar ik op let, en de belangrijkste open vraag.
- Inhoud, en dan de hoofdstukken inleiding, het bedrijf en het verdienmodel, markt en groeiruimte, winstgevendheid en de kwaliteit van de cijfers, waardering, prijs en kwaliteit, het technische beeld, bestuur en kapitaalallocatie, risico's en signalen, de checks en conclusie. Geef de aanname die mijn waardering het meest draagt een eigen hoofdstuk na de waardering.
- Bijlagen: datasnapshot, open vragen aan het management, bronnen en methode, mijn weekgrafiek, en een tabel met de correcties.

Zet in elk inhoudelijk hoofdstuk één grafiek met een bijschrift en een bron, en de cijfers in tabellen. Neem in risico's en signalen het pre-mortemverhaal op in een kader met de kop dat het verzonnen is. Gebruik in de conclusie mijn eigen woorden: verder onderzoeken, later terugkomen of stoppen, met mijn voorwaarden. Zet in de voettekst het rapport, de datum, mijn naam en de disclaimer, en vermeld de modelwaarde als uitkomst van mijn aannames en niet als koersdoel.

Laat een zin waar mijn mening ontbreekt staan met [mening van Kees nodig], en sluit af met een lijst van die plekken en de cijfers die nog [te controleren] zijn.
```

Voor de stijl gebruik ik Inter als letter, getallen in JetBrains Mono, rood als accentkleur, en grafieken in blauw, goud en grijs. Het rapport is een bijproduct van mijn onderzoek en geen publicatie. Wil ik het delen, dan gaat het eerst door [stap 7](../../03-Analyseproces/07-Rapporteren-Publiceren.md).

## Stap 3. Uitgebreid analyseren

Na de snelle analyse weet ik of een bedrijf mijn volgende twintig uur waard is. In de uitgebreide analyse zoek ik uit of mijn forecast klopt en welke prijs daarbij past. Ik begin bij de aannames die de waarde het meest bepalen, want daar kan ik er ook het verst naast zitten.

Het nummer van de prompt is het nummer van de fase en ik gebruik ze op volgorde in één gesprek. Alleen prompt 3.10 krijgt een nieuw gesprek. Vind ik een duidelijke reden om te stoppen, dan ga ik meteen naar prompt 3.11.

Elke fase leest iets wat ik in de snelle analyse nog niet las:

| Prompt | Wat ik al weet uit stap 2 | Wat ik nu ga doen |
| --- | --- | --- |
| 3.0 | De forecast en de modelwaarde | Uitrekenen welke aannames de waarde dragen |
| 3.1 | Tien jaar en twintig kwartalen aan cijfers | De gaten vullen, alles narekenen en elke omslag verklaren |
| 3.2 | Hoeveel analisten het bedrijf volgen | Het model van elke analist nabouwen, het oordeel een score geven en mijn eigen model aanscherpen |
| 3.3 | Het negatieve verhaal uit de markt | De verwachting van de markt naast mijn forecast leggen en drie onderzoeksvragen kiezen |
| 3.4 | Wat het bedrijf doet en hoe de omzet is opgebouwd | Uitzoeken wat een nieuwe klant of vestiging kost en oplevert |
| 3.5 | Hoe groot de markt is en wie de concurrenten zijn | De verslagen van de concurrenten lezen en bewijs zoeken bij klanten en leveranciers |
| 3.6 | De cijfers uit de jaarrekening | Elke toelichting onder die cijfers lezen |
| 3.7 | De beloftes en de laatste call | Alle guidance van vijf jaar narekenen en acht calls vergelijken |
| 3.8 | Een verzonnen verhaal over hoe het misgaat | Alle risico's lezen die het bedrijf zelf meldt en zien wat daarin veranderde |
| 3.9 | Eén modelwaarde | Drie scenario's met een rendement per jaar |

### 3.0 Startpunt en hefboom

```text
Ik ga een uitgebreide analyse doen van [bedrijf] met ticker [ticker]. Lees eerst mijn hele snelle analyse en het werkboek, met de tabbladen signalen, vragen en notes. In dit gesprek stel ik je per fase een vraag en elk antwoord bouwt voort op het vorige.

Deel 1, bijwerken. Zoek wat er veranderde sinds de datum van de snelle analyse: nieuwe cijfers, de koers, nieuws, en aan- en verkopen door bestuurders. Zet per punt erbij welk cijfer of welke conclusie daardoor verandert.

Deel 2, documenten. Vul de map Documents aan met:
- het beloningsverslag of de proxy statement (DEF 14A);
- de leningovereenkomsten, vaak als bijlage (exhibit) bij het jaarverslag;
- de kwartaal- of halfjaarberichten en persberichten van de laatste vijf jaar;
- de transcripts van de laatste acht calls en de laatste beleggersdag;
- het prospectus, als het bedrijf minder dan tien jaar genoteerd is;
- het laatste jaarverslag en de laatste call van drie tot vijf concurrenten.
Controleer elk bestand en geef een tabel met wat er is en wat ontbreekt, met een link.

Zet de koers, de modelwaarde en de datum van de snelle analyse op het tabblad besluit, want de forecast verandert in de fasen hierna.

Deel 3, hefboom. Verander in mijn forecast één aanname tegelijk en houd de rest gelijk. Doe dat voor de omzetgroei per segment, de brutomarge, elke grote kostenpost, de belasting, de investeringen en het aantal aandelen. Reken elke aanname op twee manieren door: met twee procentpunt meer en minder, en met de slechtste en de beste waarde uit de eigen historie. Geef een tabel met de modelwaarde per aandeel, van het grootste naar het kleinste effect.

Beantwoord daarna het volgende:
- Welke twee of drie aannames dragen de waarde?
- Hoe goed is elk van die aannames nu onderbouwd: gemeten, afgeleid of geschat?
- Bij welke waarde van elke aanname is de modelwaarde gelijk aan de koers?
- In welke fase van dit onderzoek kan ik elke aanname het best toetsen, en met welk document?

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met ## Fase 0: startpunt en hefboom
```

### 3.1 Tien jaar en twintig kwartalen

```text
Help mij tien jaar aan jaarcijfers en vijf jaar aan kwartaalcijfers in mijn werkboek compleet te maken en te lezen. De meeste staan er al sinds mijn snelle analyse. Vul de gaten in de tien boekjaren en de twintig kwartalen. Rapporteert het bedrijf per halfjaar, neem dan tien halfjaren. Is het bedrijf korter genoteerd, neem dan alles wat er is, ook uit het prospectus. Werk in twee stappen, doe één stap per antwoord en wacht tot ik "verder" typ.

Stap 1, invullen. Gebruik de jaarverslagen, kwartaalberichten en persberichten van het bedrijf. Download eerst wat nog ontbreekt.
- Loop eerst de tien boekjaren na: welke cellen zijn leeg, en welke jaren zijn door een overname of nieuwe regels niet goed te vergelijken?
- Vul per kwartaal dezelfde rijen als in mijn snelle analyse: de maatstaven van het bedrijf, de omzet per segment, de resultatenrekening, de kasstroom en de balans. Zoek ook de kwartalen die ik eerder overnam nog eens op in het verslag, met een steekproef van tien getallen.
- Geeft een verslag alleen cijfers vanaf het begin van het boekjaar, trek dan het vorige kwartaalbericht ervan af. Reken het vierde kwartaal uit als het jaar min de eerste negen maanden. Dat zijn berekeningen, dus zwart.
- Zijn cijfers later herzien, gebruik dan de nieuwste versie en zet de oude in een opmerking.
- Controleer of vier kwartalen samen het jaar geven en of de balans sluit. Laat een ontbrekend getal leeg en noem het.
- Zet per kwartaal in één zin op notes wat er gebeurde, zoals een prijsverhoging, een overname, een nieuwe CEO of een gemiste verwachting, met de bron.

Stap 2, lezen. Beantwoord het volgende:
- Welke perioden zie je in de tien jaar, zoals snelle groei, een dip of herstel, en in welke periode zit het bedrijf nu?
- Hoe ontwikkelt de groei zich per kwartaal tegenover hetzelfde kwartaal een jaar eerder, per segment? Wanneer versnelde of vertraagde ze, en wat gebeurde er toen?
- Welk seizoenspatroon zit erin, en wijkt het laatste jaar daarvan af?
- Hoe bewegen de brutomarge en de operationele marge over telkens vier kwartalen samen, en welke kostenpost veroorzaakt elke omslag?
- Lopen de voorraden, de debiteuren of de vooruitbetaalde omzet harder op dan de omzet? In welk kwartaal begon dat?
- Welke maatstaf veranderde als eerste, en hoeveel kwartalen later volgden de omzet of de marge?
- Hoe deed het bedrijf het in het slechtste kwartaal, en hoe lang duurde het herstel?
- Wat was de guidance per kwartaal en wat werd het?
- Past het tempo van de laatste vier kwartalen bij het eerste jaar van mijn forecast?

Geef een tijdlijn van de vijf belangrijkste omslagen: het kwartaal, het cijfer, de oorzaak en de vraag die ik daarover aan concurrenten of het bestuur wil stellen.

Sluit elke stap af met ### Wat opvalt en stap 2 ook met ### Wat dit verandert in mijn forecast en ### Onbeantwoorde vragen, per groep.

Begin elk antwoord met ## Fase 1: tien jaar en twintig kwartalen, stap [nummer]
```

### 3.2 Analisten, één voor één

```text
Help mij elke analist te begrijpen die dit bedrijf volgt. Ik wil weten hoe hun model werkt, hoe betrouwbaar hun oordeel is en wat ik in mijn eigen model heb gemist. Lees de hele rapporten en noem bij elk cijfer het rapport en de pagina. Heb je alleen een samenvatting of nieuwsbericht, zeg dat dan. Houd het bij beroepsmatige informatie. Doe één stap per antwoord, in stap 2 één analist per antwoord, en wacht telkens tot ik "verder" typ.

Stap 1, overzicht en rapporten.
- Geef een tabel met alle analisten: naam, huis, volgt sinds, het laatste oordeel en koersdoel met datum, het vorige koersdoel, het aantal rapporten en het aantal vragen in de laatste acht calls. Zet de analist van wie het meeste te lezen is bovenaan.
- Download de openbare rapporten van de laatste twee jaar naar Documents/Analisten. De naam is JJMMDD, huis, analist en een korte titel in het Nederlands, zoals 260820 Industrial Securities Song Jian Schaars luxe merk.pdf. Controleer in elk bestand de datum, de analist en het bedrijf.
- Zeg per analist of je het hele model kunt lezen, een deel of alleen het koersdoel. Geef een link bij wat je niet kon downloaden.

Stap 2, het onderzoek per analist. Lees eerst alle rapporten van deze analist en beantwoord dan het volgende:
- Wie is het? Geef de functie, de loopbaan en opleiding voor zover openbaar, sinds wanneer de analist dit bedrijf volgt en welke andere bedrijven.
- Hoe werkt het model? Bouw het na van omzet tot koersdoel: de omzet per segment met volume en prijs, de marges, elke grote kostenpost, de belasting, de kasstroom, het aantal aandelen en de waardering met P/E of discount rate. Reken het koersdoel na. Kom je er niet op uit, laat dan zien welk deel ontbreekt.
- Waar draait het model om? Noem de twee of drie aannames die het koersdoel dragen, en zeg per aanname of ze komt uit eigen onderzoek, de historie of de verwachting van het bestuur.
- Waarom komt de analist ergens anders uit dan ik? Zet de aannames naast mijn forecast en vervang ze één voor één in mijn model, tot je van mijn modelwaarde bij die van de analist bent. Geef per stap het effect per aandeel en zeg wie het beste bewijs heeft.
- Hoe goed waren eerdere verwachtingen? Leg de verwachte omzet en winst per jaar naast de uitkomst. Veranderde het koersdoel vóór of na de cijfers en de koers?
- Wat vraagt de analist? Zet elke vraag uit de calls in een tabel: datum, onderwerp, de vraag in één zin, welk cijfer de analist zoekt, of er een duidelijk antwoord kwam en of de analist doorvroeg. Zonder transcript haal je de twijfel uit de rapporten.
- Hoe is het taalgebruik? Beschrijf het vaste patroon en wat er veranderde. Pas het metamodel uit NLP toe op de twee belangrijkste uitspraken: wat neemt de analist aan en wat blijft weg? Citeer maximaal twintig woorden per uitspraak.
- Hoe betrouwbaar is het oordeel, van 1 tot 10? Geef 0, 1 of 2 punten voor elk onderdeel, met de reden: eerdere verwachtingen die uitkwamen, een model dat je kunt narekenen, eigen onderzoek, op tijd bijgesteld, en onafhankelijkheid met kennis van het bedrijf. Wat je niet kunt beoordelen krijgt 0 punten. De laagste score is 1.
- Wat hebben wij gemist? Noem elke aanname, bron of berekening waarmee mijn model beter wordt, ook als mijn waarde daardoor daalt. Zet ze in de lijst met aanscherpingen: wat, van welke analist, mijn aanname nu, het voorstel en het effect op de modelwaarde. Verander mijn model nog niet.

Sluit elke analist af met een profiel van vijf zinnen: hoe het model werkt, waar het sterk is, waar het zwak is, de score en waarvoor ik deze analist gebruik.

Stap 3, het overzicht en mijn model.
- Zet alle analisten in één tabel: score, oordeel, koersdoel, omzetgroei, marge, waarderingsmethode en de belangrijkste aanname. Welke aanname delen ze, waarover verschillen ze en welk onderwerp uit mijn hefboom noemt niemand?
- Reken elk koersdoel terug naar vandaag. Een koersdoel geldt voor twaalf maanden na de publicatie, tenzij het rapport iets anders zegt. Een doel van december 2026 is dus voor december 2027. Deel het door 1 plus mijn discount rate, tot de macht van het aantal jaren dat nog over is.
- Reken daarna het gewogen gemiddelde van die teruggerekende koersdoelen uit, met de score als gewicht. Tel alleen koersdoelen mee van na de laatste jaar- of halfjaarcijfers, één per huis en in dezelfde valuta. Geef ook het gewone gemiddelde, de hoogste en de laagste, en leg het gewogen gemiddelde naast mijn modelwaarde.
- Loop de lijst met aanscherpingen langs. Kies per punt: aanpassen, zo laten of verder uitzoeken. Onderbouw elke keuze met een bron, en bij zo laten ook waarom mijn model op die manier gebouwd is.
- Wijkt mijn modelwaarde meer dan 20 procent af, verklaar dan het hele verschil per aanname. Verander een aanname als het bewijs van de analisten beter is dan het mijne. Is mijn bewijs beter, dan blijft ze staan en schrijf je op waarom.
- Geef mijn modelwaarde voor en na de voorgestelde aanpassingen. Wacht op mijn akkoord voordat je de forecast verandert.

Sluit elk antwoord af met ### Onbeantwoorde vragen, per groep.

Begin elk antwoord met ## Fase 2: analisten, [naam of onderdeel]
```

De scores, het gewogen koersdoel en de lijst met aanscherpingen staan op het tabblad analisten, met een blok per analist. Heb ik meer dan vijf analisten, dan kopieer ik een blok. Een afwijkend koersdoel bewijst niet dat ik fout zit, want analisten nemen veel van elkaar en van het bestuur over. Ik wil alleen wel kunnen uitleggen waar het verschil vandaan komt. De grens van 20 procent is een richtlijn. Welke informatie ik verzamel staat bij [analistenonderzoek](../Analistenonderzoek.md).

### 3.3 Wat de markt gelooft en mijn onderzoeksvragen

```text
Help mij kiezen waar mijn eigen onderzoek het meest toevoegt. Gebruik de analisten uit fase 2, de hefboom uit fase 0, mijn open vragen en artikelen over het bedrijf van de laatste twaalf maanden. Zeg welke bronnen je niet kon openen. Beantwoord het volgende:
- Wat is het verhaal van de optimisten en wat is het verhaal van de pessimisten? Geef van elk de sterkste versie, met de cijfers die ze gebruiken.
- Wat verwachten analisten per jaar aan omzet, marge en winst per aandeel, en hoe groot is de spreiding? Zet dat naast mijn forecast en naast de groei die de koers inprijst.
- Bij welk cijfer wijk ik het meest af, en wie moet er dan iets verkeerd zien?
- Hoe vaak zaten de verwachtingen er de laatste acht kwartalen naast, en in welke richting?
- Welke aanname neemt iedereen over zonder die te controleren? Leg uit waar je dat ziet.

Stel daarna zes onderzoeksvragen voor. Geef elke vraag 0 tot 2 punten op deze vijf onderdelen: ze raakt een aanname uit de hefboom, niemand heeft haar beantwoord, het antwoord staat in openbare bronnen, het past in vijf uur, en het antwoord kan mijn keuze veranderen.

Werk de beste drie uit:
- de vraag met de maatstaf en de periode;
- mijn verwachting en het tegendeel;
- het document of de bron waar het antwoord kan staan;
- welke uitkomst mij gelijk geeft en welke mij ongelijk geeft;
- wat elke uitkomst met de modelwaarde doet.

Wacht op mijn keuze voordat je verdergaat.

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met ## Fase 3: wat de markt gelooft
```

### 3.4 Bedrijfsmodel van binnen

```text
Help mij uitzoeken waardoor het bedrijf groeit, wat die groei kost en of dat zo kan doorgaan. Het verdienmodel en het omzetmodel staan al in mijn snelle analyse, dus bouw daarop voort. Werk in drie stappen, doe één stap per antwoord en wacht tot ik "verder" typ.

Stap 1, wat veranderde er? Leg drie jaarverslagen naast elkaar: het laatste, dat van drie jaar geleden en het oudste dat ik heb. Lees in een 10-K item 1 en item 7, in een 20-F item 4 en item 5, en in een ander jaarverslag het bestuursverslag. Lees in alle drie ook de toelichtingen over omzet en segmenten.
- Wat veranderde er in hoe het bedrijf zijn klanten, producten, prijzen en strategie beschrijft?
- Welke maatstaven kwamen erbij, verdwenen of kregen een andere definitie?
- Splits de omzetgroei van de laatste vijf jaar in volume, prijs, mix, overnames en valuta. Hoeveel kwam er van bestaande klanten of vestigingen en hoeveel van nieuwe?

Stap 2, wat kost groei? Kies de kleinste eenheid waarmee het bedrijf groeit, zoals een klant, een vestiging, een machine of een contract.
- Wat kost één nieuwe eenheid, wat brengt ze per jaar op na de directe kosten, hoe lang blijft ze en na hoeveel tijd is ze terugverdiend? Laat de berekening zien. Geeft het bedrijf het niet, reken dan met een lage en een hoge schatting.
- Wordt een nieuwe eenheid beter of slechter dan die van drie jaar geleden?
- Waar gaat elke extra 100 aan omzet heen? Vergelijk per kostenpost de stijging van de kosten met de stijging van de omzet over drie jaar.
- Wat is het rendement op het geïnvesteerde kapitaal per jaar, en wat leverde het extra kapitaal van de laatste vijf jaar op?

Stap 3, wat betekent dit voor mijn forecast?
- Welke parameters hangen samen? Denk aan nieuwe vestigingen die klanten weghalen bij bestaande of een lagere prijs die meer volume geeft.
- Hoeveel nieuwe eenheden, investeringen en mensen vraagt mijn forecast, en deed het bedrijf dat ooit eerder in één jaar?
- Waar houdt de groei op, en welke parameter raakt als eerste zijn grens?
- Welke aannames moeten omhoog of omlaag? Leg ze als meerkeuzevragen aan mij voor, met de historie, je voorstel en het effect op de modelwaarde.

Sluit elke stap af met ### Wat opvalt en stap 3 ook met ### Antwoord op mijn onderzoeksvragen en ### Onbeantwoorde vragen, per groep.

Begin elk antwoord met ## Fase 4: bedrijfsmodel, stap [nummer]
```

### 3.5 Markt en concurrenten van buitenaf

```text
Help mij uitzoeken of het bedrijf zijn plek in de markt kan houden. De grootte van de markt en de namen van de concurrenten staan al in mijn snelle analyse. Zoek nu het bewijs buiten het bedrijf. Werk in twee stappen, doe één stap per antwoord en wacht tot ik "verder" typ.

Stap 1, de concurrenten. Lees van drie tot vijf concurrenten het laatste jaarverslag en de laatste call. Lees in een 10-K item 1 en item 7, en in een 20-F item 4.B en item 5.
- Wat schrijven en zeggen zij over dezelfde klanten, prijzen en markt, en waar spreken ze mijn bedrijf tegen?
- Zet alle bedrijven in één tabel over dezelfde vijf jaar: omzetgroei, brutomarge, operationele marge, verkoopkosten en R&D als percentage van de omzet, investeringen, rendement op kapitaal, nettoschuld en P/E. Gebruik hun eigen verslagen en zeg waar IFRS en US GAAP het beeld veranderen.
- Wie won en wie verloor marktaandeel, per jaar, en waardoor?
- Welke concurrent is beter dan mijn bedrijf, en waarom koop ik die niet?

Stap 2, de klanten.
- Waarom kiezen klanten dit bedrijf en waarom gaan ze weg? Zoek beoordelingen, forums en vergelijkingssites, groepeer de klachten en kijk of ze over twee jaar toe- of afnemen.
- Wat betaalt een klant hier en bij de concurrenten voor hetzelfde? Geef prijzen met datum.
- Wat kost overstappen een klant in geld, tijd en gedoe?
- Wat laten leveranciers, partners, vacatures en bezoekcijfers zien over de groei?
- Beschrijf hoe een nieuwe concurrent met veel geld dit bedrijf zou aanvallen. Wat houdt die tegen, en verandert AI dat?
- Klopt het plafond uit mijn snelle analyse nog als je het van onderaf berekent, dus aantal mogelijke klanten maal wat ze uitgeven?
- Wordt de positie sterker, blijft ze gelijk of wordt ze zwakker? Geef drie feiten die niet van het bedrijf zelf komen.

Zeg bij elke bron hoe betrouwbaar die is. Een paar beoordelingen zijn een aanwijzing en nog geen bewijs.

Sluit elke stap af met ### Wat opvalt en stap 2 ook met ### Antwoord op mijn onderzoeksvragen, ### Wat dit verandert in mijn forecast en ### Onbeantwoorde vragen, per groep.

Begin elk antwoord met ## Fase 5: markt en concurrenten, stap [nummer]
```

### 3.6 Alle toelichtingen bij de jaarrekening

```text
Help mij alle toelichtingen (notes) bij de jaarrekening van het laatste jaarverslag te lezen, van de eerste tot de laatste. In een 10-K staan ze in item 8, in een 20-F in item 18 en in een ander jaarverslag achter de jaarrekening. Lees ook de verklaring van de accountant met de kernpunten van de controle, en item 9A van een 10-K of item 15 van een 20-F over de interne controle. Leg het jaarverslag van een jaar en van drie jaar eerder ernaast.

Werk in zes stappen, doe één stap per antwoord en wacht tot ik "verder" typ.

Stap 1, de inhoudsopgave. Geef een lijst van alle toelichtingen met nummer, titel en pagina. Zeg welke er sinds drie jaar bij kwamen of verdwenen. Vat daarna samen wat de accountant het moeilijkst te controleren vond.
Stap 2, de grondslagen, de schattingen, de omzet en de segmenten.
Stap 3, de bezittingen en het werkkapitaal: debiteuren, voorraad, vaste activa, goodwill, immateriële activa, leases en beleggingen.
Stap 4, de financiering: schuld met looptijden en voorwaarden, financiële instrumenten, eigen vermogen, aandelenbeloning en winst per aandeel.
Stap 5, alles wat overblijft: belasting, voorzieningen, rechtszaken, verplichtingen buiten de balans, overnames, dochterbedrijven, verbonden partijen en gebeurtenissen na balansdatum.

Geef in stap 2 tot en met 5 elke toelichting een eigen rij, ook als er niets opvalt, met deze kolommen:
- nummer, titel en pagina;
- wat er staat, in één of twee zinnen;
- het belangrijkste getal, met dat van een jaar eerder;
- wat er in de tekst of de methode veranderde;
- wat het betekent voor omzet, marge, kasstroom, schuld of aantal aandelen;
- de vraag die het oproept.
Werk onder de tabel de drie belangrijkste toelichtingen uit en reken na wat je kunt.

Stap 6, het oordeel. Beantwoord het volgende:
- Waarom verschillen de winst en de vrije kasstroom over tien jaar bij elkaar opgeteld?
- Welke schatting van het bestuur kan de winst het meest veranderen, en hoeveel?
- Welke eenmalige posten komen steeds terug, en wat is de winst als ik ze als gewone kosten zie?
- Welk deel van de investeringen is onderhoud en welk deel is groei?
- Welk deel van de schuld moet binnen twee jaar worden terugbetaald? Zet de looptijden onderaan financials.
- Hoeveel cash is echt vrij? Haal eraf wat geblokkeerd is, van klanten is of vastzit in een land of dochterbedrijf.
- Wat moet het bedrijf de komende vijf jaar per jaar betalen aan schuld, leases en andere verplichtingen?
- Houdt het bedrijf het vol als de omzet twee jaar achter elkaar 20 procent daalt? Reken de kasstroom en de schuldvoorwaarden door.
- Welke punten van de controlelijst op het tabblad rode vlaggen zijn in orde, verdacht of onbekend?

Sluit elke stap af met ### Wat opvalt en stap 6 ook met ### Antwoord op mijn onderzoeksvragen, ### Wat dit verandert in mijn forecast en ### Onbeantwoorde vragen, per groep.

Begin elk antwoord met ## Fase 6: toelichtingen, stap [nummer]
```

### 3.7 Bestuur over vijf jaar

```text
Help mij te beoordelen of ik dit bestuur mijn geld zou toevertrouwen als het morgen een nieuw bedrijf begon. De beloftes en de laatste call staan al in mijn snelle analyse. Gebruik nu de hele reeks. Lees bij een Amerikaans bedrijf de proxy statement (DEF 14A), in een 20-F item 6, 7 en 16E, en in een ander jaarverslag het beloningsverslag. Lees ook de laatste acht calls en de brieven aan aandeelhouders. Werk in twee stappen, doe één stap per antwoord en wacht tot ik "verder" typ.

Stap 1, de daden.
- Zet alle guidance van de laatste vijf jaar in een tabel: datum, wat het bestuur verwachtte, wat het werd en het verschil in procenten. Is het bestuur gemiddeld te voorzichtig of te optimistisch? Reken mijn forecast door met dat gemiddelde verschil.
- Tel de kasstroom van de laatste vijf jaar op en laat zien waar elke 100 heen ging: groei, overnames, inkoop, dividend, schuld of de bankrekening.
- Wat leverde elke overname op tegenover de prijs, en is er later op afgeschreven?
- Tegen welke gemiddelde koers en P/E kocht het bedrijf aandelen in, en hoeveel daarvan verdween weer door nieuwe aandelen voor het personeel?
- Hoe wordt de bonus berekend? Reken de laatste bonus na en zeg welk gedrag deze regels belonen.
- Wat kochten en verkochten bestuurders in drie jaar, tegen welke koers, welk deel van hun bezit en volgens een vast plan of niet?
- Wie vertrok er, vooral bij financiën en controle? Wie in de raad kan de CEO echt tegenspreken?
- Welke transacties waren er met verbonden partijen?

Stap 2, de taal. Lees de acht calls op volgorde en vergelijk elke spreker met zijn eigen eerdere uitspraken.
- Welke doelen werden vager, schoven op of verdwenen, en in welke call gebeurde dat?
- Welke vragen kregen geen duidelijk antwoord? Zet de vraag, het antwoord en het ontbrekende getal naast elkaar.
- Welke woorden komen erbij als het slechter gaat, en welke uitleg verschoof van eigen keuzes naar de omstandigheden?
- Pas het metamodel uit NLP toe op de vijf belangrijkste uitspraken: wie precies, hoeveel, wanneer en vergeleken waarmee?
- Wat laten de cijfers van een of twee kwartalen later zien bij elke observatie?
Een taalobservatie is een aanleiding om in de cijfers te zoeken en bewijst geen bedoeling. Geef het citaat van maximaal twintig woorden, de spreker en de datum.

Geef daarna antwoord op de hoofdvraag, met de drie feiten die het dragen en het sterkste feit dat ertegen pleit. Zeg ook of ik de guidance in mijn forecast kan gebruiken.

Sluit af met ### Antwoord op mijn onderzoeksvragen, ### Wat dit verandert in mijn forecast, ### Vragen aan het management en ### Onbeantwoorde vragen, per groep.

Begin elk antwoord met ## Fase 7: bestuur, stap [nummer]
```

### 3.8 Risico's en tegenbewijs

```text
Help mij alle risico's te lezen die het bedrijf zelf meldt en daarna mijn eigen idee aan te vallen. Werk in twee stappen, doe één stap per antwoord en wacht tot ik "verder" typ.

Stap 1, de risicohoofdstukken. Lees ze helemaal:
- in een 10-K item 1A over de risico's, item 1C over cyberveiligheid, item 3 over rechtszaken en item 7A over rente, valuta en andere marktrisico's;
- in een 20-F item 3.D over de risico's, item 8.A over rechtszaken, item 11 over marktrisico's en item 16K over cyberveiligheid;
- in een ander jaarverslag het hoofdstuk over risico's en de toelichtingen over financiële risico's en voorwaardelijke verplichtingen.
Leg het jaarverslag van een jaar en van vijf jaar eerder ernaast, en de risicohoofdstukken van twee concurrenten. Kijk ook of een later kwartaalbericht de risico's wijzigt.

Beantwoord het volgende:
- Welke risico's zijn nieuw, verdwenen, langer geworden of naar voren geschoven? Geef de oude en de nieuwe tekst kort naast elkaar.
- Welk risico veranderde van iets wat kan gebeuren in iets wat al is gebeurd?
- Welke risico's horen echt bij dit bedrijf en welke staan in elk verslag? Werk alleen de eerste groep uit.
- Welk risico noemen concurrenten wel en dit bedrijf niet?
- Welk risico uit fase 1 tot en met 7 staat helemaal niet in het verslag?
Zet de tien belangrijkste risico's in een tabel: het risico, item en pagina, wat er sinds vorig jaar veranderde, hoe het de omzet, marge, kasstroom of financiering raakt, het eerste signaal en waar ik dat signaal vind.

Stap 2, het tegenbewijs.
- Schrijf het sterkste rapport van één pagina tegen dit aandeel, zoals een belegger die short zit het zou schrijven, met alleen echte cijfers en bronnen.
- Welke feiten uit fase 0 tot en met 7 spreken mijn forecast tegen, en wat deed ik daarmee?
- Reken de drie zwaarste risico's door in mijn model. Wat blijft er over van de modelwaarde als er één gebeurt, en wat als de twee die elkaar versterken samen gebeuren?
- Kan een van deze risico's het bedrijf laten omvallen of de aandeelhouder sterk laten verwateren?
- Wat zit al in de koers? Vergelijk de schade met de groei die de koers inprijst.
- Kloppen de signalen en drempels uit de pre-mortem nog? Stel verbeteringen voor.
- Wat is nu het antwoord op elk van mijn onderzoeksvragen, met het bewijs en hoe zeker dat is?

Geef daarna je voorstel: doorgaan naar de waardering of stoppen, met de reden.

Sluit af met ### Wat dit verandert in mijn forecast en ### Onbeantwoorde vragen, per groep.

Begin elk antwoord met ## Fase 8: risico's, stap [nummer]
```

### 3.9 Waarderen

De regels en een volledig rekenvoorbeeld staan in [hoofdstuk 6](../../02-Manifesto/06-DCF-Model.md).

```text
Help mij het bedrijf te waarderen met het winstmodel uit hoofdstuk 6 van de methode, met de forecast die ik in fase 4 tot en met 8 verbeterde. Werk in vier stappen, doe één stap per antwoord en wacht tot ik "verder" typ. Laat bij elke uitkomst de berekening zien en werk op het tabblad scenario's.

Stap 1, het middenscenario. De tien jaren komen uit mijn forecast in financials. Geef eerst per aanname de grenzen: de eigen historie, de guidance met het gemiddelde verschil uit fase 7, het plafond en de beste volwassen concurrent. Stel daarna voor jaar 1 tot en met 10 voor: de omzet, de nettowinstmarge, de kasstroomconversie en het aantal aandelen.
- Onderbouw de conversie met de investeringen, de afschrijvingen en het werkkapitaal die bij de groei horen.
- Tel inkoop van eigen aandelen één keer. Laat je het aantal aandelen dalen, haal het geld voor de inkoop dan van de kasstroom af.
- Zet elke aanname die afwijkt van mijn snelle analyse in een tabel: oud, nieuw, de reden en het effect op de waarde.

Stap 2, tegenvallend en gunstig. Verander vooral de aannames die de waarde dragen. Het tegenvallende scenario beschrijft wat er gebeurt als het belangrijkste risico uit fase 8 uitkomt, en het gunstige wat er gebeurt als mijn onderzoeksvragen goed uitvallen. Schrijf per scenario drie zinnen over wat er dan in het bedrijf gebeurt, en controleer of groei, marge en investeringen bij elkaar passen.

Stap 3, discount rate en exit P/E.
- Stel één discount rate tussen 8 en 12 procent voor alle drie de scenario's voor en noem de risico's die nog niet in de scenario's zitten.
- Geef het laagste, het middelste en het hoogste punt van de eigen P/E over vijf tot tien jaar, en de P/E van volwassen concurrenten met een groei zoals die van jaar 10.
- Reken per scenario de P/E uit die bij Gordon Growth hoort, met 2 procent groei. Stel een exit P/E voor en leg het verschil uit.

Stap 4, de uitkomst.
- Geef per scenario de waarde per aandeel, het rendement per jaar bij de huidige koers en het deel dat uit de eindwaarde komt.
- Geef de waarde bij vijf exit P/E's en vijf discount rates in één tabel.
- Welke omzetgroei en welke marge prijst de koers in, als je de rest gelijk houdt?
- Hoeveel lager wordt het rendement als de P/E in tien jaar daalt naar je exit P/E, en hoeveel komt er van groei en van uitgekeerde kasstroom?
- Leg uit waarom het midden afwijkt van de modelwaarde uit de snelle analyse.
- Welke ene aanname draagt de uitkomst, en bij welke waarde haal ik mijn rendementseis niet meer?

Sluit elke stap af met ### Wat opvalt en ### Vragen aan jou: meerkeuzevragen met je eigen voorstel. De waarde is de uitkomst van mijn aannames op deze datum.

Begin elk antwoord met ## Fase 9: waardering, stap [nummer]
```

### 3.10 Model controleren

Deze prompt gebruik ik in een nieuw gesprek met alleen mijn werkboek, de verslagen en de projectinstructie. Het model kent dan mijn redenering niet en kijkt met een frisse blik.

```text
Controleer mijn werkboek van [bedrijf] ([ticker]) als kritische tweede lezer. Ik wil weten waar ik fout zit. Beantwoord het volgende:
- Kloppen omzet, winst, vrije kasstroom, koers, aantal aandelen en nettoschuld met het verslag? Geef per cijfer de pagina en het verschil.
- Klopt de techniek? Loop deze punten langs: jaar 0 en tien perioden, eenheden en valuta, leases, de eindwaarde op de winst van jaar 10, een discount rate boven de duurzame groei, en cash, aandelenbeloning en inkoop die elk één keer meetellen.
- Reken het middenscenario zelf na, los van mijn formules. Kom je op dezelfde waarde en hetzelfde rendement?
- Welke aannames zijn voorzichtig, redelijk of optimistisch? Vergelijk elke aanname met de historie, het plafond en volwassen concurrenten. Hoeveel bedrijven van deze grootte haalden deze groei tien jaar lang?
- Passen de aannames bij elkaar? Kijk of de groei met deze investeringen kan, en of de marge past bij de concurrentie die ik beschrijf.
- Wat ontbreekt er in mijn scenario's?
- Wat is het sterkste argument dat mijn waarde te hoog is, en wat is het sterkste argument dat ze te laag is?

Zet je bevindingen op volgorde van effect op de waarde, met wat je hebt nagerekend en wat je niet kon controleren. Verander pas iets na mijn akkoord.

Begin je antwoord met ## Fase 10: modelcontrole
```

### 3.11 Koopzone en besluit

```text
Help mij mijn besluit over het bedrijf voor te bereiden. Gebruik alle fasen en de modelcontrole. Beantwoord het volgende:
- Wat dacht ik na de snelle analyse, wat weet ik nu en welk bewijs veranderde mijn beeld het meest?
- Wat is de uitkomst van de tien checks en zes vragen, nu met bewijs? Noem per check de bron en wat er veranderde. De uitleg staat op https://github.com/keesvanwanrooij/belegger-kees-methode/blob/main/03-Analyseproces/Bijlagen/02-NoGo-Checks.md.
- Welke scores van 1 tot 10 stel je voor bij kwaliteit en prijs, met de feiten erachter?
- Bij welke koers haalt het tegenvallende scenario mijn rendementseis van [percentage], en bij welke koers het middenscenario? Daartussen ligt mijn koopzone. Waar staat de koers nu?
- Hoeveel kan ik verliezen in het tegenvallende scenario, en is het rendement in het midden dat waard?
- Hoe staat dit aandeel naast de beste drie andere namen in mijn universum?
- Wat moet er waar zijn om te kopen? Geef maximaal vijf voorwaarden die ik kan controleren.
- Welk cijfer volg ik, bij welke drempel klopt mijn idee niet meer en wanneer komt het volgende bericht?
- Wat pleit voor kopen, voor de watchlist en voor stoppen?

Schrijf mijn idee op in vijf zinnen, zo dat ik het over een jaar kan controleren. Vul daarna het tabblad besluit en de regel voor mijn universum in als voorstel. De keuze maak ik zelf.

Sluit af met ### Onbeantwoorde vragen, per groep.

Begin je antwoord met ## Fase 11: koopzone en besluit
```

## Stap 5 en 6. Universum en posities

### 5.1 Nieuws

```text
Help mij met een nieuwsoverzicht over [datum tot datum] voor de sectoren [lijst] en de bedrijven [lijst met tickers]. Ik wil de gebeurtenissen die ertoe doen, in elke regio en sector: politiek, technologie, regelgeving, grondstoffen en consumentengedrag. De macro alleen als die iets verandert. Noem de datum van de gebeurtenis en de datum van publicatie apart, en houd het tussen 800 en 1.500 woorden. Beantwoord het volgende:
- Wat zijn de drie tot vijf belangrijkste gebeurtenissen, met bron? Zeg per gebeurtenis wat er gebeurde, waarom het ertoe doet, wie wint en wie verliest, en wat het betekent over drie tot vijf jaar.
- Wat verschoof er per regio en sector?
- Welke bedrijven op mijn lijst worden geraakt, en welke aanname of welk signaal in mijn dossier moet ik opnieuw bekijken? Is er niets, zeg dat dan.
- Welke bronnen kon je wel en niet doorzoeken?

Begin je antwoord met # Nieuws, [periode]
```

## Stap 7. Rapporteren

Een rapport of blog is een bijproduct van mijn beslissing. Een outline van vragen maakt het schrijven makkelijker dan een outline van trefwoorden.

### 7.1 Rapport voorbereiden

```text
Help mij mijn dossier van [bedrijf] ([ticker]) om te zetten in een outline van vragen die ik zelf beantwoord. Dit is mijn dossier: [werkboek, notities en conclusies]. Mijn conclusie is [twee zinnen] en mijn belangrijkste onzekerheid is [onzekerheid]. Gebruik alleen wat in mijn dossier staat, en volg de opbouw uit hoofdstuk 9 van de methode. Beantwoord het volgende:
- Welke koers en datum, welk aantal aandelen, welke definities en welke boekjaren gebruikt elk hoofdstuk?
- Hoeveel woorden krijgt elk hoofdstuk, en welke twee tot vier vragen beantwoordt elke alinea, met de feiten eronder (cijfer, bron en periode)? Wat kan ik weglaten?
- Wat houdt publicatie nog tegen? Denk aan een bewering zonder bron, een cijfer dat ik moet controleren, of een ontbrekende positieverklaring of correctie.
- Welke drie dingen moet de lezer onthouden? Ik herschrijf ze zelf.

Begin je antwoord met # Outline: [bedrijf] ([ticker])
```

### 7.2 Tweede lezer

```text
Help mij mijn concept over [bedrijf] ([ticker]) te verbeteren als kritische redacteur, en vergelijk het met mijn werkboek. Verwijs naar alinea's op nummer en citeer maximaal vijf woorden. De tekst blijft van mij, dus beschrijf wat er mis is en waarom. Beantwoord het volgende:
- Wat is de conclusie zoals jij die begrijpt, in één regel?
- Klopt elk cijfer met het werkboek en de bron? Kijk eerst naar verschillen tussen hoofdstukken, verkeerde perioden en verwisselde ondernemings- en aandelenwaarde.
- Wat zijn de maximaal acht belangrijkste inhoudelijke punten, op volgorde van belang? Denk aan feitelijke fouten, verkeerd toegeschreven citaten, een zwak tegenargument of een conclusie die niet uit de tekst volgt.
- Zijn de zeven punten van de publicatiecontrole in orde of nog open?

Begin je antwoord met # Tweede lezing: [bedrijf] ([ticker])
```

## Hoe ik de prompts bijhoud

Na elk gebruik schrijf ik in mijn werkmap op wat werkte en wat niet, en wat ik aan de prompt heb veranderd. Een antwoord dat goed was, maakt de prompt nog niet foutloos. Verandert mijn methode, dan pas ik eerst het hoofdstuk aan en daarna de prompt.

De content op Belegger Kees is uitsluitend bedoeld voor educatieve doeleinden en vormt geen persoonlijk beleggingsadvies. Beleggen brengt risico's met zich mee. De waarde van beleggingen kan fluctueren en je kunt je inleg verliezen. Resultaten uit het verleden bieden geen garantie voor de toekomst. Raadpleeg een erkende financieel adviseur voor advies op maat. Belegger Kees is geen geregistreerde beleggingsonderneming bij de AFM.

## Verder lezen

[AI-prompts](README.md) · [Hoofdstuk 10: AI-werkwijze](../../02-Manifesto/10-AI-Werkwijze.md) · [Analyseproces](../../03-Analyseproces/README.md) · [Analistenonderzoek](../Analistenonderzoek.md) · [Tien checks en zes vragen](../../03-Analyseproces/Bijlagen/02-NoGo-Checks.md)

---

Bijgewerkt: 24 december 2026. Auteur: Kees van Wanrooij, Belegger Kees. Status: Openbare werkversie; ik verbeter deze methode door haar te gebruiken en helder uit te leggen.
