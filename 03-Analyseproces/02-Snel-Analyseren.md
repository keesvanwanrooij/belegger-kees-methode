# Stap 2. Snel analyseren

De snelle analyse is er om zo snel mogelijk te ontdekken of ik moet stoppen. Ze beantwoordt één vraag: is dit aandeel een uitgebreide analyse waard, die honderd uur mag kosten, of staat er een betere kandidaat op mijn lijst? Ik pak de bovenste naam van de top 50 uit [stap 1](01-Screenen.md). Valt die af, dan pak ik de volgende.

Eerst lees ik hoe het bedrijf zichzelf uitlegt en zet ik de cijfers in Excel. Pas daarna ga ik oordelen, want zonder dat gevoel voor het bedrijf blijven de checks oppervlakkig.

## Doel

Per kandidaat kies ik tussen verder onderzoeken, later terugkomen of stoppen, met een reden in hoogstens tien regels. Over alle kandidaten maak ik een volgorde waarin ik mijn tijd besteed. Na elke snelle analyse maak ik een kort rapport, ook als ik stop.

## Wat ik klaarzet

De [voorbereiding](00-Voorbereiden.md) voor dit bedrijf, met de werkmap en twee bestanden: `Bedrijfsnaam.xlsx` en `analyse.md`. Daarnaast een schermafbeelding van de weekgrafiek. De verslagen haal ik op met prompt 2.0.

## Template en document

Ik werk met één Excel-werkboek en één document in Markdown.

**Excel: `03-Snelle-Analyse.xlsx`.** Bij de snelle analyse gebruik ik zes tabbladen:

- **main**: de koers, het aantal aandelen en de marktkapitalisatie. De koers en het aantal aandelen komen uit het gegevenstype Aandelen.
- **financials**: de prestatieparameters, de resultatenrekening, de kasstroom en de balans, met de modelparameters, de forecast, de waardering en de omgekeerde DCF. Ik vul de laatste zes boekjaren en de laatste acht kwartalen in. Het zesde jaar heb ik nodig om vijf jaar groei te zien. De oudere kolommen blijven leeg tot de uitgebreide analyse.
- **aannames**: de gevoeligheidsanalyse, dus welke aannames de waarde het meest bewegen, en de lijst met wijzigingen in mijn forecast.
- **signalen**: de signalen uit de pre-mortem met hun drempel, die ik na elk kwartaalbericht bijwerk, en de maatstaven die het bestuur niet meer noemt.
- **vragen**: de open vragen per groep, met wat ze raken, het effect op de waarde, waar het antwoord kan staan en wanneer ik het zoek. Ik werk dit tabblad na elke fase bij.
- **notes**: welke bronnen ik koos en welke keuzes ik maakte, per onderwerp.

Heb ik voor de groeiruimte een eigen berekening nodig, zoals een plafond in aantal hotels of winkels, dan zet ik die op een extra tabblad.

De andere tabbladen zijn voor de [uitgebreide analyse](03-Uitgebreid-Analyseren.md). Die laat ik nu leeg.

**Document: `analyse.md`.** Hierin staat alles over het bedrijf in één bestand. Bij de snelle analyse schrijf ik er mijn oordeel per onderwerp in, met dezelfde nummers en namen als de prompts. Daaronder komen later de uitgebreide analyse, de bronnenlijst en mijn correcties, zodat ik niet in losse bestanden hoef te zoeken.

| Fase | Waar | Wat ik onderzoek | Checks |
| --- | --- | --- | --- |
| 2.0 Datasnapshot | Documents, main | De verslagen van zes jaar, identiteit, boekhoudstandaard, valuta, handelbaarheid, kerncijfers, eigenaren en een eerste blik op de groei zonder overnames | 1, 2 |
| 2.1 Lezen en overtypen | financials, notes | Hoe het bedrijf zichzelf uitlegt, de prestatieparameters, de jaarrekening, de aangepaste vrije kasstroom, de guidance naast de uitkomst, een forecast en een eerste omgekeerde DCF | 8, 10 |
| 2.2 Business model | analyse.md | Verdienmodel in gewone taal, balans en financiering, winstgevendheid | 3, 6, 7 |
| 2.3 Markt en groeiruimte | analyse.md, eventueel een extra tabblad | Groeidragers, plafond, operationele hefboom, concurrentie | 2, 4 |
| 2.4 Waardering | financials, aannames | P/E zonder eenmalige posten, PEG, de omgekeerde DCF, EV/FCF van sectorgenoten en de gevoeligheidsanalyse | 5, 10 |
| 2.5 Prijs-kwaliteitmatrix | analyse.md | De bear case van de markt, scores voor prijs en kwaliteit, vergelijking met andere kansen | 9, en vragen 11 tot en met 14 |
| 2.6 Technische analyse | analyse.md | Toppen en bodems op de weekgrafiek, steun en weerstand, Fibonacci 38,2 procent, een zone voor een hogere bodem | Geen |
| 2.7 Management | analyse.md | Beloftes tegenover resultaten, kapitaalallocatie, eigen belang, zaken met eigenaren, taal in de laatste call | Vragen 15 en 16 |
| 2.8 Pre-mortem | signalen | Een verzonnen verhaal over hoe het misgaat, en de signalen die daarbij horen | Geen |
| 2.9 Checks en keuze | analyse.md, vragen | De drie waardevragen, alle checks en mijn keuze | Alle zestien |

Bij de checks krijgt elke check een uitkomst (geen belemmering, belemmering, onbekend of niet van toepassing), een toelichting, een bron en het gevolg voor mijn afweging. Er komt geen totaalscore onder, want een belemmering bij check 6 weegt niet hetzelfde als een vraagteken bij vraag 13.

## Waar ik eerst kijk

Een reden om te stoppen zoek ik eerst op tien plekken in het jaarverslag. Bij twee verslagen die ik liet natellen ging het om ongeveer tien en vijftien pagina's. Denk aan de vinkjes op het voorblad, een wissel van accountant, zaken met grote eigenaren en rechtszaken. De lijst staat bij [het jaarverslag per fase](Bijlagen/05-Jaarverslag-per-fase.md#waar-een-reden-om-te-stoppen-staat), en de prompts noemen die plekken in de fase waar ze horen.

## Hoe ik de fasen doe

1. **2.0 Datasnapshot.** Prompt 2.0 downloadt de documenten die ik voor een snelle analyse nodig heb: de jaarverslagen van zes boekjaren, de berichten van de laatste acht kwartalen, en de slides en transcripts van de laatste vier calls. Ze komen van de website van het bedrijf, en wat daar ontbreekt van de toezichthouder of de beurs. De naam begint met het boekjaar en de periode, zoals `2025Q4 10-K annual report.pdf`, zodat ze op volgorde staan. Wat ik niet kan vinden, komt met een link in een tabel. Daarna vul ik main in met de koers en het aantal aandelen. In `analyse.md` schrijf ik de identiteit op: beurs, valuta, IFRS of US GAAP, boekjaar en de laatste verslagperiode, want die bepalen hoe ik de rest lees; zie [hoofdstuk 6](../02-Manifesto/06-DCF-Model.md). De marktkapitalisatie reken ik met de uitstaande aandelen van de voorpagina van het laatste verslag, en de waarde per aandeel met het verwaterde gewogen aantal van het laatste kwartaal. Een grote inkoop of uitgifte daarna noem ik erbij. Ik kijk ook of de omzet zonder overnames met dubbele cijfers groeit, want daar ben ik al vaker op gestopt. In het register van de beurs of de toezichthouder zoek ik op wie er kocht en verkocht.
2. **2.1 Lezen en overtypen.** Dit is de grootste fase, want hier leer ik het bedrijf kennen. Prompt 2.1 vult het werkboek in zeven stappen: omzetmodel, resultatenrekening, kasstroom, balans, historische verhoudingen, forecast en omgekeerde DCF. Na elke stap controleer ik de getallen tegen het verslag en geef ik mijn feedback, want juist door dat controleren krijg ik gevoel voor het bedrijf. Pas daarna typ ik "verder". Een fout in het omzetmodel zit dan nog niet in de forecast. Het lezen doe ik zelf.
   - **Lezen.** De kwartaalberichten van de laatste twee jaar en de delen van het jaarverslag waarin het bedrijf zelf uitlegt wat het doet. In een 20-F zijn dat item 4 en item 5, in een 10-K item 1 en item 7, en in een Europees jaarverslag het bestuursverslag.
   - **De prestatieparameters overtypen.** Bovenaan financials zet ik de maatstaven waarmee het bedrijf zichzelf meet, per kwartaal en per jaar. Bij een hotelketen zijn dat het aantal hotels, de kamers, de prijs per kamer en de bezetting. Ik neem zes jaar, want voor vijf jaar groei heb ik een jaar extra nodig. De oudere jaren volgen in de uitgebreide analyse.
   - **De jaarrekening overtypen.** De resultatenrekening, de kasstroom en de balans per kwartaal en per jaar. Daaronder reken ik de aangepaste vrije kasstroom uit en een paar regels over solvabiliteit en liquiditeit. Wat mij opvalt, zoals een vreemde belastingdruk of hoe nieuwe vestigingen worden betaald, schrijf ik in notes.
   - **De forecast.** Ik zet eerst alle guidance van de laatste jaren naast wat het werd. Mist een bestuur zijn eigen verwachting elk jaar, dan neem ik die niet zomaar over. Daarna reken ik uit de historie de verhoudingen uit, zoals kosten als percentage van de omzet. Voor de drie tot vijf aannames die de waarde het meest bepalen, krijg ik meerkeuzevragen met de historie en de guidance erbij. De rest stelt de prompt voor met [aanname] erbij, en ook daar kan ik de gele cel aanpassen.
   - **Een eerste omgekeerde DCF.** Ik reken terug welke groei van de aangepaste vrije kasstroom de koers inprijst, met de [korte route](../02-Manifesto/06-DCF-Model.md#69-de-korte-route-omgekeerde-dcf-op-de-aangepaste-vrije-kasstroom). Die groei leg ik naast mijn eerste forecast.

   Sluiten de cijfers niet aan of snap ik ze na het overtypen nog niet, dan is dat check 8 en kan ik hier al stoppen.
3. **2.2 Business model.** Ik beschrijf het verdienmodel in hoogstens vijf zinnen, met de segmenten, wie de klant is en waarom iemand in dit aandeel zou beleggen. Na 2.1 lukt dat meestal snel. Lukt het niet, dan is dat een uitkomst. Daarna kijk ik naar de balans: schuld, rente, looptijden, cash en of het bedrijf twee slechte jaren kan betalen zonder nieuwe aandelen of leningen. Ook vraag ik mij af of één besluit van een overheid dit bedrijf kan verbieden of halveren.
4. **2.3 Markt en groeiruimte.** Ik zoek per prestatieparameter de grens. Hoeveel vestigingen passen er in de markt, en welk marktaandeel is daarvoor nodig? Drie tot vijf keer de omzet in tien jaar is de vraag die ik stel. Het plafond gebruik ik daarna om mijn forecast te toetsen.
5. **2.4 Waardering.** In mijn forecast staan al de wijzigingen waar ik aan het eind van 2.2 en 2.3 voor koos. Ik leg eerst de P/E en de verwachte winstgroei naast elkaar. Rente-inkomsten of een eenmalige belastingpost kunnen een aandeel goedkoop laten lijken, dus ik reken de P/E ook zonder die posten. Ik reken de omgekeerde DCF opnieuw en leg de EV/FCF uit mijn eindwaarde naast die van sectorgenoten. Mijn forecast geeft één modelwaarde per aandeel, met de aannames en de rekendatum erbij. Dat is geen koersdoel. Een bear en een bull reken ik in de snelle analyse niet, want een goede base maken is al moeilijk genoeg. Een bear en een bull worden daarna al snel willekeurig, en dan ben ik aan het gokken. Die scenario's horen bij de [uitgebreide analyse](03-Uitgebreid-Analyseren.md).

   Als laatste maak ik de **gevoeligheidsanalyse**. Ik verander één aanname tegelijk en kijk wat de modelwaarde doet. Zo zie ik welke twee of drie aannames de waarde dragen. Bij een van mijn analyses ontdekte ik pas na dertien uur modelleren dat de waarde nauwelijks op de omzetgroei reageerde en sterk op de marges, en dat wil ik nu eerder weten.
6. **2.5 Prijs-kwaliteitmatrix.** Ik zoek de bear case die de markt al heeft voordat ik er zelf een bedenk. Dan geef ik een score van 1 tot 10 voor kwaliteit (hoe goed is het bedrijf) en van 1 tot 10 voor prijs (hoe laag is de waardering tegenover de eigen historie en vergelijkbare bedrijven, waarbij een hoge score een lage prijs is). Een goed bedrijf kan duur zijn en een slecht bedrijf goedkoop, dus ik zoek de combinatie van twee hoge scores. De scores en de modelwaarde zet ik in mijn overzicht van de prijs-kwaliteitmatrix.
7. **2.6 Technische analyse.** Nu ik een modelwaarde heb, kijk ik naar het moment. Mijn doel is kopen op een hogere bodem. Op de weekgrafiek zoek ik de hogere en lagere toppen en bodems, steun en weerstand bij recente toppen en bodems, en het niveau van 38,2 procent van de laatste bodem naar de nieuwe top. Prompt 2.6 leest daarvoor mijn schermafbeelding van de grafiek. De uitkomst is een zone voor de volgende hogere bodem, wat die bevestigt en bij welke koers het patroon mislukt. De daggrafiek helpt mij om te anticiperen op wat de week gaat doen. Ligt de zone niet ruim onder de modelwaarde, als richtlijn minimaal 30 procent, dan helpt een mooie grafiek mij niet. Na een uitgebreide analyse lees ik een nieuwe grafiek.
8. **2.7 Management.** Ik vergelijk wat het bestuur drie tot vijf jaar geleden beloofde met wat er kwam. Daarna kijk ik naar inkoop, overnames, beloning en zaken met eigenaren, en ik lees de laatste call op wat er ontbreekt of verschuift.
9. **2.8 Pre-mortem.** Het is drie jaar later en de belegging is tegengevallen. Wat is er gebeurd, en wat had ik eerder kunnen zien? Uit dat verhaal komen de signalen die ik daarna volg.
10. **2.9 Checks en keuze.** Ik neem de aannames uit de gevoeligheidsanalyse en stel bij elke aanname de vraag die haar het meest kan veranderen. Dat zijn mijn drie waardevragen. Het antwoord zoek ik nu op in de documenten, want het kan mijn hele keuze veranderen. Daarna loop ik de checks langs en kies ik. Ik schrijf de belangrijkste open vragen op, hoogstens vijf, met het antwoord dat mij het meest zou laten twijfelen.

## Prompts

De prompts staan in [de promptbibliotheek](../05-Resources/AI-Prompts/prompts-library.md) en ik gebruik ze op volgorde in één gesprek, met de projectinstructie erboven. Bij een duidelijke belemmering ga ik meteen naar 2.9. Prompt 2.10 gebruik ik als ik meerdere kandidaten vergelijk. Na mijn keuze maakt prompt 2.11 het beleggingsrapport in Word en pdf, uit het sjabloon [Snelle-Analyse.docx](../05-Resources/Templates/Snelle-Analyse.docx). Elk cijfer dat mijn keuze draagt controleer ik zelf bij de bron.

## Checks

Alle zestien, verdeeld over de fasen zoals in de tabel. Een belemmering bij een directe check kan genoeg zijn om te stoppen, en dan hoef ik de rest niet af te maken. Een onbekend antwoord is een open vraag en geen bewijs. Staat het antwoord in een verslag dat ik al heb, dan zoek ik het op voordat ik een check op onbekend laat staan.

## Wat ik vastleg

Het werkboek en `analyse.md` in de werkmap, met het korte rapport ernaast. In het [universumbestand](05-Universum-Bijhouden.md) zet ik de fase (uitgebreide analyse, later terugkomen met datum, of gestopt), de these in één zin, de belangrijkste open vraag en de volgende actie. Een kandidaat die stopt krijgt de reden erbij, want van een No Go zonder reden leer ik niets. Zijn open vragen vervallen dan.

## Wanneer de stap af is

De [Definition of Done](Bijlagen/03-Definition-of-Done.md) voor de snelle analyse: ik begrijp de eerste kans en de belangrijkste belemmeringen genoeg om te kiezen of dit aandeel een uitgebreide analyse waard is. De drie waardevragen hebben een antwoord. Ik heb de kandidaat vergeleken met de andere kansen en de keuze staat in `analyse.md`.

## Hoe lang het duurt

Ongeveer acht uur per kandidaat, en het grootste deel daarvan zit in 2.1. Een naam die in 2.0 of in de eerste stappen van 2.1 afvalt kost een uur of twee, en dat is de bedoeling. Zit ik na een dag nog in 2.3, dan pak ik het [vastloopprotocol](Bijlagen/04-Vastloop-Protocol.md) erbij, want meestal ben ik dan aan het verzamelen in plaats van aan het filteren.

De content op Belegger Kees is uitsluitend bedoeld voor educatieve doeleinden en vormt geen persoonlijk beleggingsadvies. Beleggen brengt risico's met zich mee. De waarde van beleggingen kan fluctueren en je kunt je inleg verliezen. Resultaten uit het verleden bieden geen garantie voor de toekomst. Raadpleeg een erkende financieel adviseur voor advies op maat. Belegger Kees is geen geregistreerde beleggingsonderneming bij de AFM.

## Verder lezen

[Analyseproces](README.md) · [Stap 3: Uitgebreid analyseren](03-Uitgebreid-Analyseren.md) · [Hoofdstuk 4: Snelle aandelenanalyse](../02-Manifesto/04-Snelle-Analyse.md) · [No Go checks](Bijlagen/02-NoGo-Checks.md) · [Het jaarverslag per fase](Bijlagen/05-Jaarverslag-per-fase.md)

---

Bijgewerkt: 26 december 2026. Auteur: Kees van Wanrooij, Belegger Kees. Status: Openbare werkversie; ik verbeter deze methode door haar te gebruiken en helder uit te leggen.
