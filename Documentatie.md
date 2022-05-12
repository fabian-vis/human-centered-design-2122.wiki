# Dit is mijn documentatie van het vak Human Centered Design.

Ik het volgende onderwerp gekozen:
> Eric wil graag met zijn stem basishandelingen kunnen uitvoeren binnen documenten, zoals copy/paste. Hier is het de taak om uit te zoeken welke handelingen hij nog meer vaak gebruikt, en hoe je die op een voor Eric zo prettig mogelijke manier kunt laten werken.

De eerste dag heb ik vooral onderzoek gedaan naar hoe ik het wil gaan aanpakken. Ik heb allereerst gezocht naar hoe ik Voice kan implementeren in een website. Na een tijdje rond gekeken te hebben kwam ik op deze link: https://code-boxx.com/voice-commands-javascript-speech-recognition/#sec-download

Ik kan niet de hele code uitleggen maar de delen die van belang zijn zijn de volgende:

Hiermee wordt er een taal ingesteld:

```javascript
voice.recog.lang = "nl-nl";
```

En verderop worden de commands aangemaakt: 

```javascript
var cmd = {
    "kopieer artikel 1": () => {
        var content = document.getElementById('textArea1');
        content.select();
        document.execCommand('copy');
        alert("Artikel 1 gekopieerd!");
    },
```

"kopieer artikel 1" is in dit geval het gedeelte wat door de gebruiker gezegd moet worden. Daarna kan javascript function neerzetten waarin wat gedaan wordt. Hierboven word bijvoorbeeld een artikel gekopieerd.

***

Nadat ik met Voice tekst kon kopiëren was de volgende stap om met Voice tekst op een bepaalde plek te plakken. Ik heb op internet onderzoek gedaan naar verschillende manieren om tekst te plakken met een javascript functie. Het volgende stukje script vond ik het beste werken:

```javascript
"plak artikel 1": () => {
        navigator.clipboard
            .readText()
            .then(
                cliptext =>
                (document.getElementById('kopieerArea1').innerText = cliptext),
                err => console.log(err)
            );
    },
```
bron https://javascript.plainenglish.io/how-to-copy-paste-text-into-clipboard-using-javascript-1bb5f96325e8

De volgende stap is in gesprek gaan met Eric om erachter te komen wat hij vind van het ontwerp en welke features hij er graag bij zou willen hebben.
***


### feedback Eric Donderdag 21 April

houdt van lezen, films, spelletjes en muziek. kan arm niet helemaal goed bewegen. heeft wel volledige controle over spieren. is niet spastisch en kan een telefoon prima besturen. Werkt bij de toegankelijkheid van de gemeente van Amsterdam. Knippen plakken is eigenlijk voor een kennis met wat minder kracht in spieren. Scrollen met twee vingers is lastig. Heeft een microsoft surface pro laptop. gebruikt microsoft edge als browser. 

feedback opdracht:

selecteren is wel een dingetje. is een beetje moeilijk uit te voeren. misschien de mogelijkheid om helemaal geen knop te hebben en dat die dan per sessie luisterd. geef als feedback dat hij aan het luisteren is. Zoeken en selecteren kan een goeie zijn.

spreadsheet vaak dezelfde dingen meerdere keren kunnen kopiëren op andere plekken. bepaalde types data snel zou kunnen aanpassen. van het ene naar het ander bestand kopiëren klopt de opmaak dan nog wel. Dingen als bold en Italic. 

dus selecteren, copy paste en bepaalde stukjes kunnen aanpassen.

## Week 2

Wat ik nu wil gaan maken is dat Eric doormiddel praten een gedeelte kan highlighten van text zodat deze makkelijk aanpasbaar is. Ik heb hier een hele middag aan besteed maar het is mij niet gelukt om dit te maken. Wat ik wel gemaakt heb is een plek waar tekst geplakt kan worden en dan kan Eric zoeken op een specifiek iets (door te typen of Voice gebruiken)en dit highlighten. 

### Wat wil ik weten van Eric

* Wat vind hij het design.
* Wat vind hij van de feature van het highlighten.
* Wat vind hij van de interface.
* Wat zou hij nog verder willen toevoegen.


## Week 2 feedback Eric

legt zijn hand op de muis in een vuist vorm en leunt naar links of rechts om de muis te bedienen. Bedienen gaat vlot en gemakkelijk waarschijnlijk door jaren gebruik. De persoon in kwestie kan niet heel goed een muis bedienen dus misschien is tabben een betere optie. 

Plakken op specifieke plekken is een groot pijnpunt voor diegene.

**Kan niet typen en liever geen muis bedienen.**

voice command: Een woord zeggen en dan meteen naar dat betreffende woord springen op de pagina.

Feedback krijgen van wat je gezegd heb is erg belangrijk.

Feedback van de knop als hij record. Bijvoorbeeld rood als die niet record en groen als ie aan staat.

Feedback krijgen als er iets gekopieerd of geplakt is.

Feedback van eigen prototype:

Eric vond het specifiek highlighten van een woord in een grote lap text erg handig. Misschien nog even kijken naar layout dat de buttons niet te ver uit elkaar staan. Ook andere algemene feedback dingetjes zoals button feedback enzovoort.

houd van Dungeons and dragons maar het is niet specifiek voor Eric.

Week 2 resultaat: 

<img width="1569" alt="Schermafbeelding 2022-05-11 om 10 12 53" src="https://user-images.githubusercontent.com/70572501/167801784-35cd337f-0f83-40b0-a36d-d4f5e393d49b.png">


Week 3 wat ga ik doen:

Ik ga het meer voor Eric maken. Ik had vernomen dat hij van Dungeons and dragons houd dus ga ik proberen een beetje die style aan te houden. Ook ga ik de feedback wat beter maken zoals bij de button en ik ga wat aan de layout veranderen. Verder denk ik niet dat ik qua technische dingen nog wat ga implementeren. Simpel weg omdat ik daar niet aan toe ga komen en het te hoog gegrepen is voor mij.

Week 3 testen met Eric

Feedback:

Design was leuk. Grappig poppetje toegevoegd. Functionaliteit vond Eric oprecht handig dus dat was top. Alleen was de volgorde niet helemaal duidelijk. Ik had het kopieer gedeelte eigenlijk boven het zoek gedeelte moeten zetten omdat dat iets is wat eerder gedaan moet worden. Ik kwam hierachter door Eric eerst zelf door de applicatie heen te laten gaan om te kijken of die het begreep en het was duidelijk dat hij dacht dat hij eerst iets moest zoeken.





