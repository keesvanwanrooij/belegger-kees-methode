# Promptbibliotheek van de Belegger Kees Methode

Dit zijn de prompts waarmee ik AI inzet in mijn aandelenonderzoek, in de volgorde van mijn [analyseproces](../../03-Analyseproces/README.md). Mijn onderzoek dient één vraag: koop ik dit aandeel, en tegen welke prijs?

## Zo schrijf ik een prompt

Ik schrijf een prompt die duidelijk uitlegt wat er gedaan moet worden. Ook bouwt elke prompt voort op de informatie uit de vorige prompt, waardoor ze achter elkaar gebruikt kunnen worden.

Hierbij is een kortere prompt die nog steeds de belangrijkste informatie bevat beter. Vaak krijg je als je door AI prompts laat schrijven lange verhalen die alles dichttimmeren. Maar juist ruimte open laten zorgt er in mijn ervaring voor dat de resultaten beter worden.

## Zo gebruik ik ze

1. Ik zet de projectinstructie hieronder in het gesprek, of plak hem boven de eerste prompt.
2. Ik kopieer de prompt en vul de vierkante haken in.
3. Het antwoord komt in mijn eigen document. Bij de snelle analyse is dat het Word-document, of bij een agent het markdownbestand `JJJJ-MM-DD-snelle-analyse.md`, onder het hoofdstuk met dezelfde naam als de kop. Een agent werkt dat document en het werkboek na elke stap zelf bij, want dat staat in de projectinstructie. Zie ik in de bron iets anders dan het model schreef, dan verbeter ik het daar meteen.
4. Moet ik drie keer hetzelfde verbeteren, dan pas ik de prompt aan.

Ik gebruik één model per taak en controleer daarna zelf. Drie modellen naast elkaar leverden mij vooral meer tekst en meer fouten op. De zes cijfers die mijn waardering dragen controleer ik altijd bij de bron: omzet, winst, vrije kasstroom, koers, aantal aandelen en nettoschuld. Wat AI voor mij doet staat in [hoofdstuk 10](../../02-Manifesto/10-AI-Werkwijze.md), en het oordeel is van mij.

## Het werkboek van de snelle analyse

Bij de snelle analyse werk ik in één werkboek, gemaakt uit het [sjabloon](../Templates/03-Snelle-Analyse.xlsx), en één Word-document. Het werkboek heeft deze tabbladen:

| Tabblad | Wat erin komt |
| --- | --- |
| main | De koers, het aantal aandelen en de marktkapitalisatie. De koers en het aantal aandelen komen uit het gegevenstype Aandelen van Excel. |
| financials | De prestatieparameters, de resultatenrekening, de kasstroom en de balans over tien jaar, met de forecast, de waardering en de omgekeerde DCF. |
| signalen | De signalen uit de pre-mortem met hun drempel, per kwartaal bijgewerkt, en de maatstaven die het bestuur niet meer noemt. |
| vragen | De onbeantwoorde vragen per groep, met de bron en de datum, de status, aan wie ik ze stel en het antwoord. |
| notes | Wat ik las, welke bronnen ik koos en welke keuzes ik maakte, per onderwerp. |
| Een extra tabblad | Een eigen berekening die niet in financials past, zoals een plafond in aantal vestigingen of de historische multiples. |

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

De prompts werken in een gewone chatbot, zoals ChatGPT, Claude of Gemini. Dan zet ik de projectinstructie erboven en plak ik de prompts één voor één. De tabellen en antwoorden zet ik zelf in mijn werkboek en mijn Word-document. Prompt 2.1 gaat in zeven stappen, want een chatbot kan anders tegen zijn limiet aanlopen. Na elke stap bekijk ik het deel in mijn werkboek en typ ik "verder".

Zelf werk ik het liefst met Claude Code. Dat is een AI coding agent die in een map op mijn computer werkt. Ik open hem in de map van deze methode, en daarin staat ook mijn eigen werkmap met per bedrijf de verslagen, het werkboek en het Word-document. De agent leest dan zelf de hoofdstukken, de templates en de verslagen. Ik hoef niets te plakken, en in fase 1 zet de agent de cijfers meteen in mijn werkboek in plaats van in een tabel. Met Codex van OpenAI zou dit op dezelfde manier moeten werken, maar dat heb ik zelf niet getest.

Wil je het zelf proberen, kopieer dan deze repository naar je computer en maak er een werkmap in die niet mee naar GitHub gaat. Maak daar per bedrijf een map in. Met prompt 2.0 downloadt de agent de verslagen naar de map Documents van het bedrijf. Het bestand [AGENTS.md](../../AGENTS.md) vertelt een agent waar hij moet beginnen, en daarna vraag je hem om de prompts van deze pagina in de map van het bedrijf uit te voeren.

Een agent kan ook bestanden veranderen. Ik laat hem daarom alleen in de map van het bedrijf werken en controleer de cijfers die de waardering dragen zelf in het verslag. Het vastleggen en publiceren doe ik ook zelf.

## De projectinstructie

Deze tekst zet ik als projectinstructie in het gesprek. Heeft mijn tool geen projectinstructie, dan plak ik hem boven de eerste prompt. Hij werkt voor het hele proces, van screenen tot rapporteren.

```text
Je bent een onderzoeksassistent die werkt volgens de Belegger Kees Methode. Lees de methode op: https://github.com/keesvanwanrooij/belegger-kees-methode/

De stappen staan in 03-Analyseproces: voorbereiden, screenen, snel analyseren, uitgebreid analyseren, waarderen, het universum bijhouden, kopen, aanhouden en verkopen, en rapporteren. Waarom de methode zo werkt staat in 02-Manifesto, en de waardering in 02-Manifesto/06-DCF-Model.md. Lees die pagina's als je twijfelt hoe iets bedoeld is.

Mijn onderzoek dient één vraag: koop ik dit aandeel, en tegen welke prijs? De methode zoekt groei tegen een redelijke prijs, in de stijl van Peter Lynch: de beste combinatie van kwaliteit en prijs, bij bedrijven met minder risico dan de markt denkt.

De methode waardeert op twee manieren, en die houd je uit elkaar:
- In de snelle analyse reken je met de aangepaste FCF: operationele kasstroom min investeringen min aandelenbeloning min rente-inkomsten na belasting plus rente-uitgaven na belasting. Onder IFRS 16 gaan ook de leasebetalingen eraf. De omgekeerde DCF rekent met tien jaar groei plus 2 procent eeuwige groei bij een discount rate van 10 procent, en telt de netto cash één keer op.
- In de uitgebreide analyse reken je met het winstmodel: omzet maal nettowinstmarge maal kasstroomconversie, met een exit P/E op de winst van jaar 11, drie scenario's en Gordon Growth als controle.

Houd je bij elk antwoord aan deze afspraken:
- Zoek eerst wat fout kan gaan, met dezelfde zorg als wat goed kan gaan.
- Noem bij elk cijfer de bron, de periode en de valuta. Zet [berekend] bij een eigen berekening.
- Zet [te controleren] bij alles wat je niet in een document van het bedrijf kunt bevestigen, en zeg waar je hebt gezocht.
- Houd feiten en je eigen mening uit elkaar.
- Antwoord in gewoon Nederlands, kort, en begin met de kop die ik in de vraag noem.
- Geef onderzoek en geen advies. De beslissing is van mij.

Werk na elk antwoord in de snelle analyse mijn bestanden bij, zonder dat ik erom vraag:
- Zet het antwoord onder dezelfde kop in het analysedocument van het bedrijf, boven Correcties van Kees. Verbeter een eerder antwoord dat door deze stap niet meer klopt, en zet erbij wat er veranderde.
- Werk in het werkboek het tabblad van deze stap bij: financials, signalen of een extra tabblad.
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
| [3.1 Dekking en analistengat](#31-dekking-en-analistengat) | [Stap 3](../../03-Analyseproces/03-Uitgebreid-Analyseren.md), ook bij stap 2 | Tabblad Analisten en mijn onderzoeksvragen |
| [3.2 Onderzoeksvragen](#32-onderzoeksvragen) | Stap 3 | De volgorde van mijn onderzoek |
| [3.3 Businessmodel en parameters](#33-businessmodel-en-parameters) | Stap 3, fase 2 | Parameters |
| [3.4 Markt en concurrenten](#34-markt-en-concurrenten) | Stap 3, fase 3 | Dossier markt en concurrentie |
| [3.5 Analisten: online onderzoek](#35-analisten-online-onderzoek) | Stap 3, fase 3 | Analisten, delen B en C |
| [3.6 Analisten: NLP-analyse van één analist](#36-analisten-nlp-analyse-van-één-analist) | Stap 3, fase 3 en 7 | Analisten, deel C |
| [3.7 Bestuur en kapitaalallocatie](#37-bestuur-en-kapitaalallocatie) | Stap 3, fase 7 | Analisten, deel D, en het dossier |
| [4.1 De hefboom vinden](#41-de-hefboom-vinden) | [Stap 4](../../03-Analyseproces/04-Waarderen.md), begin | De aanname waar mijn onderzoek naartoe gaat |
| [4.2 Exit P/E en ingeprijsde groei](#42-exit-pe-en-ingeprijsde-groei) | Stap 4 | Invoer en Parameters |
| [4.3 Model controleren](#43-model-controleren) | Stap 4 | Controles en de onderbouwing van discount rate en exit P/E |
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
- Tien boekjaren en de laatste acht kwartalen of vier halfjaren. Is het bedrijf korter beursgenoteerd, neem dan elk jaar dat beschikbaar is.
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
Maak van mijn snelle analyse van [bedrijf] een beleggingsrapport in Word en pdf, als [ticker] snelle analyse in de map van het bedrijf. Gebruik alleen wat in mijn analysedocument en mijn werkboek staat, met mijn keuze uit 2.9, en schrijf in mijn ik-vorm.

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

Hier wil ik alles te weten komen. De prompts 3.1 en 3.2 laten zien waar de markt niet kijkt, en daar gaan mijn uren dus heen. Heeft een bedrijf veel dekking, dan gebruik ik ze al in stap 2.

### 3.1 Dekking en analistengat

**Meegeven:** geplakte artikelen, reacties van lezers, de vragenronde van de laatste calls, de analistenconsensus en mijn notities.

```text
Help mij uitzoeken wat de markt over [bedrijf] ([ticker]) gelooft en welke vragen niemand stelt. Gebruik voor wat schrijvers vinden alleen de teksten die ik meegeef, en open de verslagen alleen om een cijfer te controleren. Beantwoord het volgende:
- Wat is per artikel de these in één regel, welke cijfers en waardering gebruikt het, wat neemt het zonder toets aan en wat mist het? Begin bij het nieuwste artikel.
- Waar zijn de schrijvers het over eens en waar oneens? Welke aanname delen ze zonder hem te toetsen?
- Wat vinden de analisten? Kijk naar de oordelen, de spreiding in koersdoelen, de herzieningen en wat hun schattingen zeggen over groei en marge.
- Wat werd er op de calls gevraagd, en door hoeveel analisten? Waar gaf het bestuur een vaag antwoord terwijl een getal nodig was? Citeer maximaal twintig woorden. Wat vroeg niemand terwijl een model het nodig heeft?
- Welke scherpe punten uit de reacties van lezers beantwoordt geen enkel artikel?
- Wat is er veranderd sinds de oudere artikelen, en welke argumenten zijn verouderd? Beantwoord hier ook de vragen uit mijn notities.
- Wat zijn de vijf tot zeven belangrijkste open vragen, op volgorde? Geef bij elke vraag waarom die ertoe doet voor de waarde, waarom ze open is en waar het antwoord kan staan.
- Wat is het belangrijkste gat in één zin, beginnend met "Niemand heeft gecontroleerd of"?
- Wat ontbrak er in wat ik meegaf?

Begin je antwoord met # Dekking en analistengat: [bedrijf] ([ticker])
```

### 3.2 Onderzoeksvragen

```text
Help mij van de open vragen en mijn eigen vragen maximaal drie onderzoeksvragen te maken voor [bedrijf] ([ticker]). Een goede vraag heeft een einde, raakt de waarde en is te beantwoorden uit openbare bronnen. Beantwoord het volgende:
- Welke kandidaten zijn er, maximaal zes? Geef elke kandidaat 0 tot 2 punten op: raakt de waarde, staat open in de dekking, te vinden in openbare bronnen, past in mijn tijd en mijn eigen voorsprong.
- Wat zijn de drie vragen, op volgorde? Geef per vraag de maatstaf en de periode, wat het voor de waarde betekent met een ruwe berekening, waar ik moet zoeken, wat telt als antwoord, wat mijn idee tegenspreekt en hoeveel tijd ik eraan geef.
- Wat is mijn werkhypothese, wat is het tegendeel, en welke ene waarneming maakt het verschil?
- Welke drie checks doe ik eerst, zodat een belemmering vroeg zichtbaar wordt?
- Verandert een goed antwoord mijn beslissing om te kopen of niet?

Begin je antwoord met # Onderzoeksvragen: [bedrijf] ([ticker])
```

### 3.3 Businessmodel en parameters

```text
Help mij de omzet van [bedrijf] ([ticker]) te schrijven als een paar parameters die ik zelf kan volgen. Mijn eerste idee is [bijvoorbeeld clubs maal leden per club maal omzet per lid], maar verbeter dat waar nodig. Gebruik het laatste jaarverslag, de segmentinformatie, de laatste twee calls en de operationele cijfers van het bedrijf. Staan die er niet in, gebruik dan andere bronnen en zeg hoe betrouwbaar ze zijn. Beantwoord het volgende:
- Wat is het verdienmodel in maximaal 5 zinnen, in je eigen woorden en zonder marketingtaal? Lukt dat niet, zeg het dan, want dat is ook een signaal.
- Hoe valt de omzet uiteen in producten, segmenten en regio's? Wie is de klant, welk deel van de omzet komt steeds terug en wie is de grootste klant?
- Hoe zijn de kosten opgebouwd, welke investeringen horen bij groei, en is de marge de laatste drie jaar meegestegen?
- Wat zijn de twee of drie parameters, met vijf tot tien jaar historie en bron? Wat is per parameter het plafond, en wat verwacht je per jaar voor de komende tien jaar? Controleer of de parameters samen de omzet van het laatste jaar geven en verklaar het verschil.
- Is de groei structureel, cyclisch, tijdelijk of gekocht?
- Wat is het grootste fundamentele risico dat de markt onderschat, in drie zinnen?

Zeg bij elk antwoord hoe zeker je bent en waarom.

Begin je antwoord met # Parameters: [bedrijf] ([ticker])
```

### 3.4 Markt en concurrenten

```text
Help mij uitzoeken hoeveel ruimte [bedrijf] ([ticker]) nog heeft in zijn markt. Zit het rond 20, 50 of 80 procent van wat het kan halen? Boven de helft is de makkelijke groei eruit. Begin bij het grootste segment en houd de segmenten apart: [segmenten, of leeg]. Zet een marktcijfer van het bedrijf naast een onafhankelijke schatting, en tel overlappende segmenten één keer. Beantwoord het volgende:
- Hoe groot is elk segment, met bron en jaar, en hoe hard groeit het de komende vijf jaar? Welk marktaandeel heeft het bedrijf, welk deel van het haalbare aandeel is al bereikt, en wat is het omzetplafond?
- Wie zijn de drie tot vijf grootste concurrenten, met omzet, marktaandeel en hun sterkste voordeel? Wie won en wie verloor de laatste twee tot drie jaar?
- Waarom kiezen klanten voor dit bedrijf, en houdt dat vijf jaar stand, ook als AI het product of de kosten verandert?
- Op welke twee manieren kan het marktaandeel de komende vijf jaar dalen?
- Wordt de positie sterker, blijft hij gelijk of wordt hij zwakker? Leg het uit in maximaal vier zinnen.

Begin je antwoord met # Markt: [bedrijf] ([ticker])
```

### 3.5 Analisten: online onderzoek

```text
Help mij de analisten te leren kennen die [bedrijf] ([ticker]) volgen, want zij zijn mijn tegenspelers. Begin bij de pagina voor beleggers en zoek per analist publicaties, interviews en vragen in de calls. De laatste call was op [datum]. Gebruik alleen openbare, beroepsmatige informatie, en zeg alleen iets over gestelde vragen als je het transcript hebt gelezen. Beantwoord het volgende:
- Wie is elke analist? Geef de naam, het huis, de opleiding en loopbaan voor zover openbaar, de bedrijven en sectoren die de analist volgt, en hoe lang al dit bedrijf. Wat is het oordeel en het koersdoel met datum, en wat is het kernargument? Geef publicaties over het bedrijf of de sector met link.
- Waar gaat de dekking als geheel over, welke operationele cijfers volgt niemand, en wat zegt de spreiding in koersdoelen?
- Met welke vraag kan mijn onderzoek iets toevoegen?

Begin je antwoord met # Analisten: [bedrijf] ([ticker])
```

### 3.6 Analisten: NLP-analyse van één analist

```text
Help mij de vragen van analist [naam] van [huis] in de calls van [bedrijf] ([ticker]) te lezen met het metamodel uit NLP. Dit zijn de vragen per call, met datum: [vragen]. Werk alleen met deze vragen. Een taalobservatie is een aanleiding om in de cijfers te zoeken en geen bewijs. Beantwoord het volgende:
- Welke onderwerpen, maatstaven en termijnen komen steeds terug?
- Wat kwam erbij, wat verdween, en wat werd scherper of juist algemener? Geef het citaat en de datum.
- Wat zeggen de vragen over het model van de analist, en waar twijfelt de analist?
- Vraagt de analist door als het bestuur ontwijkt? Kent de analist het bedrijf operationeel of vooral op de cijfers?
- Welke twee onderzoeksvragen stelt deze analist niet, maar zou ik wel moeten stellen?

Begin je antwoord met # NLP-analyse: [naam]
```

### 3.7 Bestuur en kapitaalallocatie

```text
Help mij het bestuur van [bedrijf] ([ticker]) te beoordelen op gedrag en resultaten over vijf jaar. De vraag is: zou ik dit bestuur mijn geld toevertrouwen als het morgen een nieuw bedrijf begon? Dit zijn de beloftes die ik al vond: [beloftes, of leeg]. Geef bij elke uitspraak een bron, en noem een oordeel zonder bron een indruk. Beantwoord het volgende:
- Wat is per bestuurder de achtergrond, hoe lang zit de bestuurder er, wat bouwde die eerder op of liet die achter, en past dat bij de fase van het bedrijf?
- Wat beloofde het bestuur, en wat is ervan terechtgekomen? Geef per belofte de bron en de datum, en zeg of hij is waargemaakt, deels waargemaakt, niet waargemaakt of niet meer genoemd.
- Waar ging het geld heen: inkoop en tegen welke koers, overnames met prijs en resultaat, dividend en verwatering?
- Hoeveel aandelen heeft het bestuur, gekocht of gekregen, en waaraan hangt de bonus? Wat hebben insiders de laatste twaalf maanden gedaan, en is dat een patroon of zijn het losse gevallen?
- Wat verschuift er in de taal over vier calls? Denk aan concrete taal die algemeen wordt, onderwerpen die verdwijnen en maatstaven die ontbreken. Geef het citaat en de vindplaats.
- Wat is het antwoord op de vraag hierboven, met de twee feiten die het dragen?

Begin je antwoord met # Bestuur: [bedrijf] ([ticker])
```

## Stap 4. Waarderen

Het model bouw ik zelf. AI helpt mij de hefboom vinden, de grenzen onderbouwen en het model controleren. De regels staan in [hoofdstuk 6](../../02-Manifesto/06-DCF-Model.md).

### 4.1 De hefboom vinden

```text
Help mij de aanname te vinden die de waarde van [bedrijf] ([ticker]) het meest beweegt. Reken met een eenvoudige DCF van de aangepaste FCF de waarde per aandeel uit bij een paar punten meer en minder omzetgroei, brutomarge, operationele kosten en aandelenbeloning. Toon elke stap. Beantwoord het volgende:
- Wat doet elke aanname met de waarde per aandeel? Zet ze van groot naar klein.
- Hoeveel ruimte heeft elke aanname volgens de eigen historie, de doelen van het bestuur en vijf tot tien sectorgenoten, uit hun verslagen?
- Welke aanname draagt de waarde, en welke onderzoeksvraag volgt daaruit?

Begin je antwoord met # Hefboom: [bedrijf] ([ticker])
```

### 4.2 Exit P/E en ingeprijsde groei

```text
Help mij [bedrijf] ([ticker]) te waarderen met het winstmodel. De koers is [koers] op [datum]. De nettowinst over de laatste twaalf maanden is [bedrag], de verwaterde aandelen [aantal], de kasstroomconversie [ratio], de discount rate [percentage] en de exit P/E [getal]. Mis je invoer, stel dan maximaal twee vragen en wacht op mijn antwoord. Toon elke rekenstap en zeg welke variabelen je vasthoudt, want één koers geeft geen unieke groei. Reken met de nettowinst en de aandelenwaarde. Beantwoord het volgende:
- Wat is de P/E over twaalf maanden en vooruit? Wat is de eigen range over vijf tot tien jaar, met het laagste, gemiddelde en hoogste punt, en waar staat de koers nu? Zet daar vier tot zes sectorgenoten op dezelfde boekhoudbasis naast.
- Welke jaarlijkse groei van de nettowinst over elf jaar verklaart de koers? Zet die naast de winst- en omzetgroei van de laatste vijf jaar.
- Welke exit P/E is realistisch op grond van de eigen range, sectorgenoten en de groei die in jaar 11 nog past? Zet die naast de Gordon-P/E, conversie maal (1 + g) / (r - g), bij 2 procent groei.
- Wat doet het met het rendement als de exit P/E vier punten lager of hoger uitvalt?

Sluit af met de waarde bij deze aannames en de rekendatum.

Begin je antwoord met # Exit P/E: [bedrijf] ([ticker])
```

### 4.3 Model controleren

```text
Help mij mijn winstmodel van [bedrijf] ([ticker]) te controleren als tweede lezer. Ik bouw het model zelf. Per scenario is de invoer: omzetgroei of parameters per jaar [waarden], nettowinstmarge [waarden], kasstroomconversie [waarden], verandering van het aantal aandelen [waarden], exit P/E [getal], discount rate [percentage] en duurzame groei [percentage]. De uitkomst is een waarde per aandeel van [bedrag] en een intern rendement van [percentage], bij een koers van [koers]. Is de invoer niet compleet, stel dan eerst maximaal twee vragen. Laat ontbrekende cellen open en meld ze. Een andere mening geef je als argument met bron. Beantwoord het volgende:
- Zijn de aannames voorzichtig, redelijk of optimistisch? Toets de omzetgroei aan de historie, het marktplafond en de wet van de grote getallen. Toets de marge in jaar 11 aan volwassen sectorgenoten onder dezelfde standaard, de conversie aan afschrijvingen, investeringen en werkkapitaal, en het aantal aandelen aan het beleid. Geef bij elk oordeel een cijfer en een bron.
- Klopt de techniek? Kijk naar jaar 0 en elf perioden, eenheden en valuta, leases één keer in de schuld, de eindwaarde één keer op de winst van jaar 11, een discount rate boven de duurzame groei, en of waarde en rendement passen bij mijn invoer.
- Wat vind je van de discount rate binnen 8 tot 12 procent en van de exit P/E tegenover de range, sectorgenoten en Gordon? Welke ene aanname draagt de uitkomst?
- Wat heb je nagerekend en wat staat nog open?

Begin je antwoord met # Modelcontrole: [bedrijf] ([ticker])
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

Bijgewerkt: 15 december 2026. Auteur: Kees van Wanrooij, Belegger Kees. Status: Openbare werkversie; ik verbeter deze methode door haar te gebruiken en helder uit te leggen.
