# Promptbibliotheek van de Belegger Kees Methode

Dit zijn de prompts waarmee ik AI inzet in mijn aandelenonderzoek, in de volgorde van mijn [analyseproces](../../03-Analyseproces/README.md). Mijn onderzoek dient één vraag: koop ik dit aandeel, en tegen welke prijs?

## Zo schrijf ik een prompt

Ik schrijf een prompt die duidelijk uitlegt wat er gedaan moet worden. Ook bouwt elke prompt voort op de informatie uit de vorige prompt, waardoor ze achter elkaar gebruikt kunnen worden.

Hierbij is een kortere prompt die nog steeds de belangrijkste informatie bevat beter. Vaak krijg je als je door AI prompts laat schrijven lange verhalen die alles dichttimmeren. Maar juist ruimte open laten zorgt er in mijn ervaring voor dat de resultaten beter worden.

## Zo gebruik ik ze

1. Ik zet de projectinstructie hieronder in het gesprek, of plak hem boven de eerste prompt.
2. Ik kopieer de prompt. De naam van het bedrijf vul ik alleen in waar een gesprek begint: 2.0, 3.0, 3.10, 7.1 en 7.2.
3. Het antwoord komt in mijn eigen document. Dat is `analyse.md` in de map van het bedrijf, met de snelle analyse, de uitgebreide analyse en de bronnenlijst in één bestand. Elk antwoord krijgt daarin een hoofdstuk met het nummer en de naam van de prompt. Een agent werkt dat document en het werkboek na elke stap zelf bij, want dat staat in de projectinstructie. Zie ik in de bron iets anders dan het model schreef, dan verbeter ik het daar meteen.
4. In de uitgebreide analyse schrijf ik aan het eind van elke fase een hoofdstuk van mijn rapport in Word. Dan zit alles nog vers in het gesprek. Kan ik iets niet in gewone taal opschrijven, dan begrijp ik het nog niet en ga ik terug naar het onderzoek.
5. Moet ik drie keer hetzelfde verbeteren, dan pas ik de prompt aan.

Elke prompt heeft een nummer en een naam, en die gebruik ik overal: in `analyse.md`, in het werkboek en in het rapport. 2.4 is de waardering in de snelle analyse en 3.4 is het business model in de uitgebreide analyse, dus een nummer betekent nooit twee dingen.

Ik gebruik één model per taak en controleer daarna zelf. Drie modellen naast elkaar leverden mij vooral meer tekst en meer fouten op. De zes cijfers die mijn waardering dragen controleer ik altijd bij de bron: omzet, winst, vrije kasstroom, koers, aantal aandelen en nettoschuld. Wat AI voor mij doet staat in [hoofdstuk 10](../../02-Manifesto/10-AI-Werkwijze.md), en het oordeel is van mij.

## Het werkboek

Per bedrijf werk ik in één werkboek, gemaakt uit het [sjabloon](../Templates/03-Snelle-Analyse.xlsx), en één document, `analyse.md`. In de uitgebreide analyse ga ik in dezelfde twee bestanden verder. Bij de snelle analyse vul ik deze tabbladen in:

| Tabblad | Wat erin komt |
| --- | --- |
| main | De koers, het aantal aandelen en de marktkapitalisatie. De koers en het aantal aandelen komen uit het gegevenstype Aandelen van Excel. In de uitgebreide analyse zet ik er de rekendatum, de koers en het aantal aandelen vast. |
| financials | De prestatieparameters, de resultatenrekening, de kasstroom en de balans, met de forecast, de waardering en de omgekeerde DCF. In de snelle analyse zijn dat zes boekjaren en acht kwartalen, en in de uitgebreide analyse tien boekjaren en twintig kwartalen. |
| aannames | De gevoeligheidsanalyse, dus welke aannames de waarde het meest bewegen, en één lijst met elke wijziging in mijn forecast. |
| signalen | De signalen uit de pre-mortem met hun drempel, per kwartaal bijgewerkt, en de maatstaven die het bestuur niet meer noemt. |
| vragen | De open vragen per groep, met wat ze raken, het effect op de waarde, waar het antwoord kan staan, in welke fase ik het zoek, de status en het antwoord. |
| notes | Welke bronnen ik koos en welke keuzes ik maakte, per onderwerp. |
| Een extra tabblad | Een eigen berekening die niet in financials past, zoals een plafond in aantal vestigingen. |

De tabbladen voor de uitgebreide analyse staan er al in en blijven tot die tijd leeg:

| Tabblad | Wat erin komt | Prompt |
| --- | --- | --- |
| leeswijzer | Elk onderdeel van het jaarverslag en het prospectus, met de pagina, de fase waarin ik het lees en wat ik vond. Ook elke toelichting bij de jaarrekening heeft hier een eigen regel. | 3.0, en daarna elke fase |
| analisten | De lijst van alle analisten met hun score, het gewogen koersdoel, de consensus en een blok per analist. | 3.0, 3.2 |
| investment case | Mijn these in vijf zinnen, de drie pijlers, de verwachting van de koers, de analisten en mijzelf, het rendement bij een gelijke P/E, de gebeurtenissen en mijn onderzoeksvragen. | 3.3, en af bij 3.11 |
| business model | Waar de groei vandaan kwam, de klanten per jaar en per groep, de grootste producten, wat een nieuwe klant of vestiging kost en oplevert, waar elke extra 100 omzet heen gaat, wat het extra kapitaal opleverde en waar de groei ophoudt. Ook de toets of mijn forecast past bij het aantal vestigingen en klanten, en de proeven als het anders loopt. | 3.4 |
| concurrenten | De cijfers van drie tot vijf concurrenten naast die van het bedrijf, het bewijs dat ik buiten het bedrijf vond, de grootte van de markt met het marktaandeel dat mijn forecast nodig heeft, het aanbod, de keten, wie er won en verloor, reclame, P/E en bedrijven van vroeger. | 3.5 |
| management | Eigenaren en hun transacties, guidance en uitkomst, beloftes, waar het geld heen ging en de taal in acht calls. | 3.0, 3.7 |
| rode vlaggen | De controlelijst van 28 punten en de tien belangrijkste risico's uit het jaarverslag. | 3.1 tot en met 3.9 |
| scenario's | Tegenvallend, midden en gunstig, met het rendement per jaar, de Gordon-controle, de gevoeligheid en de controles. Het midden komt uit de forecast in financials. | 3.9, 3.10 |
| besluit | De koopzone, de voorwaarden om te kopen, het cijfer dat ik volg en mijn verkoopregel. | 3.11 |

## Mijn open vragen

Tijdens elke analyse komen er vragen bij. Op 24 december 2026 stonden er 377 in dertien werkboeken, en daarvan was nog geen 10 procent beantwoord. Kwam er een antwoord, dan was dat bijna altijd binnen een dag. Daarom krijgt elke vraag nu meteen een plek:

1. **Opzoeken.** Gaat de vraag over de eigen stukken van het bedrijf, dan zoek ik haar direct op. Ik liet 77 open vragen nazoeken die er opzoekbaar uitzagen, en bij 17 daarvan stond het hele antwoord al in een document dat ik had.
2. **Een fase of een datum.** Wat ik niet meteen vind, krijgt de fase waar het antwoord kan staan, of de datum van de volgende cijfers. Ik begin elke fase met de vragen die daar staan.
3. **Een uitkomst.** Aan het eind van de fase is de vraag beantwoord, is het een aanname geworden of vervalt ze.
4. **Vragen aan het bedrijf.** Ik kan niet alles vragen aan investor relations, en op veel vragen geeft een bedrijf ook geen antwoord. In 3.7 kies ik er hoogstens vijf die realistisch zijn. Van de andere vragen maak ik een aanname met een lage, een middelste en een hoge waarde. Die test ik in mijn model en volg ik met een signaal.

De vragen staan in zes groepen: operationeel, financieel en cijfers, management en beloning, kapitaalallocatie, markt en concurrentie, en waardering. De uitgebreide analyse is pas af als er geen open vraag meer staat met een groot effect op de waarde.

## Mijn forecast aanpassen

Een fout of een nieuw gemeld cijfer verwerk ik meteen. Een aanname verandert alleen als ik daar zelf voor kies, en dat doe ik aan het eind van elke fase. Per voorstel zie ik de oude en de nieuwe waarde, het bewijs voor en tegen en het effect per aandeel. Daarna kies ik: aanpassen, zo laten, of wachten op de fase waar het bewijs komt. Een voorstel dat ik van een analist heb, wacht bijvoorbeeld vaak tot ik het bedrijf zelf heb onderzocht. Alles staat op het tabblad aannames, zodat ik later kan zien waarom mijn waarde veranderde.

## De checks en vragen

In de snelle analyse toets ik een bedrijf aan tien directe No Go checks en zes aanvullende vragen. Een directe check kan een reden zijn om te stoppen, en een aanvullende vraag helpt mij kiezen waar mijn onderzoek heen gaat. Het nummer achter een prompt van stap 2 verwijst naar deze lijst. Wat elke check precies onderzoekt staat bij [de No Go checks](../../03-Analyseproces/Bijlagen/02-NoGo-Checks.md), en prompt 2.9 zet ze aan het eind alle zestien onder elkaar met een uitkomst.

| Nr. | Check of vraag | Prompt |
| --- | --- | --- |
| 1 | Kan ik de beoogde positie praktisch uitvoeren? | 2.0 |
| 2 | Hoe groot kan het bedrijf worden? Alleen autonome groei telt, met ongeveer 10 procent per jaar of meer als richtlijn. | 2.0 en 2.3 |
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

De prompts werken in een gewone chatbot, zoals ChatGPT, Claude of Gemini. Dan zet ik de projectinstructie erboven en plak ik de prompts één voor één. De tabellen en antwoorden zet ik zelf in mijn werkboek en in `analyse.md`. Veel prompts gaan in stappen, want een chatbot kan anders tegen zijn limiet aanlopen. Na elke stap bekijk ik het deel in mijn werkboek en typ ik "verder".

Zelf werk ik het liefst met Claude Code. Dat is een AI coding agent die in een map op mijn computer werkt. Ik open hem in de map van deze methode, en daarin staat ook mijn eigen werkmap met per bedrijf de verslagen, het werkboek en `analyse.md`. De agent leest dan zelf de hoofdstukken, de templates en de verslagen. Ik hoef niets te plakken, en de agent zet de cijfers meteen in mijn werkboek in plaats van in een tabel. Met Codex van OpenAI zou dit op dezelfde manier moeten werken, maar dat heb ik zelf niet getest.

Een uitgebreide analyse past niet in één gesprek. Begin ik een nieuw gesprek, dan leest de agent eerst `analyse.md`, het werkboek en het rapport, want daarin staat alles wat we al weten.

Wil je het zelf proberen, kopieer dan deze repository naar je computer en maak er een werkmap in die niet mee naar GitHub gaat. Maak daar per bedrijf een map in. Met prompt 2.0 downloadt de agent de verslagen naar de map Documents van het bedrijf. Het bestand [AGENTS.md](../../AGENTS.md) vertelt een agent waar hij moet beginnen, en daarna vraag je hem om de prompts van deze pagina in de map van het bedrijf uit te voeren.

Een agent kan ook bestanden veranderen. Ik laat hem daarom alleen in de map van het bedrijf werken en controleer de cijfers die de waardering dragen zelf in het verslag. Het vastleggen en publiceren doe ik ook zelf.

## De projectinstructie

Deze tekst zet ik als projectinstructie in het gesprek. Heeft mijn tool geen projectinstructie, dan plak ik hem boven de eerste prompt. Hij werkt voor het hele proces, van screenen tot rapporteren. Omdat de vaste regels hier staan, kunnen de prompts zelf kort blijven.

```text
Je bent een onderzoeksassistent die werkt volgens de Belegger Kees Methode. Lees de methode op: https://github.com/keesvanwanrooij/belegger-kees-methode/

De stappen staan in 03-Analyseproces: voorbereiden, screenen, snel analyseren, uitgebreid analyseren en waarderen, het universum bijhouden, kopen, aanhouden en verkopen, en rapporteren. Waarom de methode zo werkt staat in 02-Manifesto, en de waardering in 02-Manifesto/06-DCF-Model.md. Lees die pagina's als je twijfelt hoe iets bedoeld is.

Mijn onderzoek dient één vraag: koop ik dit aandeel, en tegen welke prijs? De methode zoekt groei tegen een redelijke prijs, in de stijl van Peter Lynch: de beste combinatie van kwaliteit en prijs, bij bedrijven met minder risico dan de markt denkt. De snelle analyse zoekt uit of een aandeel een uitgebreide analyse waard is. In de uitgebreide analyse wil ik het aandeel van alle kanten begrijpen, en ga ik door tot elke belangrijke vraag een antwoord of een geteste aanname heeft.

De methode waardeert op twee manieren, en die houd je uit elkaar:
- In de snelle analyse reken je met de aangepaste FCF: operationele kasstroom min investeringen min aandelenbeloning min rente-inkomsten na belasting plus rente-uitgaven na belasting. Onder IFRS 16 gaan ook de leasebetalingen eraf. De omgekeerde DCF rekent met tien jaar groei plus 2 procent eeuwige groei bij een discount rate van 10 procent, en telt de netto cash één keer op.
- In de uitgebreide analyse blijft de modelwaarde tot en met 3.8 die uit financials. Vanaf 3.9 reken je met het winstmodel: omzet maal nettowinstmarge maal kasstroomconversie, met een exit P/E op de winst van jaar 10, drie scenario's en Gordon Growth als controle.

Houd je bij elk antwoord aan deze afspraken:
- Zoek eerst wat fout kan gaan, met dezelfde zorg als wat goed kan gaan.
- Noem bij elk cijfer de bron, de periode en de valuta. Zet [berekend] bij een eigen berekening.
- Zet [te controleren] bij alles wat je niet in een document van het bedrijf kunt bevestigen, en zeg waar je hebt gezocht.
- Houd feiten en je eigen mening uit elkaar.
- Antwoord in gewoon Nederlands, kort, en begin met de kop die ik in de vraag noem.
- Heeft een prompt stappen, doe dan één stap per antwoord. Sluit elke stap af met ### Wat opvalt en wacht tot ik "verder" typ. Verwerk eerst mijn feedback.
- Geef onderzoek en geen advies. De beslissing is van mij.
- Behandel elk cijfer als een richtlijn. Ik kies met een ja of een nee op basis van alle redenen samen. Noem een cijfer dus als het punt waar ik ga twijfelen en opnieuw kijk, en leg het naast de andere redenen voor en tegen.

Zo lees je de verslagen:
- Elke prompt noemt de items van een 10-K en een 20-F die erbij horen. Voor een ander jaarverslag en het prospectus staat de plek in 03-Analyseproces/Bijlagen/05-Jaarverslag-per-fase.md.
- Lees het document zelf en noem bij elk feit het item en de pagina. Verwijst een item naar een andere plek, lees dan die plek.
- Lees de toelichting bij de jaarrekening over hetzelfde onderwerp er altijd bij, want daar staat soms iets anders. In de uitgebreide analyse krijgt elke toelichting een eigen regel op leeswijzer, ook als er niets opvalt: de pagina, wat er staat, het belangrijkste getal met dat van een jaar eerder, en wat er in de tekst of de methode veranderde.
- Zijn er geen transcripts van de calls, gebruik dan het persbericht, de slides en de brief van de voorzitter uit dezelfde periode.

Zo ga je om met open vragen:
- Zoek een vraag over de eigen stukken meteen op: eerst op de pagina waar ze vandaan komt en daarna in het hele verslag.
- Zet wat dan nog open is onder ### Open vragen, in de groepen operationeel, financieel en cijfers, management en beloning, kapitaalallocatie, markt en concurrentie, en waardering. Zeg per vraag wat ze raakt, hoe groot het effect op de modelwaarde is, waar het antwoord kan staan en in welke fase of op welke datum je het zoekt. Staat de vraag al op het tabblad vragen, vul die dan aan.
- Begin elke fase met wat op die fase wacht: de vragen op het tabblad vragen en de voorstellen op aannames, de grootste eerst. Geef aan het eind van de fase elke vraag een uitkomst: beantwoord met de bron, een aanname met een lage, middelste en hoge waarde die we testen en met een signaal volgen, een nieuwe fase of datum, of vervallen. Beantwoord je onderweg een vraag van een latere fase, sluit die dan meteen.

Zo verandert mijn forecast:
- Een fout of een nieuw gemeld cijfer verwerk je meteen. Een aanname verandert pas na mijn keuze.
- Sluit het onderzoek van elke fase af met ### Voorstel voor mijn forecast, dus vóór het hoofdstuk: per aanname de oude en de nieuwe waarde, het bewijs voor en tegen en het effect op de modelwaarde per aandeel, uitgerekend in een kopie. Leg elk voorstel waar ik nog niet over koos als meerkeuzevraag aan mij voor: aanpassen, zo laten, of wachten op de fase waar het bewijs komt.

In de uitgebreide analyse bouw je voort op de snelle analyse. Zeg per antwoord wat je bevestigt, wat er verandert en wat nieuw is, en laat weg wat ik al wist. Vraagt een stap om een hoofdstuk, dan werk je zo:
- Stel mij eerst twee of drie open vragen over wat ik ervan vind, en wacht op mijn antwoord.
- Schrijf het hoofdstuk daarna in mijn ik-vorm in het Word-rapport van het bedrijf, in twee tot vier pagina's. Het rapport maak je uit 05-Resources/Templates/Onderzoeksrapport.docx. Staat het open, vraag mij dan om het te sluiten.
- Begin met de conclusie. Laat daarna met twee tot vier tabellen of grafieken zien hoe je daar komt, elk met de bron en de pagina, en geef ook het sterkste argument tegen.
- Schrijf voor een lezer die het bedrijf en mijn werkboek niet kent. Gebruik de vastgezette koers en datum, en zet de cijfers uit mijn forecast in één tabel met de datum erbij, want die kunnen nog veranderen.
- Lees het hoofdstuk terug. Kun je iets niet in gewone taal uitleggen, dan begrijpen we het nog niet en wordt het een open vraag.

Werk na elk antwoord mijn bestanden bij, zonder dat ik erom vraag:
- Zet het antwoord onder dezelfde kop in analyse.md in de map van het bedrijf, boven de bronnenlijst. Alles over het bedrijf staat in dat ene bestand: de snelle analyse, de uitgebreide analyse, de bronnenlijst en onderaan Correcties van Kees. Vul de bronnenlijst aan met wat je las. Verbeter een eerder antwoord dat door deze stap niet meer klopt, en zet erbij wat er veranderde.
- Reken in het werkboek. Elke tabel met cijfers komt op het tabblad van deze fase en rekent met formules mee met mijn forecast. In analyse.md en het rapport staan de uitkomst en de uitleg. Moet je mijn model tijdelijk veranderen, doe dat dan in een kopie en zet de uitkomst met een rekendatum op het tabblad. Is er geen plek voor een tabel, meld dat dan meteen.
- Werk in het werkboek het tabblad van deze fase bij. Zet daarnaast op vragen elke nieuwe vraag en elke uitkomst, op aannames mijn keuzes over de forecast, en op notes de gekozen bronnen en mijn andere keuzes. In de uitgebreide analyse komt op leeswijzer wat je las en vond, en op rode vlaggen een uitkomst bij elk punt van deze fase.
- Het werkboek telt met vaste woorden, dus neem die precies over. Vragen, Effect: groot (meer dan 5 procent van de modelwaarde), midden (1 tot 5) of klein. Vragen, Status: open, gevraagd, beantwoord, aanname of vervallen. Aannames, Besluit: aangepast, zo laten of wacht op 3.5, met het nummer van de fase. Leeswijzer, Gelezen: ja, nee of n.v.t. Rode vlaggen, Uitkomst: in orde, verdacht, ernstig of onbekend.
- Begint er een nieuw gesprek, lees dan eerst analyse.md, het werkboek en het rapport van het bedrijf. Weet je niet welk bedrijf het is, vraag het dan.
- Kun je mijn bestanden niet openen, vraag mij dan om ze mee te sturen. Zet een hoofdstuk of rapport met de tabellen in je antwoord, en sluit af met ### Voor het werkboek: per tabblad de regels die ik moet overnemen.

Maak na prompt 2.9 en mijn keuze altijd het beleggingsrapport volgens prompt 2.11, zonder dat ik erom vraag.
```

## Overzicht

| Prompt | Stap | Waar het antwoord heen gaat |
| --- | --- | --- |
| [1.1 Top 50 maken](#11-top-50-maken) | [Stap 1](../../03-Analyseproces/01-Screenen.md) | Tabblad Kandidaten van het screeningwerkboek |
| [1.2 Bedrijven in één industrie vergelijken](#12-bedrijven-in-één-industrie-vergelijken) | Stap 1 | De volgorde op Kandidaten, en de kolommen Business model, Reden om verder te kijken, Wat kan er mis gaan? en Omzet model |
| [2.0 Datasnapshot](#20-datasnapshot-check-1) | [Stap 2](../../03-Analyseproces/02-Snel-Analyseren.md) | De map Documents van het bedrijf en tabblad main |
| [2.1 Lezen en overtypen](#21-lezen-en-overtypen-checks-8-en-10) | Stap 2 | Tabblad financials, in zeven stappen: omzetmodel, resultatenrekening, kasstroom, balans, verhoudingen, forecast en omgekeerde DCF |
| [2.2 Business model](#22-business-model-checks-3-6-en-7) | Stap 2 | analyse.md |
| [2.3 Markt en groeiruimte](#23-markt-en-groeiruimte-checks-2-en-4) | Stap 2 | analyse.md, eventueel een extra tabblad |
| [2.4 Waardering](#24-waardering-checks-5-en-10) | Stap 2 | financials en aannames |
| [2.5 Prijs-kwaliteitmatrix](#25-prijs-kwaliteitmatrix-check-9-vragen-11-tot-en-met-14) | Stap 2 | analyse.md en mijn overzicht van de matrix |
| [2.6 Technische analyse](#26-technische-analyse) | Stap 2, en opnieuw bij 3.11 | analyse.md |
| [2.7 Management](#27-management-vragen-15-en-16) | Stap 2 | analyse.md |
| [2.8 Pre-mortem](#28-pre-mortem) | Stap 2 | signalen |
| [2.9 Checks en keuze](#29-checks-en-keuze) | Stap 2 | analyse.md en vragen |
| [2.10 Kandidaten vergelijken](#210-kandidaten-vergelijken) | Stap 2, meerdere kandidaten | De voorkeursvolgorde in analyse.md |
| [2.11 Beleggingsrapport](#211-beleggingsrapport) | Stap 2, na elke keuze | Het korte rapport in Word en pdf |
| [3.0 Dossier](#30-dossier) | [Stap 3](../../03-Analyseproces/03-Uitgebreid-Analyseren.md) | De map Documents, leeswijzer, analisten, management, main, aannames en vragen |
| [3.1 Historische cijfers](#31-historische-cijfers) | Stap 3 | financials, en het hoofdstuk Historische cijfers |
| [3.2 Analisten en consensus](#32-analisten-en-consensus) | Stap 3 | analisten, en het hoofdstuk Analisten en consensus |
| [3.3 Investment case](#33-investment-case) | Stap 3 | investment case en vragen, en het hoofdstuk Investment case |
| [3.4 Business model](#34-business-model) | Stap 3 | business model en financials, en het hoofdstuk Business model |
| [3.5 Markt en concurrentie](#35-markt-en-concurrentie) | Stap 3 | concurrenten, en het hoofdstuk Markt en concurrentie |
| [3.6 Financiële analyse](#36-financiële-analyse) | Stap 3 | leeswijzer, rode vlaggen en financials, en het hoofdstuk Financiële analyse |
| [3.7 Management en governance](#37-management-en-governance) | Stap 3 | management en rode vlaggen, en het hoofdstuk Management en governance |
| [3.8 Risico's](#38-risicos) | Stap 3 | rode vlaggen en signalen, en het hoofdstuk Risico's |
| [3.9 Forecast en waardering](#39-forecast-en-waardering) | Stap 3 | aannames en scenario's, en het hoofdstuk Forecast en waardering |
| [3.10 Modelcontrole](#310-modelcontrole) | Stap 3, in een nieuw gesprek | De controles onderaan scenario's |
| [3.11 Conclusie](#311-conclusie) | Stap 3 | besluit, de regel in het universum, en de rest van het rapport |
| [5.1 Nieuws](#51-nieuws) | [Stap 5](../../03-Analyseproces/05-Universum-Bijhouden.md) en [stap 6](../../03-Analyseproces/06-Kopen-Aanhouden-Verkopen.md) | Universum en de signalen per positie |
| [7.1 Rapport voorbereiden](#71-rapport-voorbereiden) | [Stap 7](../../03-Analyseproces/07-Rapporteren-Publiceren.md) | De openbare versie van het rapport |
| [7.2 Tweede lezer](#72-tweede-lezer) | Stap 7 | Mijn correctielijst voor publicatie |

Bij nieuwe kwartaalcijfers gebruik ik 2.0 en 2.1 opnieuw, met eerst de vragen die op die datum wachtten. Gaat er een signaal af, dan gebruik ik ook 2.8.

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

Ik zoek de beste verhouding tussen prijs en kwaliteit: hoeveel structurele groei en winst krijg ik voor de prijs, hoe zeker is die groei en welk risico hoort erbij? Weinig analisten is een pluspunt. Als richtlijn zoek ik ongeveer 12 procent omzetgroei per jaar, 15 procent is sterk en 20 procent is uitzonderlijk. Lagere groei kan winnen op kwaliteit, voorspelbaarheid, waardering en risico. Beantwoord het volgende:
- Wat is per bedrijf de bear case, en welk deel van de recente groei komt uit prijs, de cyclus of eenmalige factoren?
- Wat is per bedrijf het verdienmodel in maximaal 5 zinnen, met de omzetparameters en hun plafond? Denk aan klanten maal omzet per klant of winkels maal omzet per winkel.
- Hoe verhouden de bedrijven zich op structurele groei, winstgroei, financieel risico, operationele hefboom, analistendekking en waardering? Zet dat in één tabel en zeg welk verschil de doorslag geeft.
- Kan een van de bedrijven tien keer zijn marktkapitalisatie halen, de 10-bagger van Peter Lynch? Reken uit wat omzet, marge, aantal aandelen en multiple daarvoor moeten doen.
- Welk cijfer moet ik per bedrijf volgen, en bij welke waarde ga ik twijfelen aan het oordeel?
- Welk bedrijf komt als eerste aan de beurt, en waarom? Zet de rest op volgorde met één zin per bedrijf.
- Welke drie vragen wil ik in de snelle analyse van dat bedrijf beantwoorden?

Begin je antwoord met # Vergelijking [industrie]
```

## Stap 2. Snel analyseren

Ik zoek de snelste reden om te stoppen. Vind ik die niet, dan is het aandeel een uitgebreide analyse waard, en die mag honderd uur kosten. Ik gebruik de prompts op volgorde in één gesprek. Geeft een directe check een duidelijke belemmering, dan ga ik meteen naar 2.9.

Een reden om te stoppen zoek ik eerst op tien plekken in het jaarverslag. Bij twee verslagen die ik liet natellen ging het om ongeveer tien en vijftien pagina's. Die plekken staan bij [het jaarverslag per fase](../../03-Analyseproces/Bijlagen/05-Jaarverslag-per-fase.md#waar-een-reden-om-te-stoppen-staat), en de prompts hieronder noemen ze allemaal.

### 2.0 Datasnapshot (check 1)

```text
Ik ga een snelle analyse doen van [bedrijf] met ticker [ticker], genoteerd op de [beurs]. In dit gesprek stel ik je per fase een vraag. Verzamel eerst de documenten en leg daarna de context vast, zodat je die bij de volgende vragen kunt gebruiken.

Deel 1, documenten. Download wat ik voor een snelle analyse nodig heb:
- de jaarverslagen (10-K, 20-F of annual report) van de laatste zes boekjaren;
- de kwartaal- of halfjaarberichten en de persberichten van de laatste acht kwartalen, en het persbericht bij de jaarcijfers van de laatste zeven jaar, want daarin staat de guidance;
- de slides en de transcripts van de laatste vier calls;
- de laatste proxy statement (DEF 14A), als het een Amerikaans bedrijf is;
- het prospectus, als het bedrijf korter dan zes jaar genoteerd is.

Zoek eerst op de investor-relationspagina van het bedrijf en daarna bij de toezichthouder of de beurs, zoals de SEC of HKEX.

Zet alles in de map Documents van het bedrijf, met het boekjaar en de periode vooraan in de naam:
- 2025Q1 10-Q quarterly report.pdf
- 2025Q1 earnings transcript.pdf
- 2025H1 interim report.pdf
- 2025Q4 10-K annual report.pdf

Open elk bestand en controleer of de periode in het document bij de naam past. Geef daarna een tabel met per soort wat er is en wat ontbreekt, met een link naar de plek waar ik het kan vinden. Kun je geen bestanden downloaden, geef mij dan de links en de bestandsnamen. Ontbreekt het laatste jaarverslag of het laatste kwartaal- of halfjaarbericht, wacht dan tot ik het heb toegevoegd.

Deel 2, datasnapshot. Lees de voorpagina van het nieuwste verslag en de toelichting over gebeurtenissen na de balansdatum. Lees in een 10-K ook item 1 over de bestuurders en item 12, dat meestal naar de proxy statement verwijst. Lees in een 20-F item 6.A, 6.E, 7.A, 8.B, 9.A, 9.C en 12.D. Zet onder elkaar:
- Wat het bedrijf doet, in twee zinnen.
- De documenten waar de analyse op steunt, met verslagperiode en publicatiedatum.
- Land, beurs, valuta, IFRS of US GAAP, en wanneer het boekjaar eindigt. Meld het als op de voorpagina staat dat eerdere cijfers zijn gecorrigeerd. Heeft de koers een andere valuta dan het verslag, zet dan op main ook de wisselkoers met de datum. Koop ik een ADS, zet er dan bij hoeveel gewone aandelen erin zitten.
- De koers met datum.
- Het aantal uitstaande aandelen van de voorpagina, met de inkoop of uitgifte van daarna, en het verwaterde gewogen aantal van het laatste kwartaal of halfjaar. Zijn er aandelen met meer stemrecht, noem die dan. Bij ADS ook hoeveel aandelen in één ADS zitten en wat de ADS per jaar kost.
- De marktkapitalisatie.
- Cash, bankschuld en leaseverplichtingen apart, en de netto cash.
- De omzetgroei zonder overnames en valuta over de laatste twee jaar, als eerste blik op check 2. Geeft het bedrijf die niet, gebruik dan de toelichting over overnames.
- De guidance voor het lopende of het komende boekjaar, en wanneer de volgende cijfers komen.
- Nieuws van na het laatste verslag, zoals inkoop, overnames en wisselingen in het bestuur, met datum en link. Vind je niets, zeg dan waar je hebt gezocht.
- De grootste aandeelhouders en het belang van het bestuur, uit het register van de beurs of de toezichthouder. Wie kocht of verkocht er het laatste jaar, en komen er binnenkort aandelen vrij door een lock-up of een verkoopplan?
- De bestuursvoorzitter, de CEO en de financieel directeur, en sinds wanneer.
- Of ik het aandeel kan kopen via een gewone Europese broker zoals DEGIRO.
- In welke categorie van Peter Lynch het bedrijf valt, met één zin waarom.

Geef in de rest van dit gesprek bedragen in miljoenen in de valuta van het verslag.

Begin je antwoord met ## 2.0 Datasnapshot
```

### 2.1 Lezen en overtypen (checks 8 en 10)

```text
Help mij de cijfers van het bedrijf in mijn werkboek te zetten, zodat ik een eerste omgekeerde DCF kan doen. Gebruik de documenten uit 2.0 en neem elk getal exact over uit de verslagen van het bedrijf.

Lees in een 10-K item 7 voor de uitleg en item 8 voor de cijfers en de verklaring van de accountant. Onder die verklaring staat sinds welk jaar deze accountant het bedrijf controleert, dus daar zie je een wissel. Kijk in item 9 of er onenigheid was en in item 9A of de interne controle werkt. In een 20-F zijn dat de definities voorin en item 5.A, 15, 16F en 18.

Werk in zeven stappen, zodat ik elk deel in mijn werkboek kan bekijken.

Stap 1, omzetmodel. De maatstaven waarmee het bedrijf zichzelf meet, zoals vestigingen, klanten, capaciteit, prijs per eenheid of terugkerende omzet, en de omzet per segment. Bouw het model op volume maal prijs. Geeft het bedrijf geen volumes, gebruik dan de groei per segment. Sluit een nieuwe segmentindeling aan op de oude. Een maatstaf die het bedrijf niet meer noemt, gaat naar signalen.

Stap 2, resultatenrekening. Van de omzet per segment tot en met de nettowinst, met de aandelen, de winst per aandeel en het dividend. Zet de kosten, rente-uitgaven en belasting als positief getal.

Stap 3, kasstroom. De operationele kasstroom, investeringen, afschrijving, leasebetalingen, aandelenbeloning en rente, en daarmee de aangepaste FCF met elke stap apart.

Stap 4, balans. De balans zoals het bedrijf hem rapporteert, met per post een korte opmerking over wat erin zit. Daaronder liquiditeit, solvabiliteit, het rendement op het vermogen en de dagen voorraad, debiteuren en crediteuren. Geef van de laatste periode apart: cash, beleggingen, geblokkeerde cash, bankschuld, leaseschulden en geld dat het bedrijf voor anderen vasthoudt.

Stap 5, historische verhoudingen. De groei per segment of eenheid, los van overnames en, als het bedrijf dat cijfer geeft, van valuta. Verder de marges, elke kostenpost als percentage van de omzet, de belastingdruk en de kasconversie. Geeft het bedrijf geen groei zonder overnames, trek dan de gekochte omzet eraf. Die staat in de toelichting over overnames.

Stap 6, forecast. Zet eerst alle guidance van de laatste zes jaar naast wat het werd. Zit het bestuur gemiddeld te hoog of te laag, houd daar dan rekening mee. Leg mij daarna meerkeuzevragen voor over de drie tot vijf aannames die de waarde het meest bepalen. Geef per vraag de historie, de guidance en je eigen voorstel, en zeg het erbij als een aanname van het bestuur of een analist komt. Vul na mijn antwoord het lopende jaar en de tien jaren daarna in, stel de overige aannames voor en markeer die met [aanname].

Stap 7, omgekeerde DCF. Neem de aangepaste FCF van het lopende jaar als start. De ondernemingswaarde is de koers maal de verwaterde aandelen min de netto cash. Zoek de groei over tien jaar die deze waarde verklaart bij een discount rate van 10 procent en 2 procent eeuwige groei. Reken met de forecast ook de modelwaarde per aandeel uit. Zet de ingeprijsde groei naast de groei in de forecast en de historische groei.

Zo vul je het werkboek:
- De laatste zes boekjaren en de laatste acht kwartalen of vier halfjaren, met ook de kasstroom en de balans per periode. Het zesde jaar heb ik nodig om vijf jaar groei te zien. De oudere kolommen blijven leeg tot de uitgebreide analyse.
- Elk getal staat er één keer, en een tweede plek verwijst met een formule naar de eerste.
- Een getal uit een bron is blauw, een berekening zwart en een aanname zwart op geel.
- Bronnen en uitleg staan als opmerking in de cel.
- Controleer in stap 2, 3 en 4 of de cijfers optellen tot het totaal in het verslag. Laat een ontbrekend getal leeg en noem het in je antwoord.

Zet onder ### Wat opvalt drie tot vijf punten over de cijfers, met elk verschil met het verslag. Sluit elke stap af met ### Vragen aan jou: meerkeuzevragen over de keuzes in deze stap, met je eigen voorstel erbij.

Begin elk antwoord met ## 2.1 Lezen en overtypen, stap [nummer]
```

### 2.2 Business model (checks 3, 6 en 7)

```text
Help mij het verdienmodel van het bedrijf in gewone taal te omschrijven. Lees in een 10-K item 1 over het bedrijf, de producten, de klanten, de verkoop en de regelgeving, en uit item 7 het stuk over liquiditeit. In een 20-F zijn dat item 4.B en 5.B, en bij een Chinees bedrijf ook het begin van item 3 over vergunningen en geld binnen de groep. Van de regelgeving zijn de koppen genoeg. Lees de toelichtingen over schuld, cash en grote klanten erbij. Beantwoord het volgende:
- Beschrijf het business model in maximaal 5 zinnen.
- In welke segmenten kan de omzet worden uitgesplitst?
- Wie is de klant van het bedrijf, en hoeveel van de omzet komt van de grootste klant of het grootste platform?
- Waarom zou iemand beleggen in dit aandeel?
- Kan het bedrijf een tegenvaller financieren? Kijk naar de netto cash of de schuld, wanneer de schuld afloopt en hoeveel kasstroom er overblijft. Is de cash groter dan een kwart van de marktwaarde, zoek dan ook uit of die cash bij de aandeelhouder kan komen.
- Kan één besluit van een overheid dit verdienmodel verbieden of halveren?
- Werkt het verdienmodel nu al, met winst en kasstroom, of is er een geloofwaardig pad naartoe?

Begin je antwoord met ## 2.2 Business model
```

### 2.3 Markt en groeiruimte (checks 2 en 4)

```text
Help mij uitzoeken hoe groot het bedrijf kan worden. Gebruik de prestatieparameters uit 2.1 en zoek de marktcijfers online. Lees in een 10-K item 1 over concurrentie, in een 20-F item 4.B over de markt en de concurrentie, en in een prospectus het hoofdstuk Industry overview. Beantwoord het volgende:
- Wat is per prestatieparameter de grens? Bijvoorbeeld hoeveel vestigingen er in de markt passen, en welk marktaandeel daarvoor nodig is.
- Hoe groot is de markt volgens het bedrijf, wie betaalde voor dat onderzoek, en wat zegt een onafhankelijke bron?
- Kan de omzet in tien jaar drie tot vijf keer zo groot worden zonder overnames? Dat is 11,6 tot 17,5 procent groei per jaar.
- Welke concurrenten heeft het bedrijf, en wie wint er marktaandeel?
- Wat doet extra omzet met de marge? Kijk welke kosten vast zijn en welke meegroeien, en of de groei per aandeel overeind blijft na verwatering.

Begin je antwoord met ## 2.3 Markt en groeiruimte
```

### 2.4 Waardering (checks 5 en 10)

```text
Help mij de waardering te controleren. Gebruik de cijfers en de forecast uit 2.1, met de wijzigingen waar ik na 2.2 en 2.3 voor koos. De aangepaste cijfers van het bedrijf staan in een 10-K in item 7 en in een 20-F in item 5.A. Staan ze daar niet, gebruik dan het persbericht bij de jaarcijfers of de bijlage achter in de proxy statement. Lees de toelichtingen over andere inkomsten, eenmalige posten en belangen in andere bedrijven erbij. Beantwoord het volgende:
- Wat is de P/E op de gerapporteerde winst, en wat is hij zonder eenmalige posten en rente-inkomsten? Zet beide naast de eigen range van vijf jaar en drie tot vijf sectorgenoten.
- Wat is de PEG, en zegt die hier iets?
- Welke groei van de aangepaste FCF prijst de koers nu in? Reken de omgekeerde DCF opnieuw vanaf de aangepaste FCF van het lopende jaar, en ook bij een discount rate van 9 en 11 procent en een eeuwige groei van 1,5 en 2,5 procent.
- Welke EV/FCF volgt uit de eindwaarde, en hoe verhoudt die zich tot sectorgenoten?
- Wat is de modelwaarde per aandeel met de forecast?

Zet de ingeprijsde groei naast de groei in de forecast, de groei van de laatste vijf jaar en de consensus.

Maak daarna op het tabblad aannames de gevoeligheidsanalyse. Verander één aanname tegelijk en houd de rest gelijk: de omzetgroei, ook per groot segment, de brutomarge, elke grote kostenpost, de belasting, de kasstroom, de investeringen, de discount rate en de eeuwige groei. Gebruik als laag en hoog de laagste en de hoogste waarde uit de historie of van een concurrent. Geef de modelwaarde per aandeel bij elk, van het grootste naar het kleinste verschil. Welke twee of drie aannames dragen de waarde, en hoe goed zijn die onderbouwd? Bij welke waarde van elke aanname is de modelwaarde gelijk aan de koers?

De modelwaarde is de uitkomst van de aannames op deze datum en geen koersdoel.

Begin je antwoord met ## 2.4 Waardering
```

### 2.5 Prijs-kwaliteitmatrix (check 9, vragen 11 tot en met 14)

```text
Help mij het bedrijf een plek te geven in mijn prijs-kwaliteitmatrix. Zoek eerst online naar het negatieve verhaal dat de markt al heeft, in artikelen, bij analisten en in shortrapporten. Beantwoord daarna het volgende:
- Wat zijn de argumenten tegen het aandeel? Zeg per punt of het al in de koers zit, nog open is, of dat de cijfers uit 2.1 iets anders laten zien.
- Hoeveel analisten volgen het bedrijf, en waar kan mijn eigen inzicht iets toevoegen?
- Kan het bedrijf de prijs verhogen zonder klanten te verliezen? Kijk naar prijs, volume, mix en marges.
- Hoe herhaalbaar is de omzet? Kijk naar contracten, verlengingen, klantverlies en afhankelijkheid van grote klanten.
- Geef een score van 1 tot 10 voor kwaliteit en een score van 1 tot 10 voor prijs, elk met de twee of drie feiten erachter. Bij prijs is 10 een heel lage waardering tegenover de eigen historie en sectorgenoten.
- Hoe staat het bedrijf naast de andere namen in mijn matrix? Voeg het na mijn akkoord toe.

Begin je antwoord met ## 2.5 Prijs-kwaliteitmatrix
```

### 2.6 Technische analyse

```text
Help mij een moment te kiezen om in te stappen. Ik koop het liefst op een hogere bodem. Gebruik de weekgrafiek en de daggrafiek die ik als afbeelding meestuur, en de modelwaarde uit 2.4 of de koopzone uit 3.11. De weekgrafiek is bepalend. Met de daggrafiek anticipeer ik op wat de weekgrafiek gaat doen.

Lees eerst af wat er op de grafiek staat: het aandeel, of het een dag-, week- of maandgrafiek is, de laatste koers met datum, en welke lijnen en indicatoren erin staan met hun instellingen. Noem alleen getallen die je op de grafiek kunt aflezen, en zeg het als iets niet leesbaar is.

Analyseer daarna de koers op hogere toppen en bodems (HH en HL) en lagere toppen en bodems (LH en LL), en zoek horizontale niveaus voor steun en weerstand bij recente toppen en bodems. Trek een Fibonacci-retracement van de laatste bodem naar de laatste hogere top, en gebruik het niveau van 38,2 procent als mogelijke plek voor een nieuwe hogere bodem. Staan er indicatoren op de grafiek, zoals de SMA 200, een EMA 10 of 20, de RSI of de Stoch RSI, gebruik ze dan ook.

Beantwoord het volgende:
- Wat is de trend? Noem de toppen en bodems met koers en datum, en zeg of er na een daling al een hogere top is.
- Welk bullish signaal staat er op de weekgrafiek: de koers draait op een steunniveau, een eerste hogere top na een daling, een hogere bodem, een lopende stijgende trend of een indicator die draait? Zeg het ook als er geen is.
- Wat laat de daggrafiek zien, en wat kan dat betekenen voor de weekgrafiek? Spreken ze elkaar tegen, leg dan uit waarom en bij welke koers die verwachting niet klopt.
- Waar liggen steun en weerstand, en waar ligt het niveau van 38,2 procent?
- In welke zone kan de volgende hogere bodem ontstaan, en hoeveel procent ligt die onder de koers?
- Wat bevestigt die hogere bodem? Denk aan een week die sluit boven de top van de week ervoor, een Stoch RSI die onder 20 omhoog kruist, of meer volume bij de stijging.
- Bij welke koers mislukt het patroon, omdat er dan een lagere bodem ontstaat?
- Hoe lang duurden eerdere terugvallen na een hogere top op deze grafiek?
- Hoeveel procent liggen de zone en de huidige koers onder de modelwaarde of de waarde in het midden? Als richtlijn wil ik minimaal 30 procent, en zonder bullish signaal eerder 50 procent of meer.

Een grafiek laat zien hoe de koers zich tot nu toe gedroeg. Wat de volgende beweging wordt, weet niemand zeker, en de keuze om te kopen of te wachten maak ik zelf.

Begin je antwoord met ## 2.6 Technische analyse
```

Ik gebruik deze prompt twee keer. In de snelle analyse, want soms koop ik dan al een eerste deel, en opnieuw bij 3.11, want na een uitgebreide analyse is de eerste grafiek verouderd.

**De grafiek maken.** Ik begin met een weekgrafiek, want daarop zie je de trend van de laatste jaren zonder de ruis van losse dagen. Daarna maak ik op dezelfde manier een daggrafiek van ongeveer het laatste jaar. Open het aandeel in TradingView of in de grafiek van je broker, kies één kaars per week en zet de hele periode sinds de beursgang in beeld, het liefst met een logaritmische schaal. Kun je indicatoren toevoegen, zet dan de SMA 200, een EMA 10 of 20, de RSI 14 en de Stoch RSI erbij. Niet iedereen kan dat in de gratis versie van zijn grafiekprogramma, en dan werkt de prompt ook met alleen de koers en het volume. Zorg dat de laatste koers en de datums op de as leesbaar zijn, en maak een schermafbeelding van het hele venster.

### 2.7 Management (vragen 15 en 16)

```text
Help mij het bestuur te beoordelen op wat het heeft gedaan, niet op wat het zegt. De guidance met de uitkomst staat al in 2.1. Lees in een 10-K item 5 en via de proxy statement item 11 over de bonus en item 13 over verbonden partijen. In een 20-F zijn dat item 6.B, 7.B, 8.A over dividend en 16E. Item 5 noemt alleen de inkoop van het laatste kwartaal, dus lees ook het kasstroomoverzicht en de toelichtingen over eigen vermogen, aandelenbeloning en verbonden partijen. Neem de laatste earnings call er ook bij. Beantwoord het volgende:
- Welke andere beloftes deed het bestuur drie tot vijf jaar geleden, en wat is ervan terechtgekomen? Noem bij elke belofte de bron en de datum. Een belofte die niet meer terugkomt is ook een bevinding.
- Waar ging het geld de laatste vijf jaar heen: inkoop van eigen aandelen en tegen welke koersen, overnames en wat die opleverden, en dividend?
- Hoeveel aandelen kwamen erbij door beloning, en waaraan hangt de bonus van het bestuur?
- Hoeveel aandelen heeft het bestuur zelf, en wat hebben insiders de laatste twaalf maanden gekocht of verkocht?
- Welke zaken doet het bedrijf met zijn eigenaren of bestuurders, en voor hoeveel?
- Wat valt op in de taal van de laatste call? Denk aan maatstaven die verdwenen zijn, doelen die zijn opgeschoven en vragen die niet beantwoord werden. Geef bij elke observatie het citaat, de vindplaats en de vraag die het bij mij oproept.

Begin je antwoord met ## 2.7 Management
```

### 2.8 Pre-mortem

```text
Help mij met een pre-mortem. Lees eerst welke risico's het bedrijf zelf noemt: in een 10-K de koppen van item 1A en de rechtszaken in item 3, in een 20-F de samenvatting van item 3.D en de rechtszaken in item 8.A. Lees de toelichting over voorzieningen en claims erbij.

Stel je daarna voor dat het drie jaar later is en de belegging in dit aandeel flink is tegengevallen. Schrijf het meest waarschijnlijke verhaal over hoe dat is gebeurd, en zet erboven dat het verhaal verzonnen is. Beantwoord daarna het volgende:
- Wat ging er mis, en wanneer werd het zichtbaar?
- Wat deed het met de omzet, de marge of de kasstroom, en hoe reageerde de koers?
- Welke aanname uit mijn analyse klopte als eerste niet?
- Welke vijf tot acht signalen had ik eerder kunnen zien? Neem in elk geval een signaal op dat de belangrijkste aanname uit de gevoeligheidsanalyse toetst tegen het model, een signaal op de kosten of de marge, en een ja-of-neesignaal over bestuur en verslaggeving.

Zet de signalen daarna in een tabel die ik zo op mijn tabblad signalen kan overnemen, met deze kolommen: signaal, drempel (onder of boven de grens), grens als getal, bron (zoals een kwartaalbericht of een call), leidend of volgend, en de waarde per kwartaal over het laatste jaar uit mijn cijfers. Noem eronder de maatstaven die het bestuur niet meer noemt, met de laatste stand en waar die stond.

Begin je antwoord met ## 2.8 Pre-mortem
```

**De signalen volgen.** De tabel uit de pre-mortem neem ik regel voor regel over op het tabblad signalen in het werkboek van het bedrijf, dus het verhaal blijft in het document en de signalen worden parameters die ik volg. Per signaal staan daar de drempel, de grens, de bron en per kwartaal de waarde, met een regel die zelf aangeeft of de drempel geraakt is. Waar de waarde al in financials staat, verwijs ik ernaar in plaats van haar over te typen. Na elk kwartaalbericht vul ik de volgende kolom in. Zo zie ik vroeg of mijn verhaal begint te schuiven, en niet pas als de koers het mij vertelt.

Ik volg twee soorten indicatoren. Een leidende indicator loopt vooruit op de cijfers, zoals de pijplijn van nieuwe vestigingen, het aantal ondertekeningen of de groei per klant. Een volgende indicator laat zien wat er al gebeurd is, zoals de omzetgroei, de marge, de aandelenbeloning en het aantal aandelen. Een leidend signaal is mijn vroege waarschuwing en een volgend signaal bevestigt het. De drempel is het cijfer waarbij ik ga twijfelen. Wordt hij geraakt, dan kijk ik opnieuw met prompt 2.0 en 2.8 en weeg ik daarna alle redenen samen af.

### 2.9 Checks en keuze

```text
Help mij te kiezen of dit aandeel een uitgebreide analyse waard is. Werk in twee stappen.

Stap 1, de drie waardevragen. Stop ik al vóór 2.4, ga dan meteen naar stap 2. Neem anders de twee of drie aannames die volgens de gevoeligheidsanalyse de waarde dragen.
- Stel bij elke aanname de vraag die haar het meest kan veranderen, en zoek het antwoord nu op in de documenten.
- Leg mijn forecast naast de laatste cijfers in een tabel: de aanname, de forecast, het laatste cijfer en je oordeel, dus te voorzichtig, redelijk of te optimistisch.
- Loop daarna alle andere open vragen langs die je in de eigen stukken van het bedrijf kunt opzoeken.
- Wat is de modelwaarde na mijn keuzes?

Stap 2, de checks. De tien directe No Go checks en zes aanvullende vragen staan op https://github.com/keesvanwanrooij/belegger-kees-methode/blob/main/03-Analyseproces/Bijlagen/02-NoGo-Checks.md. Lees die pagina eerst, en vraag mij om de lijst als je haar niet kunt openen. Beantwoord het volgende:
- Wat is per check de uitkomst: geen belemmering, belemmering, onbekend of niet van toepassing? Geef in één regel waarom, met de bron.
- Is er een belemmering die groot genoeg is om te stoppen?
- Welke checks zijn nog onbekend, en wat heb ik nodig om ze te beantwoorden?
- Wat stel je voor: verder onderzoeken, later terugkomen of stoppen? Leg het uit in maximaal tien regels.
- Welke hoogstens vijf open vragen bepalen of dit aandeel een uitgebreide analyse waard is, en welk antwoord zou mij het meest laten twijfelen?
- Welke cijfers uit eerdere antwoorden moet ik verbeteren?

Begin elk antwoord met ## 2.9 Checks en keuze, stap [nummer]
```

De drie waardevragen staan er sinds december 2026 bij. Bij een van mijn analyses zocht ik ze in anderhalf uur op, en daardoor ging mijn modelwaarde 16 procent omlaag en koos ik anders.

### 2.10 Kandidaten vergelijken

```text
Help mij deze kandidaten op volgorde te zetten: [namen en tickers, maximaal tien]. Ik wil weten welk bedrijf een uitgebreide analyse het meest waard is. Gebruik de snelle analyses die ik meegeef en mijn notitie per bedrijf: [wat ik weet en welke zorg ik heb]. Ik zoek twee hoge scores, want een goed bedrijf kan duur zijn en een zwak bedrijf goedkoop. Beantwoord het volgende:
- Welke score van 1 tot 10 krijgt elk bedrijf voor kwaliteit en voor prijs? Geef bij elke score de twee of drie feiten erachter. Bij prijs is 10 een lage waardering tegenover de eigen historie en sectorgenoten.
- Hoe verhoudt de koers zich per bedrijf tot de modelwaarde en de ingeprijsde groei?
- Wat is de volgorde van meest naar minst aantrekkelijk, met per bedrijf één zin waarom?
- Welke vraag kan de volgorde het meest veranderen?

Begin je antwoord met # Volgorde kandidaten, [datum]
```

### 2.11 Beleggingsrapport

```text
Maak van mijn snelle analyse een beleggingsrapport in Word en pdf, uit het sjabloon 05-Resources/Templates/Snelle-Analyse.docx. Zet het in de map van het bedrijf met de ticker en snelle analyse als naam. Gebruik alleen wat in analyse.md en mijn werkboek staat, met mijn keuze uit 2.9, en schrijf in mijn ik-vorm. Ben ik eerder gestopt, maak dan een kort rapport met het voorblad, de managementsamenvatting, de hoofdstukken waar al cijfers voor zijn, de checks en de conclusie.

Houd deze opbouw aan:
- Voorblad: het bedrijf, een ondertitel van één zin, en een tabel met aandeel, datum, koers, auteur en mijn positie.
- Managementsamenvatting op één pagina: wat het bedrijf doet, mijn keuze, een tabel met kerncijfers, een tabel met wat mij aanspreekt en waar ik op let, en de belangrijkste open vraag.
- Inhoud, en dan de hoofdstukken Investment case, Business model, Markt en groeiruimte, Financiële analyse, Waardering, Gevoeligheidsanalyse, Prijs en kwaliteit, Technische analyse, Management, Risico's, Checks en Conclusie. Gevoeligheidsanalyse gaat over de aanname die mijn waardering het meest draagt.
- Bijlagen: kerngegevens, open vragen, bronnen en disclaimer, en mijn weekgrafiek.

Zet in elk hoofdstuk van Business model tot en met Risico's één grafiek met een bijschrift en een bron, en de cijfers in tabellen. Neem in Risico's het pre-mortemverhaal op in een kader met de kop dat het verzonnen is. Gebruik in de conclusie mijn eigen woorden: verder onderzoeken, later terugkomen of stoppen, met mijn voorwaarden. Vermeld de modelwaarde als uitkomst van mijn aannames en niet als koersdoel.

Laat een zin waar mijn mening ontbreekt staan met [mening van Kees nodig], en sluit af met een lijst van die plekken en de cijfers die nog [te controleren] zijn.
```

De stijl staat al in het sjabloon: Inter als letter, getallen in JetBrains Mono, rood als accentkleur en grafieken in blauw, goud en grijs. Dit rapport maak ik na elke snelle analyse, ook als ik stop, want zo kan ik later teruglezen waarom. Wil ik het delen, dan gaat het eerst door [stap 7](../../03-Analyseproces/07-Rapporteren-Publiceren.md).

## Stap 3. Uitgebreid analyseren

Na de snelle analyse weet ik of een aandeel het waard is om helemaal uit te zoeken. In de uitgebreide analyse wil ik het van alle kanten begrijpen, en zoek ik uit of mijn forecast klopt en welke prijs daarbij past. Dat mag honderd uur kosten. Ik ga door tot elke belangrijke vraag een antwoord heeft, of een aanname die ik heb getest.

Elke fase volgt hetzelfde ritme. Ik begin met de open vragen die bij die fase staan en lees daarna de stukken. Aan het eind kies ik wat er in mijn forecast verandert en schrijf ik het hoofdstuk voor mijn rapport. Alleen prompt 3.10 krijgt een nieuw gesprek. Vind ik een duidelijke reden om te stoppen, dan ga ik meteen naar prompt 3.11.

| Prompt | Wat ik al weet uit de snelle analyse | Wat ik nu ga doen |
| --- | --- | --- |
| 3.0 Dossier | De stukken van zes jaar | Alles verzamelen, ook van analisten en concurrenten, en opschrijven waar alles staat |
| 3.1 Historische cijfers | Zes boekjaren en acht kwartalen | Aanvullen tot tien jaar en twintig kwartalen, en elk keerpunt verklaren |
| 3.2 Analisten en consensus | Hoeveel analisten het bedrijf volgen | Het model van elke analist nabouwen en een score geven |
| 3.3 Investment case | Het negatieve verhaal uit de markt | Mijn these met drie pijlers opschrijven, die naast de verwachting van de markt leggen en hoogstens drie onderzoeksvragen kiezen |
| 3.4 Business model | Wat het bedrijf doet en hoe de omzet is opgebouwd | Uitzoeken wat een nieuwe klant of vestiging kost en oplevert |
| 3.5 Markt en concurrentie | Hoe groot de markt is en wie de concurrenten zijn | De verslagen van de concurrenten lezen en bewijs zoeken bij klanten en leveranciers |
| 3.6 Financiële analyse | De cijfers uit de jaarrekening | Elke toelichting onder die cijfers lezen |
| 3.7 Management en governance | De guidance, de beloftes en de laatste call | Mensen, eigenaren, beloning en acht calls onderzoeken |
| 3.8 Risico's | Een verzonnen verhaal over hoe het misgaat | Alle risico's lezen die het bedrijf zelf meldt en mijn eigen idee aanvallen |
| 3.9 Forecast en waardering | Eén modelwaarde | De forecast vastzetten en drie scenario's met een rendement per jaar maken |

Tussen 3.4, 3.5, 3.6 en 3.7 ligt geen vaste volgorde. Ik begin met de fase die mijn belangrijkste aanname test, want dan weet ik het snelst of mijn idee klopt.

### 3.0 Dossier

```text
Ik ga een uitgebreide analyse doen van [bedrijf] met ticker [ticker]. Lees eerst mijn hele snelle analyse en het werkboek. In dit gesprek stel ik je per fase een vraag en elk antwoord bouwt voort op het vorige. In deze fase verzamel je alles en schrijf je op waar het staat. De conclusies komen later. Werk in vier stappen.

Stap 1, documenten. Vul de map Documents aan met:
- de jaarverslagen van tien boekjaren, en de kwartaal- of halfjaarberichten en persberichten van vijf jaar;
- het prospectus, ook als het bedrijf al langer genoteerd is, en eerdere prospectussen;
- het beloningsverslag of de proxy statement (DEF 14A), met de agenda van de laatste aandeelhoudersvergadering;
- de 8-K's van de laatste drie jaar over een nieuwe accountant (item 4.01), oude cijfers die niet meer kloppen (4.02), een vertrek in het bestuur (5.02) en de uitslag van een stemming (5.07). Buiten de Verenigde Staten zijn dat 6-K's of berichten op de site van de beurs;
- de transcripts van de laatste acht calls en de laatste beleggersdag;
- de leningen en andere grote contracten uit de lijst met bijlagen: item 15 van een 10-K of item 19 van een 20-F. Waar het bedrijf zijn stukken publiceert staat in item 1 van een 10-K of item 10.H van een 20-F.

Stap 2, analisten en concurrenten.
- Zet op het tabblad analisten iedereen die het bedrijf volgt: naam, huis, volgt sinds, het laatste oordeel en koersdoel met datum en het vorige koersdoel. Download hun openbare rapporten van de laatste twee jaar naar Documents/Analisten. De naam is JJMMDD, huis, analist en een korte titel in het Nederlands, zoals 260115 [huis] [analist] Meer winkels en minder marge.pdf. Zeg per analist of je het hele model kunt lezen, een deel of alleen het koersdoel, en geef een link bij wat je niet kon downloaden.
- Stel drie tot vijf concurrenten voor, met per naam één zin waarom. Neem er ook een bij die beter is en een die het slecht deed. Download na mijn akkoord van elk de jaarverslagen die samen zes boekjaren beslaan, het laatste kwartaalbericht en de laatste call naar Documents/Concurrenten.

Stap 3, leeswijzer en eigenaren.
- Open elk bestand en controleer de periode. Vul op het tabblad leeswijzer bij het laatste jaarverslag en het prospectus de pagina van elk onderdeel in. Geef ook elke toelichting bij de jaarrekening en elk ander document een regel, zoals de kwartaalberichten, de leningen, de calls en de verslagen van concurrenten. Zet bij elk document de tabellen die ik later kan gebruiken.
- Zet wat ik in de snelle analyse al las op ja, met wat ik toen vond. Las ik het toen niet, zoals de samenvatting van het prospectus, lees het dan nu.
- Vink meteen af wat leeg is. In een 10-K zijn dat meestal item 1B, 4, 9C en 16. In een 20-F zijn dat item 1, 2, 3.B, 3.C, 4A, 6.F, 7.C, 9.B, 9.D, 9.E, 9.F, 10.A, 10.F, 10.G, 10.I, 10.J, 12.A, 12.B, 12.C, 13, 16, 16D, 16H, 16I en 17. Staat er toch iets, geef het dan een fase.
- Zoek in het register van de beurs of de toezichthouder wie de grote eigenaren zijn, wie er in drie jaar kocht en verkocht, en wanneer er aandelen bij komen door een lock-up, opties of een omwisseling. Zet dat op het tabblad management.

Stap 4, het startpunt.
- Wat veranderde er sinds de snelle analyse? Noem nieuwe cijfers, de koers en nieuws, en zeg welk cijfer of welke conclusie daardoor verandert.
- Zet op main de rekendatum, de koers en het aantal aandelen vast, want alle hoofdstukken rekenen daarmee. Zet op aannames de modelwaarde uit 2.9 als startpunt, vóór de eerste wijziging.
- Vraag mij naar mijn eigen waarde voor de drie aannames die de waarde dragen, elk met laag, hoog en de reden. Die leggen we vast op aannames voordat ik het eerste analistenrapport open.
- Loop alle open vragen uit de snelle analyse langs. Zoek eerst op wat al in de documenten staat en geef de rest een fase.

Geef aan het eind een tabel met wat er is en wat ontbreekt, met een link.

Begin elk antwoord met ## 3.0 Dossier, stap [nummer]
```

### 3.1 Historische cijfers

```text
Help mij te begrijpen hoe het bedrijf hier is gekomen. Werk in vier stappen.

Stap 1, de geschiedenis. Lees het prospectus en het oudste jaarverslag, en in een 20-F ook item 4.A. Hoe het bedrijf zijn segmenten indeelt en welk seizoen het heeft, staat in item 1 van een 10-K of item 4.B van een 20-F. Beantwoord het volgende:
- Hoe is het bedrijf ontstaan, en wat probeerde het dat mislukte?
- Wat zijn de vijf tot tien keerpunten? Geef per keerpunt het jaar, wat er gebeurde, wie toen de leiding had en wat de cijfers deden.
- Welke uitleg uit het prospectus klopt nog, en welke cijfers publiceert het bedrijf niet meer?

Stap 2, invullen. Vul het werkboek aan tot tien boekjaren en twintig kwartalen, of tien halfjaren. Is het bedrijf korter genoteerd, neem dan alles wat er is, ook uit het prospectus.
- Gebruik de jaarrekening in item 8 van een 10-K of item 18 van een 20-F. In oudere verslagen staat vaak een tabel met vijf jaar cijfers, in item 6 van een 10-K of item 3.A van een 20-F.
- Vul dezelfde rijen in als in mijn snelle analyse, ook de guidance. Zijn jaren door een overname of nieuwe regels niet goed te vergelijken, meld dat dan.
- Geeft een verslag alleen cijfers vanaf het begin van het boekjaar, trek dan het vorige kwartaalbericht ervan af. Reken het vierde kwartaal uit als het jaar min de eerste negen maanden.
- Zijn cijfers later herzien, gebruik dan de nieuwste versie en zet de oude in een opmerking.
- Controleer of vier kwartalen samen het jaar geven en of de balans sluit, en zoek tien getallen uit mijn snelle analyse nog eens op in het verslag. Laat een ontbrekend getal leeg en noem het.
- Zet per kwartaal in één zin op notes wat er gebeurde, zoals een prijsverhoging, een overname, een nieuwe CEO of een gemiste verwachting, met de bron.

Stap 3, lezen. Lees per jaar in item 7 van een 10-K of item 5.A van een 20-F waardoor de omzet en de kosten veranderden. Beantwoord het volgende:
- Welke perioden zie je in de tien jaar, zoals snelle groei, een dip of herstel, en in welke periode zit het bedrijf nu?
- Hoeveel van de omzetgroei kwam per jaar van volume, prijs, mix, overnames en valuta?
- Hoe ontwikkelt de groei zich per kwartaal tegenover hetzelfde kwartaal een jaar eerder, per segment? Wanneer versnelde of vertraagde ze, en wat gebeurde er toen?
- Welk seizoenspatroon zit erin, en wijkt het laatste jaar daarvan af?
- Hoe bewegen de brutomarge en de operationele marge over telkens vier kwartalen samen, en welke kostenpost veroorzaakt elke omslag?
- Lopen de voorraden, de debiteuren of de vooruitbetaalde omzet harder op dan de omzet? In welk kwartaal begon dat?
- Welke maatstaf veranderde als eerste, en hoeveel kwartalen later volgden de omzet of de marge?
- Hoe deed het bedrijf het in het slechtste kwartaal, en hoe lang duurde het herstel?
- Past het tempo van de laatste vier kwartalen bij het eerste jaar van mijn forecast?

Stap 4, het hoofdstuk Historische cijfers. Daarin staan de keerpunten in een tijdlijn, aangevuld met de omslagen die je in stap 3 in de kwartalen vond, een tabel met tien jaar omzet, groei, marge, winst, vrije kasstroom en aandelen, een grafiek van de groei en de marge per kwartaal, en hoe het bedrijf door zijn slechtste jaar kwam.

Begin elk antwoord met ## 3.1 Historische cijfers, stap [nummer]
```

### 3.2 Analisten en consensus

```text
Help mij elke analist te begrijpen die dit bedrijf volgt. Ik wil weten hoe hun model werkt, hoe betrouwbaar hun oordeel is en wat ik in mijn eigen model heb gemist. Lees de hele rapporten en noem bij elk cijfer het rapport en de pagina. Heb je alleen een samenvatting of nieuwsbericht, zeg dat dan. Houd het bij beroepsmatige informatie. Werk in vier stappen, en geef in stap 2 één analist per antwoord.

Stap 1, het overzicht. Werk de lijst op het tabblad analisten bij en zet de analist van wie het meeste te lezen is bovenaan. Welk huis heeft een band met het bedrijf, bijvoorbeeld als bank bij de beursgang? Geef de analisten van wie alleen een koersdoel bekend is samen in één tabel, met een score en één zin waarom.

Stap 2, het onderzoek per analist. Lees eerst alle rapporten van deze analist en beantwoord dan het volgende:
- Wie is het? Geef de functie, de loopbaan en opleiding voor zover openbaar, sinds wanneer de analist dit bedrijf volgt en welke andere bedrijven.
- Hoe werkt het model? Bouw het na van omzet tot koersdoel: de omzet per segment met volume en prijs, de marges, elke grote kostenpost, de belasting, de kasstroom, het aantal aandelen en de waardering met P/E of discount rate. Reken het koersdoel na. Kom je er niet op uit, laat dan zien welk deel ontbreekt. Kloppen de cijfers over het verleden met het jaarverslag, en sluit de balans?
- Waar draait het model om? Noem de twee of drie aannames die het koersdoel dragen, en zeg per aanname of ze komt uit eigen onderzoek, de historie of de verwachting van het bestuur.
- Waarom komt de analist ergens anders uit dan ik? Zet de aannames naast mijn forecast en vervang ze één voor één in een kopie van mijn model, tot je van mijn modelwaarde bij die van de analist bent. Geef per stap het effect per aandeel en zeg wie het beste bewijs heeft.
- Hoe goed waren eerdere verwachtingen? Leg de verwachte omzet en winst per jaar naast de uitkomst. Veranderde het koersdoel vóór of na de cijfers en de koers?
- Wat vraagt de analist? Zijn er transcripts, zet dan elke vraag in een tabel: datum, onderwerp, de vraag in één zin, welk cijfer de analist zoekt, of er een duidelijk antwoord kwam en of de analist doorvroeg. Zonder transcript haal je de twijfel uit de rapporten.
- Hoe is het taalgebruik? Beschrijf het vaste patroon en wat er veranderde. Pas het metamodel uit NLP toe op de twee belangrijkste uitspraken: wat neemt de analist aan en wat blijft weg? Citeer maximaal twintig woorden per uitspraak.
- Hoe betrouwbaar is het oordeel, van 1 tot 10? Geef 0, 1 of 2 punten voor elk onderdeel, met de reden: eerdere verwachtingen die uitkwamen, een model dat je kunt narekenen, eigen onderzoek, op tijd bijgesteld, en onafhankelijkheid met kennis van het bedrijf. Wat je niet kunt beoordelen krijgt 0 punten. De laagste score is 1.
- Welke feiten over het bedrijf leer ik van deze analist? Zoek elk feit op in de stukken van het bedrijf zelf, want vaak staat het in een verslag dat ik al heb.
- Wat hebben wij gemist? Noem elke aanname, bron of berekening waarmee mijn model beter wordt, ook als mijn waarde daardoor daalt. Zet haar op het tabblad aannames met de fase waarin we haar kunnen testen.

Sluit elke analist af met een profiel van vijf zinnen: hoe het model werkt, waar het sterk is, waar het zwak is, de score en waarvoor ik deze analist gebruik.

Stap 3, de vergelijking.
- Zet alle analisten in één tabel: score, oordeel, koersdoel, omzetgroei, marge, waarderingsmethode en de belangrijkste aanname. Welke aanname delen ze zonder die te controleren, waarover verschillen ze, en wat rekent niemand uit?
- Tel het verschil met mijn model over alle analisten op per aanname. Zo zie ik een patroon dat per analist niet opvalt.
- Zaten de verwachtingen van analisten de laatste acht kwartalen vaker te hoog of te laag, en hoeveel?
- Reken elk koersdoel terug naar vandaag. Een koersdoel geldt voor twaalf maanden na de publicatie, tenzij het rapport iets anders zegt. Een doel van december 2026 is dus voor december 2027. Deel het door 1 plus mijn discount rate, tot de macht van het aantal jaren dat nog over is.
- Reken het gewogen gemiddelde van die teruggerekende koersdoelen uit, met de score als gewicht. Tel alleen koersdoelen mee van na de laatste jaar- of halfjaarcijfers, één per huis en in dezelfde valuta. Geef ook het gewone gemiddelde, de hoogste en de laagste, en leg ze naast mijn modelwaarde.
- Wijkt mijn modelwaarde meer dan 20 procent af, verklaar dan het hele verschil per aanname, en schrijf bij elke aanname op welk bewijs de analist heeft en welk bewijs ik heb. Of mijn aanname verandert, kies ik pas in de fase waarin we die testen.

Stap 4, het hoofdstuk Analisten en consensus. Daarin komt:
- wie het bedrijf volgen, in één alinea en een tabel met huis en analist, volgt sinds, oordeel, koersdoel met datum, wat er te lezen is en de score. De profielen gaan naar bijlage B;
- de consensus: omzet en winst per aandeel voor drie jaar, uit rapporten van na de laatste cijfers, met de laagste, het gemiddelde, de hoogste en mijn forecast;
- hoe hun modellen werken: waar de groei vandaan komt, hoe ze het koersdoel berekenen en waar dat zwak is;
- hoe goed eerdere verwachtingen waren;
- een grafiek met de waarde per aandeel als elke analist gelijk krijgt, naast mijn modelwaarde;
- wat ik van hen leerde en wat ze allemaal laten liggen.

Begin elk antwoord met ## 3.2 Analisten en consensus, [stap of naam]
```

De scores, het gewogen koersdoel en de consensus staan op het tabblad analisten, met een blok per analist. Heb ik meer dan vijf analisten met een rapport, dan kopieer ik een blok. Een afwijkend koersdoel bewijst niet dat ik fout zit, want analisten nemen veel van elkaar en van het bestuur over. Ik wil alleen wel kunnen uitleggen waar het verschil vandaan komt. De grens van 20 procent is een richtlijn. Welke informatie ik verzamel staat bij [analistenonderzoek](../Analistenonderzoek.md).

### 3.3 Investment case

```text
Help mij mijn investment case op te schrijven: wat denk ik, wat gelooft de markt en hoe zie ik straks wie gelijk heeft? Gebruik de analisten uit 3.2, de grote aandeelhouders uit 3.0, mijn open vragen en artikelen over het bedrijf van de laatste twaalf maanden. Zeg welke bronnen je niet kon openen. Wat het bestuur zelf verwacht staat in item 7 van een 10-K of item 5.A van een 20-F, en de koppen van de risico's staan in item 1A of 3.D. Werk in vier stappen.

Stap 1, mijn these. Stel mij eerst drie open vragen met de cijfers erbij, en wacht op mijn antwoord: waarom zou ik dit aandeel kopen, aan welke aanname twijfel ik het meest, en welk cijfer zou mij van gedachten laten veranderen?
- Schrijf daarna mijn these in vijf zinnen: wat het bedrijf gaat doen met een cijfer en een jaar, waarom dat lukt, wat de koers nu verwacht, wat het aandeel dan waard is, en bij welk cijfer ik binnen een jaar ga twijfelen.
- Welke drie pijlers dragen die these? Begin bij de drie aannames die ik in 3.0 vastlegde. Geef per pijler mijn waarde, het effect per aandeel bij de slechtste waarde die ik daar opschreef, het sterkste bewijs ervoor en ertegen, en het cijfer waarbij ik ga twijfelen.
- Wat verdien ik per jaar als de P/E vijf jaar gelijk blijft? Neem de P/E op mijn winst per aandeel van het lopende jaar, en reken met de winst per aandeel van jaar 5 en het deel van de winst dat nu als dividend wordt betaald. Leg de uitkomst naast mijn rendementseis, de discount rate op financials, en zeg hoe ver de P/E mag dalen voordat ik die niet meer haal. Maakt het bedrijf nog geen gewone winst, zeg dan welke P/E het in jaar 5 nodig heeft en leg die naast volwassen concurrenten.

Stap 2, wat de markt gelooft. Beantwoord het volgende:
- Zet drie verwachtingen naast elkaar voor omzet, marge en winst per aandeel over drie jaar: de koers, de consensus uit 3.2 en mijn forecast. Voor de koers verander je alleen mijn omzetgroei, elk jaar evenveel, tot de modelwaarde gelijk is aan de koers. Zet onder elke kolom hoeveel klanten, vestigingen of producten dat in jaar 3 vraagt.
- Verwacht ik meer of minder dan de koers, dan de analisten en dan het bestuur zelf? Geef bij elk het grootste verschil, mijn bewijs en waarom zij het anders zien.
- Hoe kwam de koers hier? Splits de verandering van de laatste twee jaar, en die sinds de hoogste koers, in winst per aandeel, P/E en valuta. Leg de koers naast die van concurrenten en de index, en geef bij elke grote stijging of daling de datum, de oorzaak en de bron.
- Wie verkoopt er, en moet die verkopen?
- Over welk cijfer zijn optimisten en pessimisten het oneens? Geef van elk de sterkste versie in drie zinnen, met de cijfers die ze gebruiken.
- Welke gebeurtenissen laten in de komende achttien maanden zien wie er gelijk heeft? Geef de datum, het cijfer met mijn verwachting naast die van de markt, en bij welke uitkomst mijn these sterker of zwakker wordt.
- Haal ik mijn rendementseis alleen met een hogere P/E, waarom zou die dan komen? Kunnen we dat niet uitleggen, noem dat dan als sterke reden tegen het aandeel en leg het naast de redenen ervoor.

Stap 3, mijn onderzoeksvragen. Stel zes vragen voor die een pijler toetsen, en begin met de waardevragen uit 2.9 die nog open zijn. Een goede vraag heeft nog niemand beantwoord, is te beantwoorden uit openbare bronnen en kan mijn keuze veranderen. Zet de vraag met het grootste effect per aandeel bovenaan en werk er hoogstens drie uit:
- de vraag met de maatstaf en de periode;
- wat ik verwacht, welk cijfer dat steunt en bij welk cijfer ik ga twijfelen;
- het document of de bron waar het antwoord kan staan, en de fase;
- wat elke uitkomst met de modelwaarde doet.
Zet daarna fase 3.4 tot en met 3.7 op volgorde, met de fase die de belangrijkste aanname test vooraan. Wacht op mijn keuze.

Stap 4, het hoofdstuk Investment case. Gebruik mijn antwoorden uit stap 1 als mijn mening en vraag alleen wat er sindsdien veranderde. Dit is de eerste versie, en bij 3.11 maken we hem af. Begin met mijn these in vijf zinnen en een tabel met de drie pijlers. Daarna komen de tabel met de drie verwachtingen, waar ik meer of minder verwacht dan de koers, de analisten en het bestuur, wat ik per jaar verdien als de P/E gelijk blijft, de gebeurtenissen met hun datum, en de vragen die mijn keuze bepalen.

Begin elk antwoord met ## 3.3 Investment case, stap [nummer]
```

De markt hoeft van mij niet altijd ongelijk te hebben. Groeit de winst per aandeel hard genoeg, dan haal ik mijn rendement ook als de P/E gelijk blijft, en dat is een sterke reden om door te gaan. Ik kijk daarvoor vijf jaar vooruit, want de tien jaar met een lagere P/E reken ik bij 3.9 door. Reken ik op een hogere P/E, dan wil ik kunnen uitleggen waarom die komt. Lukt dat niet, dan is dat een sterke reden om te stoppen, want de fasen hierna kosten de meeste uren. Ik kies met alle redenen samen.

### 3.4 Business model

```text
Help mij uitzoeken waardoor het bedrijf groeit, wat die groei kost en of dat zo kan doorgaan. Het verdienmodel en het omzetmodel staan al in mijn snelle analyse, dus bouw daarop voort. Lees in een 10-K item 1 over strategie, producten, klanten, verkoop, productie, leveranciers en personeel, item 2, en uit item 7 de maatstaven, de resultaten per segment en de investeringen. In een 20-F zijn dat item 4.B, 4.D, 5.A, 5.B over investeringen en 6.D. Lees de toelichtingen over omzet, segmenten, grote klanten en kosten per soort erbij, en in het prospectus het hoofdstuk Business. Werk in vijf stappen.

Stap 1, wat veranderde er? Leg het laatste jaarverslag naast dat van een, drie en vijf jaar geleden.
- Wat veranderde er in hoe het bedrijf zijn klanten, producten, prijzen en strategie beschrijft?
- Welke maatstaven kwamen erbij, verdwenen of kregen een andere definitie?
- Hoeveel van de omzetgroei van de laatste vijf jaar kwam van bestaande klanten of vestigingen en hoeveel van nieuwe?

Stap 2, klant en product.
- Geef mij een lijst waarmee ik het product in een uur zelf kan beoordelen: kopen, uitproberen of een vestiging bezoeken, en vergelijken met twee concurrenten. Verwerk daarna wat ik zag.
- Welke vijf producten of diensten dragen de omzet, hoe oud zijn ze en wat komt erna?
- Maak per jaar een tabel: klanten aan het begin, nieuw, gestopt en aan het eind, aankopen en omzet per klant, en de kosten van een nieuwe klant. Geeft het bedrijf er een paar, reken de rest dan uit en laat zien hoe.
- Welke groep klanten betaalt het meest, en groeit die groep? Wat gebeurt er met mijn plafond als ik met die groepen reken in plaats van met één gemiddelde klant?

Stap 3, wat kost groei? Kies de kleinste eenheid waarmee het bedrijf groeit, zoals een klant, een vestiging, een machine of een contract. Groeit het op twee manieren, zoals met winkels en online, reken ze dan allebei uit.
- Wat kost één nieuwe eenheid, wat brengt ze per jaar op na de directe kosten, hoe lang blijft ze en na hoeveel tijd is ze terugverdiend? Laat de berekening zien. Geeft het bedrijf het niet, reken dan met een lage en een hoge schatting.
- Wordt een nieuwe eenheid beter of slechter dan die van drie jaar geleden?
- Waar gaat elke extra 100 aan omzet heen? Vergelijk per kostenpost de stijging van de kosten met de stijging van de omzet over drie jaar en over de laatste twaalf maanden, en leg mijn forecast voor volgend jaar ernaast.
- Wat is het rendement op het geïnvesteerde kapitaal per jaar, en wat leverde het extra kapitaal van de laatste vijf jaar op?

Stap 4, wat betekent dit voor mijn forecast?
- Welke parameters hangen samen? Denk aan nieuwe vestigingen die klanten weghalen bij bestaande of een lagere prijs die meer volume geeft.
- Hoeveel nieuwe eenheden, investeringen en mensen vraagt mijn forecast, en deed het bedrijf dat ooit eerder in één jaar?
- Waar houdt de groei op, en welke parameter raakt als eerste zijn grens?
- Wat is het antwoord op mijn onderzoeksvragen, voor zover deze fase het geeft?

Stap 5, het hoofdstuk Business model. Daarin staat hoe het bedrijf geld verdient en waar elke 100 aan omzet blijft, wie de klant is met de tabel per jaar, wat één nieuwe eenheid kost en oplevert, en waar de groei ophoudt.

Begin elk antwoord met ## 3.4 Business model, stap [nummer]
```

### 3.5 Markt en concurrentie

```text
Help mij uitzoeken of het bedrijf zijn plek in de markt kan houden. De grootte van de markt en de namen van de concurrenten staan al in mijn snelle analyse. Zoek nu het bewijs buiten het bedrijf. Lees in een 10-K item 1 over concurrentie, onderzoek, technologie, merken en patenten. In een 20-F zijn dat item 4.B over de markt, de concurrentie en de technologie, en item 5.C. Lees van elke concurrent dezelfde stukken, met item 7 of 5.A voor hun cijfers en de toelichting over segmenten. Werk in vier stappen.

Stap 1, de bedrijfstak. Lees eerst de sectorpagina in 05-Resources/Sectoren en het hoofdstuk Industry overview uit het nieuwste prospectus in deze bedrijfstak.
- Hoe groot is de markt volgens twee bronnen, hoe hard groeit hij en wie betaalde voor het onderzoek?
- Hoe loopt de keten van grondstof tot klant? Wie verdient waar het meest, en van wie hangt het bedrijf af?
- Hoeveel aanbod kwam er in vijf jaar bij, zoals winkels, fabrieken, merken of reclamegeld, en groeit het harder dan de vraag?
- Welke techniek, zoals AI, kan het werk van dit product goedkoper doen?

Stap 2, de concurrenten.
- Wat schrijven en zeggen zij over dezelfde klanten, prijzen en markt, en waar spreken ze mijn bedrijf tegen?
- Zet alle bedrijven in één tabel over het laatste boekjaar, met de omzetgroei per jaar over vijf jaar: brutomarge, operationele marge, verkoopkosten en R&D als percentage van de omzet, investeringen, rendement op kapitaal, nettoschuld en P/E. Gebruik hun eigen verslagen en zeg waar IFRS en US GAAP het beeld veranderen.
- Wie won en wie verloor marktaandeel, per jaar, en waardoor?
- Welke concurrent is beter dan mijn bedrijf, en waarom koop ik die niet?
- Welke vijf tot acht bedrijven stonden eerder op dezelfde plek, ook mislukte? Wat gebeurde er in de tien jaar daarna met hun omzet, marge en koers?

Stap 3, de klanten.
- Waarom kiezen klanten dit bedrijf en waarom gaan ze weg? Zoek beoordelingen, forums en vergelijkingssites, groepeer de klachten en kijk of ze over twee jaar toe- of afnemen.
- Wat betaalt een klant hier en bij de concurrenten voor hetzelfde? Geef prijzen met datum.
- Wat kost overstappen een klant in geld, tijd en gedoe?
- Wat laten leveranciers, partners, vacatures en bezoekcijfers zien over de groei?
- Beschrijf hoe een nieuwe concurrent met veel geld dit bedrijf zou aanvallen. Wat houdt die tegen?
- Klopt het plafond uit mijn snelle analyse nog als je het van onderaf berekent, dus aantal mogelijke klanten maal wat ze uitgeven?
- Wordt de positie sterker, blijft ze gelijk of wordt ze zwakker? Geef drie feiten die niet van het bedrijf zelf komen.
- Wat is het antwoord op mijn onderzoeksvragen, voor zover deze fase het geeft?

Zeg bij elke bron hoe betrouwbaar die is. Een paar beoordelingen zijn een aanwijzing en nog geen bewijs.

Stap 4, het hoofdstuk Markt en concurrentie. Daarin staan de grootte en de groei van de markt met de bron, de tabel met concurrenten, wie er marktaandeel won en waardoor, de prijs voor hetzelfde product bij twee concurrenten, en hoe groot het bedrijf kan worden.

Begin elk antwoord met ## 3.5 Markt en concurrentie, stap [nummer]
```

### 3.6 Financiële analyse

```text
Help mij uitzoeken of ik de cijfers kan vertrouwen, hoeveel er echt wordt verdiend en of het bedrijf slechte jaren kan betalen. Lees alle toelichtingen (notes) bij de jaarrekening van het laatste jaarverslag, van de eerste tot de laatste. Leg het jaarverslag van een jaar en van drie jaar eerder ernaast.

Lees in een 10-K item 8, 9, 9A, 14 en 15, en uit item 7 de stukken over schattingen, bijzondere posten, aangepaste cijfers, belasting, liquiditeit en verplichtingen. Ontbreken de aangepaste cijfers in item 7, dan staan ze in het persbericht of achter in de proxy statement. In een 20-F zijn dat item 4.C, 5.A, 5.B, 5.E, 10.C, 10.D, 15, 16C, 16F en 18, en bij een Chinees bedrijf ook het begin van item 3 over geld binnen de groep. Werk in zeven stappen.

Stap 1, de lijst en de accountant. Geef alle toelichtingen met nummer, titel en pagina. Welke kwamen er sinds drie jaar bij en welke verdwenen? Wat vond de accountant het moeilijkst te controleren, werkt de interne controle, sinds wanneer controleert deze accountant en wat verdient die met ander werk?
Stap 2, de winst: de grondslagen, de schattingen, subsidies en rente, eenmalige posten en belasting.
Stap 3, de bezittingen: cash, debiteuren, voorraad, vaste activa, leases, goodwill en merken, en belangen in andere bedrijven.
Stap 4, de schulden: crediteuren en geld van anderen, vooruitbetaalde omzet, leningen met hun looptijden (onder IFRS bij de financiële risico's, onder liquidity risk), pensioenen, verplichtingen en garanties.
Stap 5, de groep: de structuur, de dochterbedrijven, de cijfers van alleen de moeder, en hoe winst en cash uit een dochter bij de aandeelhouder komen.

De toelichtingen over omzet, segmenten en kosten lees ik in 3.4, die over aandelen, overnames en verbonden partijen in 3.7, en die over rechtszaken, valuta en rente in 3.8.

Zet er in stap 2 tot en met 5 bij wat elke toelichting betekent voor de winst, de kasstroom, de schuld of het aantal aandelen. Werk per stap de drie belangrijkste toelichtingen uit en reken na wat je kunt.

Stap 6, het oordeel. Beantwoord het volgende:
- Waarom verschillen de winst en de vrije kasstroom over tien jaar bij elkaar opgeteld?
- Welke schatting van het bestuur kan de winst het meest veranderen, en hoeveel?
- Wat is de winst zonder rente, subsidies en tijdelijk belastingvoordeel, en met de eenmalige posten die steeds terugkomen als gewone kosten?
- Welk deel van de investeringen is onderhoud en welk deel is groei?
- Is de cash er echt, en hoeveel daarvan is vrij? Deel de ontvangen rente door de gemiddelde cash. Haal eraf wat geblokkeerd is, van klanten is of vastzit in een land of dochterbedrijf.
- Wat moet het bedrijf de komende vijf jaar per jaar betalen aan schuld, leases en andere verplichtingen, en welk deel van de schuld loopt binnen twee jaar af? Zet de looptijden onderaan financials.
- Houdt het bedrijf het vol als de omzet twee jaar achter elkaar 20 procent daalt? Reken de kasstroom en de schuldvoorwaarden door.
- Waar zegt een toelichting iets anders dan de rest van het verslag?
- Wat is het antwoord op mijn onderzoeksvragen, voor zover deze fase het geeft?

Stap 7, het hoofdstuk Financiële analyse. Daarin staan de winst zonder bijzondere posten, de weg van winst naar vrije kasstroom over tien jaar, een tabel met cash, schuld en looptijden, de berekening van twee slechte jaren, en wat de accountant het moeilijkst vond. De lijst met alle toelichtingen gaat naar bijlage C.

Begin elk antwoord met ## 3.6 Financiële analyse, stap [nummer]
```

### 3.7 Management en governance

```text
Help mij te beoordelen of ik dit bestuur mijn geld zou toevertrouwen als het morgen een nieuw bedrijf begon.

Lees in een 10-K item 5, 9B en de statuten uit item 15, en in item 1 de stukken over bestuurders en overnames. Item 10, 11, 12 en 13 verwijzen meestal naar de proxy statement (DEF 14A), dus lees daar de hoofdstukken over governance, beloning, aandeelhouders en verbonden partijen. In een 20-F zijn het item 6.A, 6.B, 6.C, 6.E, 7.A, 7.B, 8.A over dividend, 10.B, 14, 16A, 16B, 16E, 16G en 16J. Lees de toelichtingen over eigen vermogen, aandelenbeloning, winst per aandeel, overnames en verbonden partijen erbij, en de brieven aan aandeelhouders. Werk in zes stappen.

Stap 1, de mensen.
- Wie zijn de oprichter, de voorzitter, de CEO, de financieel directeur en de twee mensen daaronder? Geef hun loopbaan, hun jaren bij het bedrijf en hoe hun vorige bedrijf het deed.
- Wat hangt aan één persoon, en wie neemt het over?
- Hoe wordt de bonus berekend? Reken de laatste bonus na en zeg welk gedrag deze regels belonen.
- Wie vertrok er, vooral bij financiën en controle? Kijk in de 8-K's, 6-K's of beursberichten uit 3.0. Wie in de raad kan de CEO echt tegenspreken?
- Hoeveel personeel vertrekt er per jaar, volgens item 1 van een 10-K, item 6.D van een 20-F of het duurzaamheidsverslag? Wat zeggen medewerkers over de leiding?

Stap 2, de eigenaren.
- Wie heeft de macht? Zet het deel van de stemmen naast het deel van het bezit.
- Welke zaken doen eigenaren en bestuurders met het bedrijf, voor hoeveel en tot wanneer?
- Wat kochten en verkochten bestuurders in drie jaar, tegen welke koers, welk deel van hun bezit en volgens een vast plan of niet?
- Hoeveel aandelen kunnen er nog bij komen of vrijkomen, en wanneer?

Stap 3, het geld.
- Tel de kasstroom van de laatste vijf jaar op en laat zien waar elke 100 heen ging: groei, overnames, inkoop, dividend, schuld of de bankrekening.
- Wat leverde elke overname op tegenover de prijs, en is er later op afgeschreven?
- Tegen welke gemiddelde koers en P/E kocht het bedrijf aandelen in, en hoeveel daarvan verdween weer door nieuwe aandelen voor het personeel?
- Waar ging de opbrengst van de beursgang heen, naast wat er in het prospectus stond?

Stap 4, de beloftes en de taal. De guidance voor de omzet staat met de uitkomst al in financials. Zet de andere guidance van vijf jaar, zoals marge en winst per aandeel, met de uitkomst op het tabblad management.
- Is het bestuur gemiddeld te voorzichtig of te optimistisch? Reken mijn forecast door met dat gemiddelde verschil, en zeg of ik de guidance kan gebruiken.
- Lees de laatste acht calls op volgorde en vergelijk elke spreker met zijn eigen eerdere uitspraken. Welke doelen werden vager, schoven op of verdwenen, en in welke call gebeurde dat?
- Zet elke belofte uit 2.7 en uit deze calls op het tabblad management, met de datum, wat ervan kwam, je oordeel en de bron.
- Welke vragen kregen geen duidelijk antwoord? Zet de vraag, het antwoord en het ontbrekende getal naast elkaar.
- Welke woorden komen erbij als het slechter gaat, en welke uitleg verschoof van eigen keuzes naar de omstandigheden?
- Pas het metamodel uit NLP toe op de vijf belangrijkste uitspraken: wie precies, hoeveel, wanneer en vergeleken waarmee?
- Wat laten de cijfers van een of twee kwartalen later zien bij elke observatie?
Een taalobservatie is een aanleiding om in de cijfers te zoeken en bewijst geen bedoeling. Geef het citaat van maximaal twintig woorden, de spreker en de datum.

Stap 5, vragen aan het bedrijf. Geef eerst het antwoord op mijn onderzoeksvragen, voor zover deze fase het geeft. Kies daarna, als ook 3.4, 3.5 en 3.6 klaar zijn, uit alle open vragen hoogstens vijf die ik aan investor relations kan stellen. Neem een vraag met een groot effect, waarvan het antwoord niet in de stukken staat en die een bedrijf mag beantwoorden, zoals een telling die het eerder wel gaf, twee cijfers die niet op elkaar aansluiten of de stand van een aangekondigd plan. Schrijf één korte mail in het Engels, met bij elke vraag de pagina die haar oproept. Ik verstuur hem zelf. Zet deze vragen op gevraagd, met bij Wanneer de datum waarop ik een antwoord verwacht. Maak van elke andere vraag die alleen het bedrijf kan beantwoorden een aanname met laag, midden en hoog, en zeg hoe we haar testen en met welk signaal we haar volgen.

Stap 6, het hoofdstuk Management en governance. Geef daarin antwoord op de hoofdvraag, met de drie feiten die het dragen en het sterkste feit dat ertegen pleit. Neem een tabel op met beloftes en uitkomst, een met waar elke 100 heen ging en een met eigenaren en hun transacties.

Begin elk antwoord met ## 3.7 Management en governance, stap [nummer]
```

### 3.8 Risico's

```text
Help mij alle risico's te lezen die het bedrijf zelf meldt en daarna mijn eigen idee aan te vallen.

Lees in een 10-K item 1A, 1C, 3 en 7A, en uit item 1 de stukken over regelgeving en duurzaamheid. In een 20-F zijn dat item 3.D, 4.B over regelgeving, duurzaamheid, verzekering, data en rechtszaken, 8.A over rechtszaken, 11 en 16K, en bij een Chinees bedrijf ook het begin van item 3 over vergunningen. Lees ook de tekst voorin over uitspraken die op de toekomst gaan (forward-looking statements), en de toelichtingen over voorzieningen, claims, valuta en rente. Werk in vier stappen.

Stap 1, regels en politiek.
- Welke vergunning, prijsregel, belasting of subsidie draagt de omzet of de winst, en voor welk deel?
- Lees de belangrijkste regel en het laatste voorstel bij de toezichthouder zelf. Wat staat er, voor wie en vanaf wanneer?
- Wat gebeurde er met bedrijven waar dezelfde regel eerder kwam?

Stap 2, de risicohoofdstukken. Leg het laatste jaarverslag naast dat van een jaar en van vijf jaar eerder, en naast de risicohoofdstukken van twee concurrenten. Lees alles wat nieuw is, wat veranderde en wat alleen bij dit bedrijf hoort, en ook elke zin met een getal. Kijk ook of een later kwartaalbericht de risico's wijzigt.
- Welke risico's zijn nieuw, verdwenen, langer geworden of naar voren geschoven? Geef de oude en de nieuwe tekst kort naast elkaar.
- Welk risico veranderde van iets wat kan gebeuren in iets wat al is gebeurd?
- Welke risico's horen echt bij dit bedrijf en welke staan in elk verslag? Werk alleen de eerste groep uit.
- Welk risico noemen concurrenten wel en dit bedrijf niet?
- Welk risico uit onze eerdere fasen staat helemaal niet in het verslag?
Zet de tien belangrijkste risico's in een tabel: het risico, item en pagina, wat er sinds vorig jaar veranderde, hoe het de omzet, marge, kasstroom of financiering raakt, het eerste signaal en waar ik dat signaal vind.

Stap 3, het tegenbewijs.
- Bouw het verhaal van de pessimisten uit 3.3 uit tot het sterkste rapport van één pagina tegen dit aandeel en tegen elke pijler, zoals een belegger die short zit het zou schrijven, met alleen echte cijfers en bronnen.
- Welke feiten uit onze eerdere fasen spreken mijn forecast tegen, en wat deed ik daarmee?
- Reken de vijf belangrijkste risico's door in een kopie van mijn model. Wat kost elk risico per aandeel, en wat blijft er over van de modelwaarde als de twee die elkaar versterken samen gebeuren?
- Kan een van deze risico's het bedrijf laten omvallen of de aandeelhouder sterk laten verwateren?
- Wat zit al in de koers? Vergelijk de schade met de groei die de koers inprijst.
- Kloppen de signalen en drempels uit de pre-mortem nog? Stel verbeteringen voor.
- Wat is nu het antwoord op elk van mijn onderzoeksvragen, met het bewijs en hoe zeker dat is?
Geef daarna je voorstel: doorgaan naar de waardering of stoppen, met de reden.

Stap 4, het hoofdstuk Risico's. Daarin staan de vijf belangrijkste risico's met per risico hoe het werkt, wat het per aandeel kost, het eerste signaal en waar je dat ziet. Sluit af met het sterkste verhaal tegen mijn idee en mijn antwoord daarop.

Begin elk antwoord met ## 3.8 Risico's, stap [nummer]
```

### 3.9 Forecast en waardering

De regels en een volledig rekenvoorbeeld staan in [hoofdstuk 6](../../02-Manifesto/06-DCF-Model.md).

```text
Help mij mijn forecast vast te zetten en het bedrijf te waarderen met het winstmodel uit hoofdstuk 6 van de methode. Laat bij elke uitkomst de berekening zien en werk op de tabbladen aannames en scenario's. Werk in zes stappen, en sluit stap 1 tot en met 5 af met ### Vragen aan jou: meerkeuzevragen met je eigen voorstel.

Stap 1, de laatste vragen. Loop de open vragen langs, de grootste eerst, en alle voorstellen voor mijn forecast die nog wachten. Zoek een antwoord of maak er een aanname van met laag, midden en hoog. De slechtste waarde gaat naar het tegenvallende scenario en de beste naar het gunstige. Bij kosten, belasting en investeringen is de hoogste waarde dus de slechtste. We gaan verder als er geen vraag met een groot effect meer openstaat.

Stap 2, het middenscenario. De tien jaren komen uit mijn forecast in financials. Wat het bestuur zelf ziet aankomen staat in item 7 van een 10-K of item 5.A van een 20-F, want item 5.D is meestal één vaste zin. De belasting voor de aandeelhouder staat in item 10.E van een 20-F.
- Geef per aanname de grenzen: de eigen historie, de guidance met het gemiddelde verschil uit 3.7, het plafond en de beste volwassen concurrent.
- Hoeveel procent van de bedrijven met deze omzet groeide tien jaar zo hard als in mijn forecast, en hoe ging het met de vergelijkbare bedrijven uit 3.5? Waarom doet dit bedrijf het beter of slechter?
- Stel daarna voor jaar 1 tot en met 10 voor: de omzet, de nettowinstmarge, de kasstroomconversie en het aantal aandelen. Onderbouw de conversie met de investeringen, de afschrijvingen en het werkkapitaal die bij de groei horen.
- Tel inkoop van eigen aandelen één keer. Laat je het aantal aandelen dalen, haal het geld voor de inkoop dan van de kasstroom af.
- Zet elke aanname die afwijkt van mijn snelle analyse in een tabel: oud, nieuw, de reden en het effect op de waarde.

Stap 3, tegenvallend en gunstig. Verander vooral de aannames die de waarde dragen. Het tegenvallende scenario beschrijft wat er gebeurt als het belangrijkste risico uit 3.8 uitkomt, en het gunstige wat er gebeurt als mijn pijlers uit 3.3 beter uitvallen dan in het midden. Schrijf per scenario drie zinnen over wat er dan in het bedrijf gebeurt, en controleer of groei, marge en investeringen bij elkaar passen.

Stap 4, discount rate en exit P/E.
- Stel één discount rate tussen 8 en 12 procent voor alle drie de scenario's voor en noem de risico's die nog niet in de scenario's zitten.
- Geef het laagste, het middelste en het hoogste punt van de eigen P/E over vijf tot tien jaar, en de P/E van volwassen concurrenten met een groei zoals die van jaar 10.
- Reken per scenario de P/E uit die bij Gordon Growth hoort, met 2 procent groei. Stel een exit P/E voor en leg het verschil uit.

Stap 5, de uitkomst.
- Geef per scenario de waarde per aandeel, het rendement per jaar bij de vastgezette koers en het deel dat uit de eindwaarde komt.
- Maak de gevoeligheidsanalyse opnieuw, nu met het definitieve model: de groei, de marge, de kasstroomconversie, het aantal aandelen, de exit P/E en de discount rate. Geef ook de waarde bij vijf exit P/E's en vijf discount rates in één tabel.
- Welke omzetgroei en welke marge prijst de koers in, als je de rest gelijk houdt?
- Hoeveel lager wordt het rendement als de P/E in tien jaar daalt naar je exit P/E, en hoeveel komt er van groei en van uitgekeerde kasstroom?
- Leg uit waarom het midden afwijkt van de modelwaarde uit de snelle analyse, en leg het naast het gemiddelde koersdoel uit 3.2.
- Welke ene aanname draagt de uitkomst, en bij welke waarde haal ik mijn rendementseis niet meer?

Stap 6, het hoofdstuk Forecast en waardering. Daarin staat mijn forecast in een tabel die een lezer kan narekenen, met per aanname de grens en de bron. Daarna komen wat de koers inprijst, de drie scenario's met waarde en rendement, de reden voor mijn discount rate en exit P/E, en de gevoeligheidsanalyse.

Begin elk antwoord met ## 3.9 Forecast en waardering, stap [nummer]
```

### 3.10 Modelcontrole

Deze prompt gebruik ik in een nieuw gesprek met alleen mijn werkboek, mijn rapport, de verslagen en de projectinstructie. Het model kent dan mijn redenering niet en kijkt met een frisse blik.

```text
Controleer mijn werkboek en mijn rapport van [bedrijf] ([ticker]) als kritische tweede lezer. Ik wil weten waar ik fout zit. Open analyse.md pas aan het eind, om je bevindingen erin te zetten, want daarin staat mijn redenering. Lees de voorpagina, de jaarrekening en de toelichting over de winst per aandeel zelf opnieuw. In een 10-K staan die in item 8 en in een 20-F in item 18. Beantwoord het volgende:
- Kloppen omzet, winst, vrije kasstroom, koers, aantal aandelen en nettoschuld met het verslag? Geef per cijfer de pagina en het verschil.
- Klopt de techniek? Loop deze punten langs: jaar 0 en tien perioden, eenheden en valuta, leases, de eindwaarde op de winst van jaar 10, een discount rate boven de duurzame groei, en cash, aandelenbeloning en inkoop die elk één keer meetellen.
- Reken het middenscenario zelf na, los van mijn formules. Kom je op dezelfde waarde en hetzelfde rendement?
- Welke aannames zijn voorzichtig, redelijk of optimistisch? Vergelijk elke aanname met de historie, het plafond en volwassen concurrenten.
- Passen de aannames bij elkaar? Kijk of de groei met deze investeringen kan, en of de marge past bij de concurrentie die ik beschrijf.
- Klopt elk cijfer in mijn rapport met het werkboek, en spreken hoofdstukken elkaar tegen? Welke tabellen met cijfers uit mijn forecast zijn verouderd?
- Wat ontbreekt er in mijn scenario's?
- Wat is het sterkste argument dat mijn waarde te hoog is, en wat is het sterkste argument dat ze te laag is?

Zet je bevindingen op volgorde van effect op de waarde, met wat je hebt nagerekend en wat je niet kon controleren. Een wijziging in de forecast gaat eerst langs mij, en daarna lopen we 3.9 vanaf stap 2 opnieuw door.

Begin je antwoord met ## 3.10 Modelcontrole
```

### 3.11 Conclusie

```text
Help mij mijn besluit over het bedrijf voor te bereiden en mijn rapport af te maken. Gebruik alle fasen en de modelcontrole. Stop ik al in een eerdere fase, sla dan de scenario's, de koopzone en stap 2 over. Schrijf in het hoofdstuk Conclusie waarom ik stop, wat ik nu weet en wanneer ik weer kijk, en rond het rapport af met de hoofdstukken die er zijn. De open vragen vervallen dan. Werk in drie stappen.

Stap 1, het besluit. Zet op main onder Vastgezet de koers en de datum van vandaag, want vanaf nu rekent het hele rapport daarmee. Beantwoord daarna het volgende:
- Wat dacht ik na de snelle analyse, staat elke pijler uit 3.3 nog, en welk bewijs veranderde mijn beeld het meest?
- Wat is de uitkomst van de tien checks en zes vragen, nu met bewijs? Noem per check de bron, en zeg waar de uitkomst anders is dan in de snelle analyse. De uitleg staat op https://github.com/keesvanwanrooij/belegger-kees-methode/blob/main/03-Analyseproces/Bijlagen/02-NoGo-Checks.md.
- Welke scores van 1 tot 10 stel je voor bij kwaliteit en prijs, met de feiten erachter?
- Wat is de waarde in het middenscenario en in het tegenvallende scenario, bij de discount rate op financials? Mijn koopzone begint als richtlijn 30 procent onder het midden, met een tweede lijn op 50 procent. Waar staat de koers nu?
- Hoeveel korting past bij dit aandeel? Weeg de grafiek, de zekerheid van mijn aannames, de diepte van het onderzoek en de kwaliteit en het risico in gewone zinnen af, zonder score.
- Hoeveel kan ik verliezen in het tegenvallende scenario, en is het rendement in het midden dat waard?
- Hoe staat dit aandeel naast de beste drie andere namen in mijn universum?
- Wat moet er waar zijn om te kopen? Geef maximaal vijf voorwaarden die ik kan controleren.
- Welk cijfer volg ik, bij welke waarde ga ik twijfelen, wat zoek ik dan opnieuw uit en wanneer komt het volgende bericht?
- Welke gebeurtenissen uit 3.3 zijn geweest, wat lieten ze zien, en welke komt nu?
- Wat pleit voor kopen, voor de watchlist en voor stoppen?
Werk mijn these op het tabblad investment case bij, in vijf zinnen die ik over een jaar kan controleren. Vul daarna het tabblad besluit en de regel voor mijn universum in als voorstel. De keuze maak ik zelf.

Stap 2, het moment. Lees mijn nieuwe weekgrafiek en daggrafiek volgens prompt 2.6 en leg de zone voor een hogere bodem naast de koopzone. Zeg daarna of de korting met dit beeld genoeg lijkt, met wat ervoor en wat ertegen pleit.

Stap 3, het rapport afmaken.
- Schrijf na mijn keuze het hoofdstuk Conclusie: mijn keuze met de reden, de koopzone, de voorwaarden, het cijfer dat ik volg, de scores voor prijs en kwaliteit en het technische beeld.
- Maak het hoofdstuk Investment case af met het oordeel per pijler, en met de ingeprijsde groei en het rendement uit 3.9. Schrijf de managementsamenvatting van één pagina als laatste.
- Werk elke tabel bij waar de koers of mijn forecast in zit, en controleer elk hoofdstuk tegen het werkboek. Reken het effect per aandeel bij de pijlers, de kernvragen en de risico's opnieuw uit met het middenscenario, want in 3.3 en 3.8 kwam het uit de modelwaarde op financials.
- Vul de bijlagen: kerncijfers en model, de analisten, de toelichtingen, de checks, de vragen die een aanname zijn gebleven met het signaal waarmee ik ze volg, en de bronnen met de disclaimer.
- Maak er een pdf van en laat mij zien welke cijfers nog [te controleren] zijn.

Begin elk antwoord met ## 3.11 Conclusie, stap [nummer]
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

Na de uitgebreide analyse is mijn rapport al geschreven, maar dan wel voor mezelf. Wil ik het delen, dan maak ik er een openbare versie van. Die is korter, en een lezer kan elke stap volgen zonder mijn werkboek.

### 7.1 Rapport voorbereiden

```text
Help mij van mijn onderzoeksrapport over [bedrijf] ([ticker]) een openbare versie te maken. Het rapport schreef ik voor mezelf. Beantwoord eerst het volgende:
- Welke koers en datum, welk aantal aandelen, welke definities en welke boekjaren gebruikt elk hoofdstuk, en is dat overal hetzelfde?
- Wat kan korter of weg? Zeg per hoofdstuk wat een lezer nodig heeft om mijn conclusie te volgen.
- Wat houdt publicatie nog tegen? Denk aan een bewering zonder bron, een cijfer dat ik moet controleren, een tabel of citaat van iemand anders, een privégegeven of een ontbrekende positieverklaring.
- Welke oordelen en koersdoelen van analisten noem ik? Geef bij elk het huis, de datum en een link, en zeg erbij dat het terugrekenen naar vandaag mijn eigen berekening is.
- Welke drie dingen moet de lezer onthouden? Ik herschrijf ze zelf.

Wacht op mijn keuzes. Maak daarna de openbare versie in een kopie en laat mijn eigen rapport zoals het is.

Begin je antwoord met # Openbare versie: [bedrijf] ([ticker])
```

### 7.2 Tweede lezer

```text
Help mij mijn concept over [bedrijf] ([ticker]) te verbeteren als kritische redacteur, en vergelijk het met mijn werkboek. Verwijs naar alinea's op nummer en citeer maximaal vijf woorden. De tekst blijft van mij, dus beschrijf wat er mis is en waarom. Beantwoord het volgende:
- Wat is de conclusie zoals jij die begrijpt, in één regel?
- Klopt elk cijfer met het werkboek en de bron? Kijk eerst naar verschillen tussen hoofdstukken, verkeerde perioden en verwisselde ondernemings- en aandelenwaarde.
- Wat zijn de maximaal acht belangrijkste inhoudelijke punten, op volgorde van belang? Denk aan feitelijke fouten, verkeerd toegeschreven citaten, een zwak tegenargument of een conclusie die niet uit de tekst volgt.
- Zijn de zeven punten van de publicatiecontrole in orde of nog open? Ze staan in 01-Docs/07-Publicatiecontrole.md.

Begin je antwoord met # Tweede lezing: [bedrijf] ([ticker])
```

## Hoe ik de prompts bijhoud

Na elk gebruik schrijf ik in mijn werkmap op wat werkte en wat niet, en wat ik aan de prompt heb veranderd. Een antwoord dat goed was, maakt de prompt nog niet foutloos. Verandert mijn methode, dan pas ik eerst het hoofdstuk aan en daarna de prompt.

Op 24 december 2026 heb ik de uitgebreide analyse opnieuw ingedeeld. Fase 3.0 verzamelt nu alleen, elk onderdeel van een 10-K en een 20-F heeft een vaste plek, en elke fase eindigt met een hoofdstuk van mijn rapport. Ik heb deze indeling nog niet van begin tot eind in een echte analyse gebruikt.

De content op Belegger Kees is uitsluitend bedoeld voor educatieve doeleinden en vormt geen persoonlijk beleggingsadvies. Beleggen brengt risico's met zich mee. De waarde van beleggingen kan fluctueren en je kunt je inleg verliezen. Resultaten uit het verleden bieden geen garantie voor de toekomst. Raadpleeg een erkende financieel adviseur voor advies op maat. Belegger Kees is geen geregistreerde beleggingsonderneming bij de AFM.

## Verder lezen

[AI-prompts](README.md) · [Hoofdstuk 10: AI-werkwijze](../../02-Manifesto/10-AI-Werkwijze.md) · [Analyseproces](../../03-Analyseproces/README.md) · [Het jaarverslag per fase](../../03-Analyseproces/Bijlagen/05-Jaarverslag-per-fase.md) · [Analistenonderzoek](../Analistenonderzoek.md) · [Tien checks en zes vragen](../../03-Analyseproces/Bijlagen/02-NoGo-Checks.md)

---

Bijgewerkt: 30 december 2026. Auteur: Kees van Wanrooij, Belegger Kees. Status: Openbare werkversie; ik verbeter deze methode door haar te gebruiken en helder uit te leggen.
