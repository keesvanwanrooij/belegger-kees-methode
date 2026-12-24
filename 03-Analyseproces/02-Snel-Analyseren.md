# Stap 2. Snel analyseren

De snelle analyse is er om zo snel mogelijk te ontdekken of ik moet stoppen. Ze beantwoordt één vraag: wil ik ongeveer twintig uur verder onderzoek aan dit bedrijf besteden, of staat er een betere kandidaat op mijn lijst? Ik pak de bovenste naam van de top 50 uit [stap 1](01-Screenen.md). Valt die af, dan pak ik de volgende.

Eerst lees ik hoe het bedrijf zichzelf uitlegt en zet ik de cijfers in Excel. Pas daarna ga ik oordelen, want zonder dat gevoel voor het bedrijf blijven de checks oppervlakkig.

## Doel

Per kandidaat kies ik tussen verder onderzoeken, later terugkomen of stoppen, met een reden in hoogstens tien regels. Over alle kandidaten maak ik een volgorde waarin ik mijn tijd besteed. De kandidaat die naar stap 3 gaat krijgt een pre-mortem.

## Wat ik klaarzet

De [voorbereiding](00-Voorbereiden.md) voor dit bedrijf, met de werkmap en twee bestanden: `Bedrijfsnaam.xlsx` en `analyse.md`. Daarnaast een schermafbeelding van de weekgrafiek. De verslagen haal ik in fase 0 op met prompt 2.0.

## Template en document

Ik werk met één Excel-werkboek en één document in Markdown.

**Excel: `03-Snelle-Analyse.xlsx`.** Bij de snelle analyse gebruik ik vijf tabbladen:

- **main**: de koers, het aantal aandelen en de marktkapitalisatie. De koers en het aantal aandelen komen uit het gegevenstype Aandelen.
- **financials**: de prestatieparameters, de resultatenrekening, de kasstroom en de balans, met de modelparameters, de forecast, de waardering en de omgekeerde DCF. De laatste twintig kwartalen staan in D tot en met W, tien boekjaren in Y tot en met AH, het lopende jaar in AI en de forecast voor de tien jaren daarna in AJ tot en met AS.
- **signalen**: de signalen uit de pre-mortem met hun drempel, die ik na elk kwartaalbericht bijwerk, en de maatstaven die het bestuur niet meer noemt.
- **vragen**: de onbeantwoorde vragen per groep, met de bron, de status, aan wie ik ze stel en het antwoord. Elke prompt sluit af met zulke vragen, en ik werk dit tabblad na elke fase bij.
- **notes**: wat ik las en welke keuzes ik maakte, per onderwerp.

Heb ik voor de groeiruimte een eigen berekening nodig, zoals een plafond in aantal hotels of winkels, dan zet ik die op een extra tabblad.

De andere zes tabbladen, scenario's, concurrenten, management, analisten, rode vlaggen en besluit, zijn voor de [uitgebreide analyse](03-Uitgebreid-Analyseren.md). Die laat ik nu leeg.

**Document: `analyse.md`.** Hierin staat alles over het bedrijf in één bestand. Bij de snelle analyse schrijf ik er mijn oordeel per onderwerp in: incheck, datasnapshot, business model, markt en groeiruimte, waardering, prijs-kwaliteitmatrix, technische analyse, management, checks, pre-mortem en keuze. Daaronder komen later de uitgebreide analyse, de bronnenlijst en mijn correcties, zodat ik niet in losse bestanden hoef te zoeken. Werk je liever in Word, dan heeft het sjabloon [Snelle-Analyse.docx](../05-Resources/Templates/Snelle-Analyse.docx) dezelfde hoofdstukken.

| Fase | Waar | Wat ik onderzoek | Checks |
| --- | --- | --- | --- |
| 0. Datasnapshot | Documents, main, analyse.md | De verslagen van tien jaar, identiteit, boekhoudstandaard, valuta, koersdatum, verslagperiode, handelbaarheid, kerncijfers | 1 |
| 1. Lezen en overtypen | financials, notes | Hoe het bedrijf zichzelf uitlegt, de prestatieparameters, de jaarrekening, de aangepaste vrije kasstroom en een eerste omgekeerde DCF | 8, 10 |
| 2. Business model | analyse.md | Verdienmodel in gewone taal, balans en financiering, winstgevendheid | 3, 6, 7 |
| 3. Markt en groeiruimte | analyse.md, eventueel een extra tabblad | Groeidragers, plafond, operationele hefboom, concurrentie | 2, 4 |
| 4. Waardering | financials, analyse.md | De forecast bijstellen, de omgekeerde DCF opnieuw, P/E zonder eenmalige posten, PEG en EV/FCF van sectorgenoten | 5, 10 |
| 5. Prijs-kwaliteitmatrix | analyse.md | De bear case van de markt, scores voor prijs en kwaliteit, vergelijking met andere kansen | 9, en vragen 11 tot en met 14 |
| 6. Technische analyse | analyse.md | Toppen en bodems op de weekgrafiek, steun en weerstand, Fibonacci 38,2 procent, een zone voor een hogere bodem | Geen |
| 7. Management | analyse.md | Beloftes tegenover resultaten, kapitaalallocatie, eigen belang, taal in de laatste call | Vragen 15 en 16 |

In het hoofdstuk Checks zet ik de tien directe checks en de zes aanvullende vragen onder elkaar. Elk krijgt een uitkomst (geen belemmering, belemmering, onbekend of niet van toepassing), een toelichting, een bron en het gevolg voor mijn afweging. Er komt geen totaalscore onder, want een belemmering bij check 6 weegt niet hetzelfde als een vraagteken bij vraag 13.

## Hoe ik de fasen doe

1. **Fase 0, datasnapshot.** Prompt 2.0 downloadt eerst de documenten van de laatste tien boekjaren en het lopende jaar naar de map Documents: jaarverslagen, kwartaal- of halfjaarberichten, persberichten, slides, scripts en transcripts. Ze komen van de website van het bedrijf, en wat daar ontbreekt van de toezichthouder of de beurs. De naam begint met het boekjaar en de periode, zoals `2025Q4 10-K annual report.pdf`, zodat ze op volgorde staan. Wat ik niet kan vinden, komt met een link in een tabel. Daarna vul ik main in met de koers en het aantal aandelen. In `analyse.md` schrijf ik de identiteit op: beurs, valuta, IFRS of US GAAP, boekjaar en de laatste verslagperiode, want die bepalen hoe ik de rest lees; zie [hoofdstuk 6](../02-Manifesto/06-DCF-Model.md). De marktkapitalisatie reken ik met de uitstaande aandelen van de voorpagina van het laatste verslag, en de waarde per aandeel met het verwaterde gewogen aantal van het laatste kwartaal. Een grote inkoop of uitgifte daarna noem ik erbij. Ik schrijf ook op wat het bedrijf verwacht, wanneer de volgende cijfers komen, wie de grootste aandeelhouders zijn en welk nieuws er na het laatste verslag kwam.
2. **Fase 1, lezen en overtypen.** Dit is de grootste fase, want hier leer ik het bedrijf kennen. Prompt 2.1 vult het werkboek in zeven stappen: omzetmodel, resultatenrekening, kasstroom, balans, historische verhoudingen, forecast en omgekeerde DCF. Na elke stap controleer ik de getallen tegen het verslag en geef ik mijn feedback, want juist door dat controleren krijg ik gevoel voor het bedrijf. Pas daarna typ ik "verder". Een fout in het omzetmodel zit dan nog niet in de forecast. Het lezen doe ik zelf.
   - **Lezen.** De kwartaalberichten van de laatste twee jaar en de delen van het jaarverslag waarin het bedrijf zelf uitlegt wat het doet. In een 20-F zijn dat Item 4 en Item 5, in een 10-K Item 1 en Item 7, en in een Europees jaarverslag het bestuursverslag.
   - **De prestatieparameters overtypen.** Bovenaan financials zet ik de maatstaven waarmee het bedrijf zichzelf meet, per kwartaal en over tien jaar. Bij een hotelketen zijn dat het aantal hotels, de kamers, de prijs per kamer en de bezetting. Ik neem tien jaar, want dan zie ik ook hoe het bedrijf door een slechte periode kwam. Is het korter beursgenoteerd, dan neem ik elk jaar dat er is.
   - **De jaarrekening overtypen.** De resultatenrekening per kwartaal en per jaar, en de kasstroom en de balans per jaar. Daaronder reken ik de aangepaste vrije kasstroom uit en een paar regels over solvabiliteit en liquiditeit. Wat mij opvalt, zoals een vreemde belastingdruk of hoe nieuwe vestigingen worden betaald, schrijf ik in notes.
   - **De parameters en de forecast.** Uit de historie reken ik de verhoudingen uit, zoals kosten als percentage van de omzet. Daarmee schat ik het lopende jaar tot aan de guidance van het bedrijf, en daarna tien jaar vooruit. Voor de drie tot vijf aannames die de waarde het meest bepalen, krijg ik eerst meerkeuzevragen met de historie en de guidance erbij. De rest stelt de prompt voor met [aanname] erbij, en ook daar kan ik de gele cel aanpassen.
   - **Een eerste omgekeerde DCF.** Ik reken terug welke groei van de aangepaste vrije kasstroom de koers inprijst, met de [korte route](../02-Manifesto/06-DCF-Model.md#69-de-korte-route-omgekeerde-dcf-op-de-aangepaste-vrije-kasstroom). Die groei leg ik naast mijn eerste forecast.

   Sluiten de cijfers niet aan of snap ik ze na het overtypen nog niet, dan is dat check 8 en kan ik hier al stoppen.
3. **Fase 2, business model.** Ik beschrijf het verdienmodel in hoogstens vijf zinnen, met de segmenten, wie de klant is en waarom iemand in dit aandeel zou beleggen. Na fase 1 lukt dat meestal snel. Lukt het niet, dan is dat een uitkomst. Daarna kijk ik naar de balans: schuld, rente, looptijden, cash en of het bedrijf twee slechte jaren kan financieren.
4. **Fase 3, markt en groeiruimte.** Ik zoek per prestatieparameter de grens. Hoeveel vestigingen passen er in de markt, en welk marktaandeel is daarvoor nodig? Drie tot vijf keer de omzet in tien jaar is de vraag die ik stel. Het plafond gebruik ik daarna om mijn forecast te toetsen.
5. **Fase 4, waardering.** Ik stel de forecast bij met wat fase 2 en 3 hebben opgeleverd en reken de omgekeerde DCF opnieuw. Daarnaast leg ik de P/E en de verwachte winstgroei naast elkaar. Rente-inkomsten of een eenmalige belastingpost kunnen een aandeel goedkoop laten lijken, dus ik reken de P/E ook zonder die posten. De EV/FCF uit mijn eindwaarde leg ik naast die van sectorgenoten. Mijn forecast geeft één modelwaarde per aandeel, met de aannames en de rekendatum erbij. Dat is geen koersdoel. Een bear en een bull reken ik in de snelle analyse niet, want een goede base maken is al moeilijk genoeg. Een bear en een bull worden daarna al snel willekeurig, en dan ben ik aan het gokken. Die scenario's horen bij de [uitgebreide analyse](03-Uitgebreid-Analyseren.md).
6. **Fase 5, prijs-kwaliteitmatrix.** Ik zoek de bear case die de markt al heeft voordat ik er zelf een bedenk. Dan geef ik een score van 1 tot 10 voor kwaliteit (hoe goed is het bedrijf) en van 1 tot 10 voor prijs (hoe laag is de waardering tegenover de eigen historie en vergelijkbare bedrijven, waarbij een hoge score een lage prijs is). Een goed bedrijf kan duur zijn en een slecht bedrijf goedkoop, dus ik zoek de combinatie van twee hoge scores. De scores en de modelwaarde zet ik in mijn overzicht van de prijs-kwaliteitmatrix.
7. **Fase 6, technische analyse.** Nu ik een modelwaarde heb, kijk ik naar het moment. Mijn doel is kopen op een hogere bodem. Op de weekgrafiek zoek ik de hogere en lagere toppen en bodems, steun en weerstand bij recente toppen en bodems, en het niveau van 38,2 procent van de laatste bodem naar de nieuwe top. Prompt 2.6 leest daarvoor mijn schermafbeelding van de grafiek. De uitkomst is een zone voor de volgende hogere bodem, wat die bevestigt en bij welke koers het patroon mislukt. Ligt de modelwaarde niet boven die zone, dan helpt een mooie grafiek mij niet.
8. **Fase 7, management.** Ik vergelijk wat het bestuur drie tot vijf jaar geleden beloofde met wat er kwam. Daarna kijk ik naar inkoop, overnames en beloning, en ik lees de laatste call op wat er ontbreekt of verschuift.
9. **Afsluiting.** In `analyse.md` vul ik de checks in en kies ik per kandidaat. Ik schrijf de voorkeursvolgorde op, de belangrijkste open vraag en de eerstvolgende stap. Voor de kandidaat die doorgaat schrijf ik de pre-mortem: het is drie jaar later en de belegging is tegengevallen, wat is er gebeurd en wat had ik eerder kunnen zien?

## Prompts

De prompts staan in [de promptbibliotheek](../05-Resources/AI-Prompts/prompts-library.md) en ik gebruik ze op volgorde in één gesprek, met de projectinstructie erboven. Het nummer van de prompt is het nummer van de fase: fase 0 is prompt 2.0, fase 1 is 2.1 en zo verder tot fase 7 met 2.7. De pre-mortem is 2.8 en de checks en de keuze zijn 2.9. Bij een duidelijke belemmering ga ik meteen naar 2.9. Prompt 2.10 gebruik ik als ik meerdere kandidaten vergelijk. Na mijn keuze maakt prompt 2.11 het beleggingsrapport in Word en pdf, en met een agent gebeurt dat vanzelf. Volgen veel analisten het bedrijf, dan helpt [prompt 3.3, wat de markt gelooft,](../05-Resources/AI-Prompts/prompts-library.md#33-wat-de-markt-gelooft-en-mijn-onderzoeksvragen) al bij fase 5. Elk cijfer dat mijn keuze draagt controleer ik zelf bij de bron.

## Checks

Alle zestien, verdeeld over de fasen zoals in de tabel. Een belemmering bij een directe check kan genoeg zijn om te stoppen, en dan hoef ik de rest niet af te maken. Een onbekend antwoord is een open vraag en geen bewijs.

## Wat ik vastleg

Het werkboek en `analyse.md` in de werkmap. In het [universumbestand](05-Universum-Bijhouden.md) zet ik de fase (uitgebreide analyse, later terugkomen met datum, of gestopt), de these in één zin, de belangrijkste open vraag en de volgende actie. Een kandidaat die stopt krijgt de reden erbij, want van een No Go zonder reden leer ik niets.

## Wanneer de stap af is

De [Definition of Done](Bijlagen/03-Definition-of-Done.md) voor de snelle analyse: ik begrijp de eerste kans en de belangrijkste belemmeringen genoeg om te kiezen waar mijn volgende twintig uur heen gaan. Ik heb de kandidaat vergeleken met de andere kansen en de keuze staat in `analyse.md`. Voor dieper onderzoek ligt er een pre-mortem.

## Hoe lang het duurt

Ongeveer acht uur per kandidaat, en het grootste deel daarvan zit in fase 1. Een naam die in fase 0 of fase 1 afvalt kost een uur of twee, en dat is de bedoeling. Zit ik na een dag nog in fase 3, dan pak ik het [vastloopprotocol](Bijlagen/04-Vastloop-Protocol.md) erbij, want meestal ben ik dan aan het verzamelen in plaats van aan het filteren.

De content op Belegger Kees is uitsluitend bedoeld voor educatieve doeleinden en vormt geen persoonlijk beleggingsadvies. Beleggen brengt risico's met zich mee. De waarde van beleggingen kan fluctueren en je kunt je inleg verliezen. Resultaten uit het verleden bieden geen garantie voor de toekomst. Raadpleeg een erkende financieel adviseur voor advies op maat. Belegger Kees is geen geregistreerde beleggingsonderneming bij de AFM.

## Verder lezen

[Analyseproces](README.md) · [Stap 3: Uitgebreid analyseren](03-Uitgebreid-Analyseren.md) · [Hoofdstuk 4: Snelle aandelenanalyse](../02-Manifesto/04-Snelle-Analyse.md) · [No Go checks](Bijlagen/02-NoGo-Checks.md)

---

Bijgewerkt: 24 december 2026. Auteur: Kees van Wanrooij, Belegger Kees. Status: Openbare werkversie; ik verbeter deze methode door haar te gebruiken en helder uit te leggen.
