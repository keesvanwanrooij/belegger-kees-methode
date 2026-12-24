# Templates: vier Excel-werkboeken en drie Word-sjablonen

Dit zijn de bestanden waarin ik mijn methode uitvoer. Elk Excel-werkboek begint met een tabblad Lees mij dat zegt waar het bestand voor is, hoe je het gebruikt en wat de kleuren betekenen. De uitleg staat daar, niet boven de tabellen, zodat alleen de kopregel vastgezet hoeft te zijn. Het werkboek voor de aandelenanalyse is de uitzondering: daar staat de uitleg bovenaan het tabblad notes, want zo werk ik er zelf in.

Ik kopieer een template naar mijn privé werkmap, geef de kopie de naam van het bedrijf of de ronde, en vul die kopie in. De templates hier blijven leeg.

## De bestanden

| Bestand | Stap | Wat erin zit | Staat |
| --- | --- | --- | --- |
| [01-Universum.xlsx](01-Universum.xlsx) | [Stap 5](../../03-Analyseproces/05-Universum-Bijhouden.md) | Eén rij per bedrijf met onderzoeksfase, reden om te volgen, gekoppelde koersdata, een mini-waardering en de koopzone bij mijn rendementseis; een overzicht met tellingen en signalen; een onderhoudslijst | Werkversie, formules gecontroleerd |
| [02-Screening.xlsx](02-Screening.xlsx) | [Stap 1](../../03-Analyseproces/01-Screenen.md) | Kandidaten met ticker, DeGiro-code, land, screener, sector, industrie, businessmodel, reden, risico en omzetmodel, met marktgegevens via het gegevenstype Aandelen; wisselkoersen op Fiat; een automatisch overzicht op Ronde; de acht universums en drie landenlijsten uit de [screeners](../Screeners/screeners.md) | Werkversie, in gebruik bij de ronde van september 2026 |
| [03-Snelle-Analyse.xlsx](03-Snelle-Analyse.xlsx) | [Stap 2](../../03-Analyseproces/02-Snel-Analyseren.md) en [stap 3](../../03-Analyseproces/03-Uitgebreid-Analyseren.md) | Eén werkboek per bedrijf. Voor de snelle analyse: main met de koers en het aantal aandelen, financials met twintig kwartalen, tien boekjaren, een forecast van tien jaar, de waardering en de omgekeerde DCF, en verder signalen, vragen en notes. Voor de uitgebreide analyse: scenario's, concurrenten, management, analisten, rode vlaggen en besluit | Werkversie. De tabbladen voor de snelle analyse komen uit mijn eerste echte analyse (december 2026). De zes voor de uitgebreide analyse zijn nieuw en alleen met testcijfers gecontroleerd |
| [05-Portefeuille.xlsx](05-Portefeuille.xlsx) | [Stap 6](../../03-Analyseproces/06-Kopen-Aanhouden-Verkopen.md) | Posities met these, verkoopregel en signalen; transacties; cash en inleg | Werkversie, formules gecontroleerd |
| [Snelle-Analyse.docx](Snelle-Analyse.docx) | [Stap 2](../../03-Analyseproces/02-Snel-Analyseren.md) | Mijn oordeel bij de snelle analyse: incheck, datasnapshot, business model, markt en groeiruimte, waardering, prijs-kwaliteitmatrix, technische analyse, management, de zestien checks, pre-mortem en keuze. Zelf schrijf ik dit in `analyse.md`, en dit sjabloon is er voor wie liever in Word werkt | Werkversie |
| [Blogpost.docx](Blogpost.docx) | [Stap 7](../../03-Analyseproces/07-Rapporteren-Publiceren.md) | De korte aandelenanalyse volgens de stappen van de snelle analyse: verhaal met conclusie, kerncijfers en zeven kopjes | Werkversie |
| [Onderzoeksrapport.docx](Onderzoeksrapport.docx) | [Stap 7](../../03-Analyseproces/07-Rapporteren-Publiceren.md) | De acht hoofdstukken uit [hoofdstuk 9](../../02-Manifesto/09-Rapportage.md), een correctietabel en de publicatiecontrole | Werkversie |

Werkversie betekent: de formules zijn in Excel doorgerekend en gecontroleerd met testcijfers, maar de bestanden zijn nog niet in een echte doorloop van de methode gebruikt. De snelle en de uitgebreide analyse tonen de echte jaartallen, zodat je bij elke kolom ziet over welk jaar het gaat. Ik verbeter ze aan de hand van die doorlopen, te beginnen met een uitgewerkt voorbeeld in mijn werkmap. De snelle en de uitgebreide analyse staan sinds 22 december 2026 in één werkboek, want zo hoef ik geen cijfers over te nemen. Bestandsnummer 04 is daardoor vervallen.

## Wat alle werkboeken gemeen hebben

Ik bouw mijn Excel-modellen met de standaardkleuren van Excel, zodat ik bij elk getal meteen zie waar het vandaan komt:

| Opmaak | Betekenis |
| --- | --- |
| Blauw getal (standaardkleur Blauw) | Overgenomen uit een bron, zoals een jaarcijfer of een slotkoers |
| Zwart getal | Berekening: een formule |
| Zwart getal op geel (standaardkleur Geel) | Invoer: een getal dat ik kies en waar het model op draait, zoals een groeiaanname of de disconteringsvoet |
| Zwart getal op lichtblauw (standaardkleur Lichtblauw) | Uitkomst: het getal dat het model oplevert |

De kleuren gelden alleen voor getallen. Tekst, zoals een ticker, een ISIN of een sectorindeling, blijft zwart en zonder opvulling. De kopregel is vet en staat vast, zonder het venster te splitsen. Lees mij legt deze kleuren in elk werkboek uit.

Ook de decimalen zijn overal gelijk. Bedragen in miljoenen, percentages en multiples hebben 1 decimaal, een koers of bedrag per aandeel 2, een wisselkoers 4, en aantallen en dagen hebben er geen.

Het screeningwerkboek heb ik ingericht zoals ik een ronde werkelijk doe: geen keuzelijsten en geen velden die mij tijdens het screenen niet helpen kiezen. Ik vul alleen Kandidaten in, want Ronde rekent automatisch.

Tekstcellen waarin ik drie tot vijf zinnen schrijf, zoals een antwoord, een reden of een these, zijn breed en hebben tekstterugloop. Ze groeien mee als ik meer schrijf.

Koers, marktkapitalisatie en koers-winstverhouding zijn invoercellen die ik zelf koppel aan het gegevenstype Aandelen van Excel. Lees mij legt in drie stappen uit hoe. Alle formules gebruiken die cellen, dus zodra ze gekoppeld zijn rekent het werkboek met actuele koersen. Werkt het gegevenstype niet, dan vul ik de cellen met de hand en zet ik de peildatum ernaast.

De snelle en de uitgebreide analyse rekenen met één valuta, want meestal is de koers in dezelfde valuta als het jaarverslag. De bedragen staan in de eenheid die ik kies, duizenden of miljoenen. Het aantal aandelen staat in dezelfde eenheid, zodat winst per aandeel vanzelf klopt.

## De analisten in de uitgebreide analyse

Op het tabblad analisten staat bovenaan de lijst van iedereen die het bedrijf volgt. Daarbij staan de score van elke analist en het koersdoel, teruggerekend naar vandaag. Een koersdoel van december 2026 is voor december 2027, dus daar gaat nog bijna een jaar discount rate af. Daaronder staan het gemiddelde van die koersdoelen, gewogen met de scores, en de lijst met aanscherpingen voor mijn eigen model. Dan volgt een blok per analist: hoe het model werkt, de verwachting naast mijn forecast, de stappen van mijn modelwaarde naar die van de analist, wat er in twee jaar veranderde, de vragen, de taal en de score. Er zijn vijf blokken, en heb ik er meer nodig, dan kopieer ik er een.

## Het model in de uitgebreide analyse

Het tabblad scenario's volgt de indeling uit [hoofdstuk 6.7](../../02-Manifesto/06-DCF-Model.md). Het midden haalt de omzet en de nettowinst uit mijn forecast in financials. Voor tegenvallend en gunstig vul ik per jaar de groei, de marge, de kasstroomconversie en het aantal aandelen in. Er is één discount rate voor alle drie.

Onder de scenario's staan de waarde per aandeel, het rendement per jaar bij de huidige koers, de Gordon-controle, een tabel met vijf exit P/E's en vijf discount rates, en de omzetgroei die de koers inprijst. Helemaal onderaan staan elf controles, zoals of ik inkoop van eigen aandelen niet dubbel tel.

Ik heb het tabblad gecontroleerd met het voorbeeld uit [hoofdstuk 6.10](../../02-Manifesto/06-DCF-Model.md#610-een-volledig-voorbeeld). Vul je die cijfers in, dan hoort er 10,55, 24,37 en 38,05 per aandeel uit te komen.

De koopzone op het tabblad besluit volgt uit de scenario's. De onderkant is de koers waarbij het tegenvallende scenario mijn rendementseis haalt en de bovenkant is de koers waarbij het midden dat doet. Daaronder is ruimte voor mijn eigen afweging.

## Werk en controle

Ingevulde versies blijven in mijn privé werkmap, die buiten deze repository blijft. Alleen een gecontroleerde, bewust gekozen versie gaat naar een openbaar dossier in [Onderzoek](../../04-Onderzoek/README.md). Ik publiceer geen lokale bestandspaden, posities uit het portefeuillebestand of gegevens van anderen.

Een werkboek dat rekent is nog geen goede analyse. De formules controleren de rekenkunde; de aannames, de bronnen en de conclusie controleer ik zelf. Vind je een fout in een template, dan hoor ik dat graag via de [community](../../06-Community/README.md).

De content op Belegger Kees is uitsluitend bedoeld voor educatieve doeleinden en vormt geen persoonlijk beleggingsadvies. Beleggen brengt risico's met zich mee. De waarde van beleggingen kan fluctueren en je kunt je inleg verliezen. Resultaten uit het verleden bieden geen garantie voor de toekomst. Raadpleeg een erkende financieel adviseur voor advies op maat. Belegger Kees is geen geregistreerde beleggingsonderneming bij de AFM.

## Verder lezen

[Resources](../README.md) · [Analyseproces](../../03-Analyseproces/README.md) · [De Belegger Kees Methode](../../README.md) · [Wanneer een stap voldoende is](../../03-Analyseproces/Bijlagen/03-Definition-of-Done.md)

---

Bijgewerkt: 24 december 2026. Auteur: Kees van Wanrooij, Belegger Kees. Status: Openbare werkversie; ik verbeter deze methode door haar te gebruiken en helder uit te leggen.
