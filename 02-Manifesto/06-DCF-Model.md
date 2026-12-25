# DCF, exit multiple en intern rendement: hoe ik een bedrijf waardeer

Waardering is voor mij een manier om mijn verwachtingen zichtbaar te maken. Ik wil weten welk rendement per jaar uit mijn aannames volgt en hoeveel risico ik daarvoor neem. Die verhouding vergelijk ik met de andere kansen op mijn lijst. Een koersdoel noem ik alleen met de methode, de aannames, de rekendatum en mijn eigen positie erbij, want de uitkomst hangt volledig af van aannames die van mij zijn. Daarom laat ik zien hoe ik reken, welke cijfers ik gebruik en waar ik onzeker ben.

Dit is het langste hoofdstuk van het manifesto, en dat is bewust. Hier staat welke cijfers ik uit een jaarverslag haal en waar ze staan, wat het verschil is tussen de kasstroom voor het hele bedrijf en de kasstroom voor de aandeelhouder, waar IFRS en US GAAP mijn getallen anders maken, welke parameters ik schat, hoe ik de eindwaarde kies en hoe het model in Excel staat. De afleidingen achter de formules staan in [de bijlage](#bijlage-de-formules-die-eronder-liggen), zodat je de uitleg kunt volgen zonder ze eerst door te werken.

Ik gebruik twee rekenmethoden, elk voor een eigen vraag. De uitgebreide analyse gebruikt het winstmodel uit 6.1 tot en met 6.8, want daar neem ik mijn besluit. Een [volledig voorbeeld met alle tien jaren](#610-een-volledig-voorbeeld) staat aan het eind. De snelle analyse gebruikt [een korte omgekeerde DCF](#69-de-korte-route-omgekeerde-dcf-op-de-aangepaste-vrije-kasstroom), want daar wil ik snel weten of ik moet stoppen.

## 6.1 Wat ik uit een waardering wil halen

Een DCF beantwoordt één vraag: wat is het geld dat ik later krijg vandaag waard? Geld van later is minder waard, want ik moet erop wachten en ik weet niet zeker of het komt. Wil ik 10 procent per jaar verdienen, dan betaal ik voor 110 euro over een jaar vandaag 100 euro. Voor 121 euro over twee jaar betaal ik ook 100 euro, want 100 × 1,10 × 1,10 is 121.

```text
Waarde vandaag = bedrag in jaar t / (1 + r)^t
```

Dat doe ik voor elk jaar en daarna tel ik alles op. Een aandeel is zo de som van alle kasstromen die ik verwacht, elk teruggerekend naar vandaag. Dat is wat DCF betekent: discounted cash flow.

Mijn model loopt over jaren 1 tot en met 10, met mijn investering in jaar 0. Aan het einde van jaar 10 schat ik wat het aandeel dan waard is met een exit multiple: een koers-winstverhouding waartegen de markt het bedrijf dan naar mijn verwachting waardeert. Gordon Growth, een formule voor de waarde van kasstromen die daarna blijven groeien, gebruik ik alleen als controle.

De uitkomst die ik gebruik is het interne rendement, afgekort IRR. Dat is het percentage waarbij de contante waarde van alle kasstromen, inclusief mijn aankoop, op nul uitkomt. Het volgt dus uit wat ik invoer. Het vertelt mij welk rendement bij mijn scenario past, niet dat dat scenario uitkomt.

Stel dat een fictieve belegging A in mijn scenario 15 procent per jaar oplevert en belegging B 12 procent. Draagt B aanzienlijk minder risico en heb ik meer vertrouwen in die prognose, dan kan B voor mij de betere afweging zijn. In mijn prijs-kwaliteitmatrix zet ik het verwachte rendement daarom naast mijn inschatting van risico en voorspelbaarheid. Een groter verwacht rendement in een rekenmodel is geen compensatie voor een risico dat ik niet begrijp.

De discount rate en het interne rendement lijken op elkaar, maar ze doen iets anders. De discount rate kies ik vooraf: het is het rendement dat ik wil. Het interne rendement komt eruit: het is het rendement dat ik bij deze koers krijg als mijn scenario uitkomt. Ligt het interne rendement boven mijn discount rate, dan ligt de berekende waarde boven de koers. Het zijn dus twee kanten van dezelfde som.

## 6.2 Welke cijfers ik uit het jaarverslag haal

Ik werk vanuit de jaarrekening zelf en niet vanuit een dataleverancier. Een leverancier kan een definitie anders kiezen dan het bedrijf, en dan reken ik met een getal dat ik niet kan uitleggen. Dit zijn de posten die mijn model nodig heeft, met de naam onder IFRS, de naam onder US GAAP en de plek waar ik ze vind.

| Wat ik nodig heb | IFRS | US GAAP | Waar het staat |
| --- | --- | --- | --- |
| Omzet | Revenue | Revenue of Net sales | Bovenaan de winst-en-verliesrekening |
| Nettowinst voor gewone aandeelhouders | Profit for the year attributable to owners of the parent | Net income attributable to common stockholders | Onderaan de winst-en-verliesrekening. Niet de winst inclusief minderheidsbelangen |
| Gewogen gemiddeld aantal aandelen, verwaterd | Diluted weighted average number of shares | Diluted weighted average shares outstanding | Bij de winst per aandeel, toelichting onder IAS 33 of ASC 260 |
| Uitstaande aandelen op balansdatum | Issued and outstanding shares | Shares outstanding | Toelichting eigen vermogen; bij een Amerikaans bedrijf ook op de voorpagina van de 10-K |
| Operationele kasstroom | Cash flows from operating activities | Net cash provided by operating activities | Kasstroomoverzicht |
| Investeringen in vaste activa | Purchase of property, plant and equipment; purchase of intangible assets | Purchases of property and equipment; capitalized software | Kasstroomoverzicht, investeringsactiviteiten |
| Betalingen voor leases | Repayment of lease liabilities, en de rente daarop | Bij operationele leases: onderdeel van de operationele kasstroom; bij financiële leases: financieringsactiviteiten | Kasstroomoverzicht en de leasetoelichting |
| Vrije kasstroom zoals het bedrijf die zelf definieert | Free cash flow, met de eigen definitie van het bedrijf | Free cash flow, als non-GAAP maatstaf met aansluiting | Bestuursverslag of MD&A; altijd de definitie erbij lezen |
| Afschrijvingen en amortisatie | Depreciation and amortisation, inclusief afschrijving van gebruiksrechten | Depreciation and amortization | Kasstroomoverzicht en toelichting |
| Aandelenbeloning | Share-based payment expense | Stock-based compensation | Kasstroomoverzicht, als niet-kasuitgave, en de toelichting |
| Cash, financiële schuld, leaseverplichtingen | Cash and cash equivalents; borrowings; lease liabilities | Cash; debt; lease liabilities | Balans en de toelichtingen op schuld en leases |
| Verwachting van het bestuur | Outlook of guidance | Guidance | Persbericht bij de cijfers en de presentatie |

Bij elk cijfer noteer ik de verslagperiode, de valuta en de eenheid. Een halfjaarcijfer is geen jaarcijfer, en een bedrag in duizenden is geen bedrag in miljoenen. Die twee fouten heb ik zelf gemaakt en ze zijn stil: het model rekent gewoon door.

## 6.3 Winst, kasstroom en de kasstroomconversie

Winst is niet hetzelfde als geld. Een bedrijf kan winst maken en tegelijk al zijn geld nodig hebben voor nieuwe vestigingen, voorraden of klanten die laat betalen. Daarom kijkt een waardering naar kasstroom. Er zijn twee soorten, en het verschil zit in de vraag voor wie het geld is.

| Onderdeel | Aandelenmodel | Ondernemingsmodel |
|---|---|---|
| Kasstroom | FCFE, de vrije kasstroom voor aandeelhouders, na rente en aflossing | FCFF, de vrije kasstroom voor alle financiers samen, vóór rente en aflossing |
| Waarde die eruit komt | Waarde van het eigen vermogen, dus van de aandelen | Waarde van de onderneming, dus aandelen plus schuld |
| Disconteringsvoet | Mijn rendementseis als aandeelhouder | De gewogen kosten van schuld en eigen vermogen samen, de WACC |
| Multiple die erbij past | P/E op de nettowinst, of P/FCFE | Bijvoorbeeld EV/EBIT of EV/EBITDA |
| Schuld | Zit al in de kasstroom verwerkt; niet nog eens aftrekken | Wordt aan het eind van de ondernemingswaarde afgetrokken |

De basisformules zijn:

```text
FCFF = EBIT × (1 - belastingpercentage)
       + afschrijvingen
       - investeringen
       - toename operationeel werkkapitaal

FCFE = nettowinst voor gewone aandeelhouders
       + afschrijvingen
       - investeringen
       - toename operationeel werkkapitaal
       + nieuwe schuld
       - aflossingen
```

Ik werk met het aandelenmodel, omdat mijn eindwaarde een koers-winstverhouding op de nettowinst is. Een P/E maal nettowinst geeft een aandelenwaarde, dus de kasstromen ervoor moeten ook aandelenkasstromen zijn. Wie een P/E combineert met FCFF, vergelijkt twee verschillende dingen. Damodaran beschrijft dit onderscheid in zijn [onderwijsmateriaal over waardering](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/lectures/val.html).

Wat ik niet doe, is FCFE regel voor regel opbouwen voor elk van de tien prognosejaren. Afschrijvingen, investeringen, werkkapitaal, nieuwe schuld en aflossingen zijn elk apart moeilijk te schatten, en vijf onzekere schattingen bij elkaar geven geen zekerder antwoord dan één. In plaats daarvan schat ik de kasstroomconversie: welk deel van de nettowinst komt als vrije kasstroom beschikbaar voor de aandeelhouder.

```text
kasstroomconversie c = vrije kasstroom / nettowinst
FCFE per jaar = nettowinst × c
```

Die verhouding lees ik af uit de historie. Ik neem de vrije kasstroom zoals het bedrijf die zelf berekent, controleer wat er in die definitie zit, en maak hem vergelijkbaar: na alle leasebetalingen, na investeringen, vóór dividend en inkoop van eigen aandelen. Daarna kijk ik wat de verhouding heeft bepaald.

- Investeringen tegenover afschrijvingen. Een bedrijf dat groeit investeert meer dan het afschrijft. Een sportschoolketen die clubs opent heeft jaren waarin de investeringen ver boven de afschrijvingen liggen, en dan is c laag of zelfs negatief terwijl de winst groeit. Zodra het openen vertraagt, stijgt c vanzelf.
- Werkkapitaal. Klanten die vooruitbetalen, zoals leden van een abonnement, geven een gunstig werkkapitaal. Klanten die laat betalen of voorraden die meegroeien vragen geld.
- Aandelenbeloning. Die zit als niet-kasuitgave in de operationele kasstroom, maar het is een echte kost: de aandeelhouder betaalt hem in verwatering. Ik haal hem niet uit de nettowinst en ik reken de verwatering apart mee.
- Leases. Onder IFRS 16 zitten de aflossingen van leaseverplichtingen niet in de operationele kasstroom. Wie dat vergeet, overschat de vrije kasstroom van een huurder van honderden panden fors. Zie 6.4.

De conversie is dus geen vaste eigenschap van een bedrijf. Ze verandert met de fase waarin het zit. In mijn model schat ik c daarom per jaar: laag zolang het bedrijf zwaar investeert, oplopend naar een niveau dat bij een volwassen bedrijf past. Bij een bedrijf dat vooral software levert kan c boven 1 liggen, omdat afschrijvingen op eerdere ontwikkelkosten hoger zijn dan de nieuwe investeringen. Bij een bedrijf met veel vaste activa ligt c bij volwassenheid vaak tussen 0,7 en 1,0. Die bandbreedtes zijn richtpunten uit mijn eigen onderzoek en geen sectornormen; de historie van het bedrijf zelf is de bron.

FCFE is bovendien geen dividend dat ik werkelijk ontvang. Voor een economische waardering mag ik aannemen dat de berekende FCFE beschikbaar is voor de aandeelhouder, en dan beschrijf ik dat als modelaanname. Voor het rendement op mijn eigen positie tel ik alleen wat ik echt ontvang: dividenden en de verkoopopbrengst. Ingehouden kasstroom tel ik niet tegelijk als ontvangen dividend en als extra cash in de eindwaarde.

## 6.4 IFRS en US GAAP: waar ik op let

De meeste bedrijven die ik onderzoek rapporteren onder IFRS, de internationale standaard. Amerikaanse bedrijven rapporteren onder US GAAP. Voor mijn model verschillen de twee op een handvol punten die er echt toe doen, en die loop ik hieronder langs. Ik ben geen accountant; dit is wat ik in de praktijk controleer.

### Leases: IFRS 16 en ASC 842

Dit is het grootste verschil voor de bedrijven die ik volg, want een keten met gehuurde vestigingen heeft honderden leases.

Onder IFRS 16 staat elke lease op de balans als een gebruiksrecht met daartegenover een leaseverplichting. De huur is daarmee uit de operationele kosten verdwenen en teruggekomen als twee andere posten: afschrijving van het gebruiksrecht en rente op de leaseverplichting. Drie gevolgen. De EBITDA stijgt, omdat huur niet meer als kost meetelt. De operationele kasstroom stijgt, omdat de aflossing van de leaseverplichting onder financieringsactiviteiten staat. En de nettoschuld stijgt, omdat de leaseverplichting erbij komt. De nettowinst verandert per saldo weinig, al ligt hij in de eerste jaren van een lease iets lager door de hogere rente.

Onder ASC 842 staat de lease ook op de balans, maar een operationele lease blijft in de winst-en-verliesrekening één huurkost, en de betaling blijft in de operationele kasstroom. Alleen een financiële lease wordt behandeld zoals onder IFRS 16.

Wat ik daarmee doe:

- Ik reken met de nettowinst, want die is tussen beide standaarden redelijk vergelijkbaar. Een EBITDA onder IFRS 16 vergelijk ik nooit met een EBITDA onder US GAAP zonder correctie, en ook niet met een EBITDA van het bedrijf zelf van vóór 2019.
- Bij de vrije kasstroom onder IFRS haal ik alle leasebetalingen eraf, dus de aflossing én de rente, ook als het bedrijf dat in zijn eigen definitie niet doet. Anders is de vrije kasstroom van een huurder te mooi. Sommige bedrijven publiceren daarom zelf een maatstaf als EBITDA less rent of free cash flow after lease payments; die neem ik dan over en controleer ik.
- Bij de nettoschuld noteer ik de leaseverplichting apart. Voor een vergelijking met een sectorgenoot gebruik ik dezelfde basis: met leases bij allebei, of zonder bij allebei.
- Bij EV/EBITDA neem ik de leaseverplichting mee in de ondernemingswaarde als de EBITDA vóór huur is, en laat ik hem weg als de EBITDA na huur is. Eén van beide, nooit half.

### Ontwikkelkosten

Onder IFRS mag een bedrijf ontwikkelkosten activeren als aan de voorwaarden van IAS 38 is voldaan; dan staan ze op de balans en worden ze afgeschreven. Onder US GAAP gaan onderzoeks- en ontwikkelkosten vrijwel altijd direct ten laste van de winst, met een uitzondering voor software. Een Europees softwarebedrijf kan daardoor een hogere nettowinst en een hoger investeringsbedrag tonen dan een Amerikaanse concurrent met dezelfde kosten. Ik lees de toelichting op immateriële activa en kijk hoeveel er per jaar wordt geactiveerd. Voor de kasstroomconversie maakt het niet uit, want de kas is hetzelfde; voor de winstmarge en de P/E wel.

### Aandelenbeloning en aangepaste winst

Beide standaarden nemen aandelenbeloning als kost in de winst. Veel bedrijven publiceren daarnaast een aangepaste winst zonder die kost, onder US GAAP als non-GAAP maatstaf met een verplichte aansluiting. Ik gebruik de gerapporteerde nettowinst als basis en niet de aangepaste. Aandelenbeloning is een echte kost, en het aantal aandelen dat erbij komt zet ik apart in het model als verwatering. Groeit de aandelenbeloning sneller dan de omzet, dan is dat voor mij een vraag aan het bestuur.

### Rente en dividend in het kasstroomoverzicht

Onder IFRS mag een bedrijf betaalde rente onder operationele of onder financieringsactiviteiten zetten, en ontvangen dividend onder operationele of investeringsactiviteiten. Onder US GAAP staat betaalde rente altijd in de operationele kasstroom. Ik controleer waar het staat, want anders vergelijk ik twee operationele kasstromen die niet hetzelfde meten. Voor FCFE maakt de keuze niet uit zolang ik de rente ergens aftrek.

### Eenmalige posten en herzieningen

Een verkoopwinst op een onderdeel, een afwaardering van goodwill, een reorganisatie of een boete zit in de nettowinst van dat jaar. Voor de trend in mijn winstmarge kijk ik daar doorheen, maar ik zet ze wel op een rij: een bedrijf dat elk jaar een eenmalige post heeft, heeft een gewone kost. Herziene cijfers van een vorig jaar neem ik over uit het nieuwste verslag, met een aantekening.

### Wat ik doe bij een Amerikaans bedrijf

Ik lees de 10-K, het jaarverslag dat bij de toezichthouder wordt gedeponeerd. Het aantal uitstaande aandelen staat op de voorpagina met een datum. De cijfers staan in Item 8, de toelichting van het bestuur in Item 7. Ik neem de GAAP-nettowinst, negeer de adjusted EPS als basis, en weet dat bij operationele leases de huur al als kost in de winst zit; daar hoef ik dan niets bij te corrigeren. Bij de vrije kasstroom controleer ik welke definitie het bedrijf gebruikt, want die is onder US GAAP niet voorgeschreven. Het boekjaar loopt regelmatig niet gelijk met het kalenderjaar; dat noteer ik bij de verslagperiode.

## 6.5 De parameters die ik schat

Mijn model heeft weinig parameters, en elke parameter heeft een herkomst. Dit is de volledige lijst.

| Parameter | Per jaar 1 tot en met 10 | Waar ik de schatting op baseer |
| --- | --- | --- |
| Omzet | Uit de bedrijfsparameters, zoals aantal clubs maal leden per club maal omzet per lid, of als groeipercentage per jaar | De historie van elke parameter, de eigen verwachting van het bestuur, de grens van de markt uit de snelle analyse |
| Nettowinstmarge | Percentage van de omzet | De historie onder dezelfde boekhoudstandaard, de operationele hefboom, de marge van een volwassen sectorgenoot als bovengrens |
| Kasstroomconversie c | Vrije kasstroom gedeeld door nettowinst | De historie, gecorrigeerd voor leases, en het investeringsplan van het bedrijf |
| Verandering aantal aandelen | Percentage per jaar, positief bij verwatering. Een daling door inkoop alleen als het geld voor de inkoop van de kasstroom af gaat | De nieuwe aandelen voor het personeel, uit de toelichting op aandelenbeloning |
| Exit P/E | Eén getal voor het einde van jaar 10 | De eigen historische range van het bedrijf, sectorgenoten op dezelfde boekhoudbasis, de groei die ik in jaar 10 nog verwacht |
| Discount rate r | Eén getal | Mijn inschatting van het risico, doorgaans 8 tot 12 procent |
| Duurzame groei g | Eén getal, alleen voor de Gordon-controle | Rond de groei van de economie: ik reken met 2 procent |

Daarnaast zijn er hulpparameters die ik niet in de formules gebruik, maar wel opschrijf om de kasstroomconversie te onderbouwen: afschrijvingen als percentage van de omzet, investeringen als percentage van de omzet, en de verandering in werkkapitaal. Als ik zeg dat c oploopt van 0,3 naar 0,8, moet ik kunnen laten zien dat dat komt doordat de investeringen dalen naar het niveau van de afschrijvingen. Zo blijft één parameter het model sturen, terwijl de onderbouwing zichtbaar blijft.

De discount rate kies ik binnen mijn band op basis van het vertrouwen dat ik in de kasstromen heb:

| Mijn inschatting | Vertrekpunt | Wat ik erbij beoordeel |
|---|---|---|
| Relatief goed te overzien | Rond 8 procent | Voorspelbaarheid, financiering en mijn begrip van de bedrijfsontwikkeling |
| Meer onzekerheid | Rond 10 procent | Variatie in groei, marges, concurrentie en benodigde investeringen |
| Hoger risico | Rond 12 procent | Grotere afhankelijkheid van aannames of een minder voorspelbaar verloop |

Ik gebruik één discount rate voor alle drie de scenario's. Het risico dat het tegenvalt zit al in het tegenvallende scenario, dus met een hogere rate daarbovenop tel ik het dubbel.

Dit zijn mijn persoonlijke richtpunten en geen marktnormen. Risico in een discount rate verwerken lijkt exact, maar de keuze blijft subjectief. Ik maak daarom liever duidelijk welke risico's ik zie dan dat ik extra decimalen gebruik. De WACC, de gewogen gemiddelde vermogenskosten van schuld en eigen vermogen, past bij het ondernemingsmodel en niet bij het mijne; binnen één berekening gebruik ik dezelfde grondslag.

Het rekenwerk per jaar is dan:

```text
omzet_t        = omzet_t-1 × (1 + omzetgroei_t)      of uit de bedrijfsparameters
nettowinst_t   = omzet_t × nettowinstmarge_t
FCFE_t         = nettowinst_t × c_t
aandelen_t     = aandelen_t-1 × (1 + verandering_t)
winst per aandeel_t = nettowinst_t / aandelen_t
FCFE per aandeel_t  = FCFE_t / aandelen_t
```

### Inkoop van eigen aandelen telt één keer

Een bedrijf kan zijn vrije kasstroom maar één keer uitgeven. In mijn model telt die kasstroom al als opbrengst voor mij. Laat ik daarnaast het aantal aandelen dalen omdat het bedrijf met hetzelfde geld aandelen inkoopt, dan tel ik dat geld dubbel.

Een fictief voorbeeld laat zien hoeveel dat scheelt. Een bedrijf groeit niet, zet al zijn winst om in kasstroom en kost 20 keer de winst, ook in jaar 10. Mijn rendement is dan 5,0 procent per jaar. Laat ik het aantal aandelen elk jaar 3 procent dalen zonder het geld van de kasstroom af te halen, dan toont het model 8,2 procent. Haal ik het geld er wel af, dan kom ik weer uit op ongeveer 5 procent, want inkoop tegen dezelfde waardering levert hetzelfde op als dividend.

Daarom reken ik standaard zonder inkoop en neem ik alleen de verwatering mee: de nieuwe aandelen die het personeel krijgt. Wil ik inkoop wel laten zien, dan haal ik per jaar het aankoopbedrag van de FCFE af. Inkoop maakt een aandeel alleen meer waard als het bedrijf onder de werkelijke waarde koopt.

### Drie scenario's

Ik reken drie scenario's door: tegenvallend, midden en gunstig. Ik varieer daarin de echte groeidragers, de marge, de conversie, de verwatering en de exit multiple, en ik zorg dat een scenario intern klopt. Een tegenvallend scenario met hoge omzetgroei en lage investeringen is geen scenario maar een fout.

## 6.6 Jaar 10, de exit multiple en Gordon Growth als controle

Ik kies in het basismodel voor verkoop aan het einde van jaar 10, na de kasstroom van dat jaar. De tien prognosejaren krijgen elk een kolom en jaar 0 staat ervoor. Het is dus een reeks van elf meetmomenten. De snelle analyse rekent ook met tien jaar, dus één forecast is genoeg voor allebei.

| Moment | Jaar 0 | Jaar 1 tot en met 9 | Jaar 10 |
|---|---|---|---|
| Betekenis | Mijn investering | Tussentijdse kasstromen | Laatste expliciete kasstroom plus eindwaarde |
| Kasstroom | Negatief | Volgens het model | FCFE jaar 10 plus aandelenwaarde eind jaar 10 |
| Discontering | Geen | Met de eigen jaarexponent | Met exponent 10 |

De eindwaarde is een multiple op de winst van jaar 10:

```text
Aandelenwaarde eind jaar 10 = exit P/E × nettowinst jaar 10
Waarde per aandeel eind jaar 10 = exit P/E × winst per aandeel jaar 10
```

Dit is een multiple op de winst van het dan afgesloten jaar. Gebruik ik een forward P/E op de verwachte winst van jaar 11, dan moet dat expliciet zo in het model staan.

De exit P/E is de aanname met de meeste invloed op de uitkomst, en ik kies hem in drie stappen. Eerst kijk ik naar de eigen historische range van het bedrijf over vijf tot tien jaar: waar heeft de markt dit bedrijf in rustige jaren gewaardeerd? Dan kijk ik naar sectorgenoten die in jaar 10 op het bedrijf lijken, dus een volwassen bedrijf in dezelfde sector op dezelfde boekhoudbasis. Ten slotte kijk ik naar de groei die ik in jaar 10 nog verwacht. Een bedrijf dat dan nog met 10 tot 15 procent groeit, verdient een hogere multiple dan een bedrijf dat is uitgegroeid naar de groei van de economie. Als vertrekpunt neem ik voor een uitgegroeid bedrijf 12 tot 15, en voor een bedrijf dat nog groeit 15 tot 20. Boven de 20 moet ik kunnen uitleggen waarom, en meestal kan ik dat niet.

Een exit multiple bevat mijn verwachting van een toekomstige marktprijs. Het is daarmee ook een prijsaanname, en niet alleen een berekende intrinsieke waarde. Dat onderscheid wordt uitgelegd bij [exit multiples in Damodarans waarderingsmateriaal](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/AppldCF/derivn/ch12deriv.html).

Gordon Growth gebruik ik als controle op die multiple. De formule rekent de waarde van de kasstromen na jaar 10 uit bij een constante groei g die eeuwig doorgaat:

```text
TV10 = FCFE10 × (1 + g) / (r - g)
PV(TV10) = TV10 / (1 + r)^10
```

Hier is TV10 de eindwaarde aan het einde van jaar 10, PV(TV10) de contante waarde daarvan vandaag, r mijn discount rate en g de duurzame groei vanaf jaar 11. De formule veronderstelt dat r groter is dan g. Uit dezelfde formule volgt welke P/E de Gordon-eindwaarde impliceert: c × (1 + g) / (r - g), met c de kasstroomconversie in jaar 10. Bij c van 0,8, g van 2 procent en r van 10 procent is dat 10,2.

Dat getal laat meteen zien waarom ik Gordon niet als eindwaarde gebruik. De formule gaat ervan uit dat het bedrijf vanaf jaar 11 alleen nog met de economie meegroeit. Voor een bedrijf dat in jaar 10 nog markten opent, is dat te vroeg, en dan valt de waarde te laag uit. Zo zou een groeibedrijf afvallen zonder goede reden. Ik gebruik de Gordon-uitkomst daarom als ondergrens: ligt mijn exit P/E ver boven de geïmpliceerde P/E, dan moet ik kunnen uitleggen welke groei na jaar 10 dat verschil rechtvaardigt. Kan ik dat niet, dan is mijn multiple te hoog. De afleiding staat in [de bijlage](#bijlage-de-formules-die-eronder-liggen).

## 6.7 Excel: zo staat het model in mijn werkboek

Het [werkboek van de aandelenanalyse](../05-Resources/Templates/README.md) heeft een tabblad scenario's met deze indeling. Alle uitkomsten zijn per aandeel, want dan kan ik ze naast de koers leggen.

| Cellen | Inhoud |
|---|---|
| D4 tot en met N4 | De jaarnummers 0 tot en met 10, met op rij 5 het kalenderjaar |
| C8 | Mijn discount rate, één voor alle scenario's. Ik typ hem op het tabblad financials en het tabblad scenario's neemt hem over |
| Rij 12 tot en met 26 | Het midden, met de omzet en de nettowinst uit mijn forecast in financials |
| Rij 28 tot en met 42 | Tegenvallend |
| Rij 44 tot en met 58 | Gunstig |
| D25 | De koers als negatieve begininvestering |
| E25 tot en met M25 | De vrije kasstroom per aandeel in jaar 1 tot en met 9 |
| N25 | De vrije kasstroom per aandeel in jaar 10 plus de eindwaarde |

In Nederlandstalig Excel:

```excel
=IR(D25:N25)
=NHW(C8;E25:N25)+D25
```

De eerste formule berekent het interne rendement. De tweede geeft de netto contante waarde na aftrek van de investering. Alleen NHW(C8;E25:N25) geeft de huidige waarde van de toekomstige ontvangsten.

In Engelstalig Excel heten deze functies IRR en NPV. Bij onregelmatige betaaldata gebruik ik IR.SCHEMA of XIRR met een rij van bijbehorende datums. Microsoft beschrijft dit onderscheid in [de uitleg over NHW en IR](https://support.microsoft.com/nl-NL/Excel/go-with-the-cash-flow-calculate-npv-and-irr-in-excel).

De begininvestering moet in de IR-reeks zitten. Als ik uitsluitend jaren 1 tot en met 10 selecteer en daarin alleen positieve kasstromen staan, bereken ik niet het rendement op mijn aankoop. Lege tussencellen kunnen door Excel worden overgeslagen; een jaar zonder betaling krijgt daarom expliciet 0.

Als fictieve controle investeer ik 100 in jaar 0, ontvang ik negen jaar niets en krijg ik 200 aan het einde van jaar 10. Het interne rendement is dan:

```text
(200 / 100)^(1/10) - 1 ≈ 7,18% per jaar
```

Bij wisselende tekens in de kasstromen kunnen meerdere interne rendementen bestaan. Een foutmelding of een onverwachte uitkomst vraagt controle van de reeks en de netto contante waarde. Ik vervang een fout niet door nul.

Elk scenario heeft de rijen uit 6.5: omzetgroei, omzet, nettowinstmarge, nettowinst, kasstroomconversie, het aantal aandelen, het geld voor inkoop, de vrije kasstroom en de winst per aandeel. Daaronder staan de drie uitkomsten naast elkaar, met het deel dat uit de eindwaarde komt en de Gordon-controle. Onderaan staan de gevoeligheid, het omgekeerd rekenen en een lijst controles die In orde moeten tonen.

## 6.8 Hoe ik de uitkomst weeg

Een uitkomst is pas bruikbaar als ik weet hoeveel ik erop kan bouwen. Daar gebruik ik zes controles voor.

**Het aandeel van de eindwaarde.** Ik bereken hoeveel van mijn waardering uit de eindwaarde komt:

```text
Aandeel eindwaarde = PV(TV10) /
                    (som contante expliciete kasstromen + PV(TV10))
```

De noemer is de modelwaarde vóór aftrek van de aankoopprijs. Is die nul of negatief, dan is dit percentage niet zinvol. Bij negatieve expliciete kasstromen kan het boven 100 procent komen, en dat laat juist zien hoe afhankelijk het model van de toekomst is. Ik heb hiervoor geen vaste bovengrens. Ik beoordeel of dat aandeel past bij mijn vertrouwen in de exit multiple. Verandert het bedrijf in jaar 10 nog sterk, dan kan ik jaren 11 tot en met 15 toevoegen en de eindwaarde naar het einde van jaar 15 verplaatsen. Meer jaren modelleren verlaagt de onzekerheid niet vanzelf; het geeft mij vooral ruimte om de overgang naar een stabielere fase uit te leggen.

**De afstand tussen koers en berekende waarde.** Daar bestaan twee getallen voor, en ik benoem altijd de noemer:

```text
Koersruimte = (berekende waarde - koers) / koers
Korting op berekende waarde = (berekende waarde - koers) / berekende waarde
```

Bij een koers van 100 en een berekende waarde van 130 is de koersruimte 30 procent en de korting op waarde ongeveer 23,1 procent. Andersom: een korting van 30 procent op een berekende waarde van 100 betekent een prijs van 70, en de koersruimte naar 100 is dan ongeveer 42,9 procent. Beide getallen kunnen helpen, maar ze zijn geen synoniemen. Een marge in een model beschermt ook niet tegen iedere fout.

**De gevoeligheid.** Het werkboek toont de waarde per aandeel bij vijf exit multiples en vijf discount rates. Op het tabblad aannames verander ik daarnaast één aanname tegelijk en zie ik welke de waarde het meest beweegt. Dat doe ik in de snelle analyse met de korte route, en bij de waardering opnieuw met het winstmodel, want daar weegt de exit multiple vaak het zwaarst. Als de uitkomst omslaat bij een verschuiving van twee punten in de multiple, weet ik waar mijn onderzoek naartoe moet.

**De omgekeerde waardering.** Ik reken terug welke aanname bij de huidige koers past. Ik houd alle andere aannames vast en los één variabele op, meestal de omzetgroei, met de functie Doelzoeken. Uit één koers kan ik niet tegelijk een unieke groei, marge en multiple afleiden, maar ik zie wel of de markt meer of minder inprijst dan het bedrijf historisch heeft laten zien.

**De koopzone.** Ik reken elk scenario door met mijn rendementseis als discount rate. De waarde die eruit komt is de hoogste koers waarbij ik dat rendement nog haal. Mijn koopzone begint als richtlijn 30 procent onder de waarde in het middenscenario, met een tweede lijn op 50 procent. Het tegenvallende scenario leg ik ernaast. Hoe verder die twee waarden uit elkaar liggen, hoe minder zeker ik ben van het bedrijf en hoe meer korting ik wil. De afweging staat in [hoofdstuk 8](08-Timing.md#83-een-koopzone-bepalen).

**De scenario's naast elkaar.** Ik vergelijk de drie scenario's zonder kanspercentages en zonder gemiddelde, want die percentages zou ik zelf verzinnen. Wat mij het meest zegt, is het tegenvallende scenario: levert dat nog een rendement op dat ik acceptabel vind, dan heb ik een sterke zaak. Levert alleen het gunstige scenario iets op, dan heb ik een hoop.

Verandert er iets in de cijfers, dan werk ik het model bij en bewaar ik de aannames, bronnen en rekendatum. Het [universumoverzicht](07-Universum-Beheren.md) laat zien wanneer ik een waardering voor het laatst heb bekeken. Instappen, aanhouden en verkopen staan in [hoofdstuk 8](08-Timing.md).

## 6.9 De korte route: omgekeerde DCF op de aangepaste vrije kasstroom

In de snelle analyse wil ik weten welke groei de koers vraagt. Daar is een rekensom met één kasstroom en één onbekende genoeg. Ik reken hem twee keer: een eerste keer zodra ik de jaarrekening heb overgetypt (2.1), en opnieuw als ik mijn forecast heb bijgesteld met de markt en de groeiruimte (2.4). Deze route waardeert het bedrijf en de kaspositie apart: de kasstromen van het bedrijf verdisconteer ik, en de netto cash tel ik één keer op.

### De aangepaste vrije kasstroom

```text
Aangepaste FCF = operationele kasstroom
                 - investeringen, inclusief geactiveerde software
                 - aandelenbeloning
                 - rente-inkomsten na belasting
                 + rente-uitgaven na belasting
```

Elke correctie heeft een reden.

- **Rente-inkomsten en rente-uitgaven gaan eruit.** Rente hoort bij de kaspositie en de schuld, en die verrekent de stap van ondernemingswaarde naar aandelenwaarde al. Blijft de rente in de kasstroom terwijl ik de cash ook optel, dan tel ik dezelfde bankrekening twee keer.
- **Aandelenbeloning is een kost.** Personeel betalen in aandelen is hetzelfde als betalen in geld en de aandelen terugkopen. Ik trek de beloning af en houd het aantal aandelen daarna vlak.
- **Een normale belastingdruk.** Is de betaalde belasting tijdelijk lager dan de belastinglast, bijvoorbeeld door compensabele verliezen, dan reken ik met de belastinglast en noteer ik wanneer het verschil eindigt.
- **Leases.** Onder US GAAP zit de betaling van een operationele lease al in de operationele kasstroom, dus de leaseverplichting trek ik niet nog eens af. Onder IFRS 16 trek ik de leasebetalingen af van de vrije kasstroom.

### De rekensom

```text
Ondernemingswaarde vandaag = koers × verwaterde aandelen - netto cash

FCF_t       = aangepaste FCF × (1 + x)^t,  voor t = 1 tot en met 10
Eindwaarde  = FCF_10 × (1 + g) / (r - g)

Modelwaarde = som van FCF_t / (1 + r)^t  +  eindwaarde / (1 + r)^10
```

Ik zoek de groei x waarbij de modelwaarde gelijk is aan de ondernemingswaarde van vandaag. De aangepaste FCF waarmee ik begin is die van het lopende jaar, geschat met de guidance van het bedrijf, of anders die van het laatste boekjaar. Daarbij is r de discount rate, doorgaans 10 procent en tussen 8 en 12 als het risico dat onderbouwt, en g de eeuwige groei van 2 procent. Die x zet ik naast de groei die het bedrijf heeft laten zien en naast de consensus.

De eindwaarde bevat een multiple: (1 + g) / (r - g) is de EV/FCF die uit mijn aannames volgt. Die leg ik naast de EV/FCF van sectorgenoten als controle. Bij deze route blijft alles op het niveau van de onderneming: EV/FCF hoort bij de aangepaste FCF, en P/E hoort bij de nettowinst van het winstmodel.

De marktkapitalisatie reken ik met de uitstaande aandelen van de voorpagina van het laatste verslag. Voor de ondernemingswaarde en de waarde per aandeel gebruik ik het verwaterde gewogen aantal van het laatste kwartaal, want dat vindt een lezer terug in de toelichting op de winst per aandeel. Een grote inkoop of uitgifte daarna noem ik erbij.

### Mijn base en de modelwaarde

Naast de ingeprijsde groei zet ik mijn eigen verwachting. Die reken ik niet met één groeivoet, maar met de forecast in mijn werkboek: per jaar de prestatieparameters, de omzet, de kosten en de belasting. Van de operationele winst zonder rente maak ik de winst na belasting. Daarna schat ik vier dingen: hoeveel van die winst als operationele kasstroom binnenkomt, en welk deel van de omzet naar investeringen, leases en aandelenbeloning gaat. Zo kom ik op de aangepaste FCF per jaar. Die verdisconteer ik met dezelfde r van 10 procent en g van 2 procent. De waarde per aandeel is (modelwaarde + netto cash) / verwaterde aandelen.

Dat is één scenario: mijn base. Een bear en een bull reken ik in de snelle analyse niet (besluit, 12 december 2026), want een goede base maken is al moeilijk genoeg. Een bear en een bull worden daarna al snel willekeurig, en dan ben ik aan het gokken. Bij elke keuze in de forecast zet ik de onderbouwing en bij een eigen inschatting `[aanname]`. De uitkomst is een modelwaarde met aannames en een rekendatum, geen koersdoel. Hij laat zien of de rest van het onderzoek de moeite waard is. Bij een negatieve of heel kleine aangepaste FCF reken ik geen waarde en leg ik uit waarom. Drie scenario's, de koopzone en het rendement komen pas uit het winstmodel in de uitgebreide analyse.

Een fictief rekenvoorbeeld: een aangepaste FCF van 100, een koers van 40, 40 miljoen verwaterde aandelen en een netto cash van 200, alles in miljoenen behalve de koers. De ondernemingswaarde is 40 × 40 - 200 = 1.400. Bij r van 10 procent en g van 2 procent verklaart een groei van ongeveer 3,3 procent per jaar die waarde. De eindwaarde is dan 12,75 keer de kasstroom. Groeit de FCF in mijn forecast 8 procent per jaar, dan is de modelwaarde ongeveer 1.967. De waarde per aandeel is dan (1.967 + 200) / 40, ongeveer 54. De koers vraagt in dit voorbeeld dus veel minder groei dan mijn base. Dit voorbeeld laat alleen zien hoe de rekensom loopt.

### De twee methoden uit elkaar houden

| | Korte route, snelle analyse | Winstmodel, uitgebreide analyse |
| --- | --- | --- |
| Vraag | Welke groei vraagt de koers, en moet ik stoppen? | Welk rendement volgt uit mijn scenario's, en bij welke prijs koop ik? |
| Kasstroom | Aangepaste FCF van het bedrijf, zonder rente | Nettowinst × kasstroomconversie, voor de aandeelhouder |
| Rente en cash | Rente eruit, netto cash één keer erbij | Rente zit in de winst, cash komt er niet apart bij |
| Aandelenbeloning | Aftrekken, aantal aandelen vlak | In de nettowinst, verwatering apart in het aantal aandelen |
| Eindwaarde | Eeuwige groei, EV/FCF als controle | Exit P/E op jaar 10, Gordon als controle |
| Uitkomst | Ingeprijsde groei en één modelwaarde per aandeel uit mijn base | Intern rendement uit drie scenario's en een koopzone met korting op het middenscenario |

Elke kolom klopt op zichzelf, en de fouten ontstaan als je ze mengt. Daarom controleer ik elke berekening op drie vragen. Zit de rente in de kasstroom en tel ik de cash ook op? Trek ik aandelenbeloning af en laat ik het aantal aandelen ook groeien of krimpen? Staat er een P/E op een kasstroom van de onderneming, of een EV/FCF op een winst voor de aandeelhouder?

De korte route werkt het best bij een bedrijf met weinig schuld, omdat mijn rendementseis dan dicht bij de gewogen vermogenskosten ligt. Bij een negatieve of heel kleine aangepaste FCF zegt de rekensom weinig, en begin ik bij het pad naar winst uit check 7. Voor life sciences, banken en vastgoed uit [universum G en H](03-Screening-Systeem.md#32-de-acht-universums) gebruik ik de maatstaven die bij die bedrijven horen.

## 6.10 Een volledig voorbeeld

Dit bedrijf bestaat niet. Het heeft in jaar 0 een omzet van 1.000 miljoen, een nettowinst van 100 miljoen en 100 miljoen aandelen. De winst per aandeel is dus 1,00. De koers is 20, dat is 20 keer de winst. Mijn discount rate is 10 procent.

### Stap 1: het middenscenario per jaar

De omzetgroei zakt van 12 naar 5,7 procent. De marge stijgt van 10 naar 12,7 procent. De kasstroomconversie loopt op van 0,60 naar 0,87, want het bedrijf investeert steeds minder in verhouding tot zijn winst. Er komt elk jaar 1 procent aandelen bij voor het personeel.

| Jaar | Groei | Omzet | Marge | Nettowinst | Conversie | FCFE | Aandelen | Winst per aandeel | FCFE per aandeel | Waarde vandaag |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 12,0% | 1.120 | 10,0% | 112,0 | 0,60 | 67,2 | 101,0 | 1,11 | 0,67 | 0,60 |
| 2 | 11,3% | 1.247 | 10,3% | 128,4 | 0,63 | 80,9 | 102,0 | 1,26 | 0,79 | 0,66 |
| 3 | 10,6% | 1.379 | 10,6% | 146,1 | 0,66 | 96,5 | 103,0 | 1,42 | 0,94 | 0,70 |
| 4 | 9,9% | 1.515 | 10,9% | 165,2 | 0,69 | 114,0 | 104,1 | 1,59 | 1,10 | 0,75 |
| 5 | 9,2% | 1.655 | 11,2% | 185,3 | 0,72 | 133,4 | 105,1 | 1,76 | 1,27 | 0,79 |
| 6 | 8,5% | 1.795 | 11,5% | 206,5 | 0,75 | 154,8 | 106,2 | 1,94 | 1,46 | 0,82 |
| 7 | 7,8% | 1.935 | 11,8% | 228,4 | 0,78 | 178,1 | 107,2 | 2,13 | 1,66 | 0,85 |
| 8 | 7,1% | 2.073 | 12,1% | 250,8 | 0,81 | 203,1 | 108,3 | 2,32 | 1,88 | 0,88 |
| 9 | 6,4% | 2.205 | 12,4% | 273,5 | 0,84 | 229,7 | 109,4 | 2,50 | 2,10 | 0,89 |
| 10 | 5,7% | 2.331 | 12,7% | 296,0 | 0,87 | 257,6 | 110,5 | 2,68 | 2,33 | 0,90 |

De laatste kolom is de FCFE per aandeel gedeeld door 1,10 tot de macht van het jaar. Alle tien jaren samen zijn vandaag 7,84 per aandeel waard.

### Stap 2: de eindwaarde

Eind jaar 10 verwacht ik dat de markt 16 keer de winst betaalt:

```text
Eindwaarde per aandeel = 16 × 2,680 = 42,88
Waarde vandaag         = 42,88 / 1,10^10 = 16,53
Waarde per aandeel     = 7,84 + 16,53 = 24,37
```

De eindwaarde is 68 procent van het totaal. De exit P/E doet er in dit voorbeeld dus veel toe.

De Gordon-controle geeft een P/E van 0,87 × 1,02 / 0,08 = 11,1. Mijn 16 ligt daarboven, want dit bedrijf groeit in jaar 10 nog met 5,7 procent en Gordon rekent daarna met 2 procent. Ik moet dus kunnen uitleggen waarom het na jaar 10 nog een tijd harder groeit dan de economie. Kan ik dat niet, dan is de waarde met Gordon 19,30.

### Stap 3: het rendement

Ik koop voor 20, krijg tien jaar de FCFE per aandeel en verkoop daarna voor 42,88. Het interne rendement is 12,6 procent per jaar. Dat is hoger dan mijn eis van 10 procent, en daarom ligt de waarde boven de koers.

### Stap 4: drie scenario's

| | Tegenvallend | Midden | Gunstig |
| --- | --- | --- | --- |
| Omzetgroei, jaar 1 naar jaar 10 | 6% naar 2,4% | 12% naar 5,7% | 15% naar 7,8% |
| Nettowinstmarge in jaar 10 | 9,1% | 12,7% | 14,5% |
| Conversie in jaar 10 | 0,78 | 0,87 | 0,87 |
| Exit P/E | 12 | 16 | 19 |
| Winst per aandeel in jaar 10 | 1,24 | 2,68 | 3,86 |
| Waarde per aandeel bij 10 procent | 10,55 | 24,37 | 38,05 |
| Rendement per jaar bij een koers van 20 | 1,7% | 12,6% | 18,3% |
| Deel uit de eindwaarde | 54% | 68% | 74% |

Mijn koopzone begint 30 procent onder de waarde in het midden, dus op 17,06. De tweede lijn met 50 procent korting ligt op 12,19. De koers van 20 ligt maar 18 procent onder mijn waarde en dus nog boven de zone. In het midden verdien ik dan genoeg, maar als het tegenvalt is het maar 1,7 procent per jaar. Ik zou hier dus wachten op een lagere koers.

### Stap 5: hoe gevoelig is de uitkomst?

De waarde per aandeel in het middenscenario bij een andere exit P/E en een andere discount rate:

| Exit P/E | 8% | 9% | 10% | 11% | 12% |
| --- | --- | --- | --- | --- | --- |
| 12 | 23,6 | 21,9 | 20,2 | 18,8 | 17,4 |
| 14 | 26,1 | 24,1 | 22,3 | 20,7 | 19,1 |
| 16 | 28,6 | 26,4 | 24,4 | 22,5 | 20,9 |
| 18 | 31,1 | 28,7 | 26,4 | 24,4 | 22,6 |
| 20 | 33,6 | 30,9 | 28,5 | 26,3 | 24,3 |

Onder de 20 is het aandeel bij die aannames te duur. Twee punten in de P/E schelen hier ongeveer 2 euro per aandeel.

Omgekeerd kan ik vragen welke groei de koers van 20 inprijst. Houd ik de rest gelijk en verlaag ik de groei in elk jaar met 2,5 procentpunt, dan komt de waarde uit op 20. De omzet groeit dan gemiddeld 6,3 procent per jaar in plaats van 8,8 procent. Nu heb ik een vraag die ik kan onderzoeken: hoe zeker ben ik dat dit bedrijf harder groeit dan 6,3 procent?

### Waar ik elk model op controleer

- Tel ik het geld voor inkoop dubbel, omdat ik het aantal aandelen laat dalen?
- Tel ik cash nog apart op, terwijl de rente erover al in de nettowinst zit?
- Hoort mijn multiple bij de winst van hetzelfde jaar?
- Past de conversie bij de groei? Een bedrijf dat hard groeit en bijna niets investeert, bestaat zelden.
- Is mijn exit P/E gelijk aan de P/E van nu, zonder dat ik kan uitleggen waarom?

## Bijlage: de formules die eronder liggen

Dit deel is er om na te rekenen. Je hebt het niet nodig om de methode te begrijpen.

### Gordon Growth

De formule gebruikt de eerstvolgende kasstroom na de prognoseperiode, dus die van jaar 11:

```text
TV10 = FCFE11 / (r - g)
FCFE11 = FCFE10 × (1 + g)

TV10 = FCFE10 × (1 + g) / (r - g)
```

Groei, valuta en inflatie moeten op dezelfde basis staan, en de kasstroom moet de investeringen bevatten die de groei mogelijk maken.

### Kasstroomconversie en de bijbehorende P/E

Noem c de verhouding tussen FCFE en nettowinst in jaar 10:

```text
c = FCFE10 / nettowinst10

P/E op jaar-10-winst = TV10 / nettowinst10
                     = c × (1 + g) / (r - g)
```

Zijn FCFE en nettowinst gelijk, dan is c gelijk aan 1. De factor (1 + g) staat erin omdat de formule begint bij de kasstroom van het jaar erna.

### Waarom een FCF-marge hier niet in de noemer hoort

Een FCF-marge is FCF gedeeld door omzet. Dat is een andere verhouding dan kasstroomconversie. Bij dezelfde periode en dezelfde aandelenkasstroom geldt:

```text
FCFE-marge = FCFE / omzet
nettowinstmarge = nettowinst / omzet
c = FCFE-marge / nettowinstmarge
```

Ik vermenigvuldig de afgeleide P/E dus met de kasstroomconversie. Ik deel niet door een los genoemde FCF-marge, en `P/E × winst / FCF-marge` is geen juiste definitie van aandelenwaarde.

Een fictief rekenvoorbeeld: nettowinst in jaar 10 is 10, FCFE is 6, r is 10 procent en g is 2 procent. Dan is c gelijk aan 0,6, is de eindwaarde 6 × 1,02 / 0,08 = 76,5 en is de bijbehorende P/E 7,65. Dit voorbeeld laat alleen zien dat de formules op elkaar aansluiten.

### Van ondernemingswaarde naar aandelenwaarde

Wie toch met FCFF en een ondernemingswaarde werkt, komt zo bij de aandelen uit:

```text
Aandelenwaarde = ondernemingswaarde
                 - financiële schuld
                 - leaseverplichtingen (als de kasstroom vóór leasebetalingen is)
                 - minderheidsbelangen
                 - preferente aandelen
                 + cash en liquide beleggingen
```

Elke post komt één keer voor. Een leaseverplichting die al in de kasstroom is verwerkt, wordt hier niet nog eens afgetrokken.

## Verder lezen

[Alle hoofdstukken](README.md) · [De Belegger Kees Methode](../README.md) · [Bronnen en redactionele werkwijze](../01-Docs/README.md) · [Template uitgebreide analyse](../05-Resources/Templates/README.md)

Correctie van 12 september 2026: dit hoofdstuk beschrijft het model nu als winstmodel met kasstroomconversie in plaats van een opbouw van de vrije kasstroom regel voor regel. De secties over de jaarrekening onder IFRS en US GAAP en over leases zijn nieuw. De rekenvoorbeelden zijn ongewijzigd.

Aanvulling van 2 november 2026: de snelle analyse rekent nu met een korte omgekeerde DCF op de aangepaste vrije kasstroom, zie 6.9. Het winstmodel blijft de methode van de uitgebreide analyse.

Aanpassing van 12 december 2026: de korte route rekent niet meer met bear, base en bull en een gewogen gemiddelde van 25/50/25. Er is één base uit mijn eigen forecast, en de omgekeerde DCF reken ik in fase 1 en opnieuw in fase 4. De eeuwige groei is 2 procent in plaats van 2 tot 3 procent, en het rekenvoorbeeld is daarop aangepast.

Aanvulling van 22 december 2026: 6.1 legt nu uit wat terugrekenen betekent en 6.10 is een volledig voorbeeld. Nieuw in 6.5 is dat inkoop van eigen aandelen maar één keer mag meetellen. Eerder liet ik het aantal aandelen dalen zonder te zeggen dat het geld dan van de kasstroom af moet. Het Gordon-voorbeeld in 6.6 rekent nu met 2 procent groei in plaats van 3 procent.

Aanpassing van 24 december 2026: in de korte route schat ik de kasstroom nu met vier zichtbare verhoudingen in plaats van één conversie. De gevoeligheidsanalyse staat op het tabblad aannames, en bij de scenario's staan geen kanspercentages meer.

De content op Belegger Kees is uitsluitend bedoeld voor educatieve doeleinden en vormt geen persoonlijk beleggingsadvies. Beleggen brengt risico's met zich mee. De waarde van beleggingen kan fluctueren en je kunt je inleg verliezen. Resultaten uit het verleden bieden geen garantie voor de toekomst. Raadpleeg een erkende financieel adviseur voor advies op maat. Belegger Kees is geen geregistreerde beleggingsonderneming bij de AFM.

---

Bijgewerkt: 25 december 2026. Auteur: Kees van Wanrooij, Belegger Kees. Status: Openbare werkversie; ik verbeter deze methode door haar te gebruiken en helder uit te leggen.
