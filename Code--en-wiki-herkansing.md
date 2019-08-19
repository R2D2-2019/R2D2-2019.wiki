
# Code / Wiki Herkansing
## Algemeen
- Jullie hebben de tijd tot 31 augustus. Om of voor 2359u leveren jullie het gemaakte werk in door een link (of meerdere links) naar mij te mailen.
- Voor de herleidbaarheid werk je in een eigen repository. Als je bestaande code moet uitbreiden werk je in een eigen branch. Het is voor de beoordeling van belang dat terug te vinden is wat jouw aandeel is, je hebt zelf te verantwoordelijkheid dat dit makkelijk terug te vinden is.
- Tijdens het project laat je tenminste een keer iemand anders je code reviewen, en lever je tenminste een code-review voor iemand anders. Dit gebeurt via een pull-request van een feature-branch naar een release branch. Neem in je de email waarin je je werk inlevert een link op naar de pull-request(s) waar je een review op hebt gedaan.
- Je bent zelf verantwoordelijk om ervoor te zorgen dat de code-reviews gebeuren, zowel het geven als het ontvangen. **Maak hier dus van te voren duidelijke afspraken over met elkaar: wie reviewt wie, en wanneer gaat dit gebeuren?**

## Projecten
Hieronder staat een lijst projecten waaruit je kunt kiezen voor het herkansen van het R2D2 code/wiki gedeelte. Bij de opdrachten met een [W] is wiki-documentatie een _must_, kies deze dus alleen als je ook de wiki moet herkansen of het niet erg vind hier extra werk in te steken. De gegeven beschrijving bij iedere opdracht is een minimum, je kunt hier zelf op uitbreiden als je bang bent niet genoeg code te hebben voor een beoordeling.
De opdrachten worden verdeeld volgens het "wie het eerst komt, die het eerst maalt" principe: pas deze pagina en zet je naam achter een opdracht om deze te claimen. Eventueel kun je onder het kopje een regel "Review: $naam" toevoegen om je aan te bieden een project te reviewen.
In sommige gevallen is er hardware beschikbaar. In dat geval kun je deze bij Wouter (tot de 26e) of Brian (tot de 18e) in het Turing-Lab ophalen.


### Laser Servo Turret - Rik Honcoop
Schrijf een interface om [deze](www.thingiverse.com/thing:3009713) laser-turret aan te sturen via een PCA9685. De turret moet overweg kunnen met een X/Y coordinaat, gegeven de afstand waarop het vlak zich bevindt. Eventueel kun je gebruik maken van een ultrasone-sensor om deze afstand vanaf de turret zelf te achterhalen. In je code wordt eerst de hoek uitgerekend waarop gericht moet worden, en vervolgens wordt deze hoek gebruikt om de servo's aan te sturen. In het Turing-Lab is een aantal geprinte examplaren met servo's beschikbaar.

### Dansmat -Lars Versteeg
Review: Stefan van der Ham
In het Turing-lab is een [dans-mat](https://www.amazon.com/PlayStation-2-Dance-Mat/dp/B00005V4NS) aanwezig die als alternatieve hardware voor de Manual Control Module moet dienen. Hiervoor dient de bestaande code uitgebreid te worden. De dansmat is voor deze opdracht beschikbaar.

### Plant Rescue System Bryan Campagne
Onze rescue-robots moeten niet alleen mensenlevens kunnen redden, maar ook planten in leven kunnen houden. Maak een systeem dan op basis van vochtsensoren de toestand van een plant kan bepalen. Gegeven een gewenste vochtigheid moet het systeem communiceren dat de plant water nodig heeft, goed is, of teveel water heeft gekregen. Deze informatie moet op een display af te lezen zijn, en via CAN-bus kunnen worden gecommuniceerd.

### [W] NRF24L01+ Radio Communicatie - Sjoerd de Zaaijer
Integreer de een NRF24L01+–module als mogelijk medium voor de externe communicatie-module. Maak een proof of concept waar twee systemen via de module informatie kunnen uitwisslen.

### [W] Servo Interface - Stefan van der Ham
Review: Lars Versteeg
Maak een abstracte interface voor een servo die via een PCA9685 aangestuurd wordt. Maak hierbij meerdere concrete implementaties (via de PCA, direct, via RTOS) en gebruik decorators voor bijvoorbeeld logging, testing en het spiegelen van een draaiing (minstens drie verschillende).

### [W] Robotarmen - Bart van Netburg
Maak een abstracte interface om meerdere typen robot-arm op hoog niveau aan te kunnen sturen. Het moet via de interface mogelijk zijn een coordinaat en richting op te geven, die daarna in de concrete implementaties (minstens 2) vertaald wordt voor de specifieke robot-arm. De robot-armen die voor R2D2 zijn gebruikt (plus enkele anderen) zijn in het Turing-Lab beschikbaar.

### [W] LiPo Tester
Maak een tester voor de LiPo batterijen zoals die bij het Group Project gebruikt worden. De tester moet de status van een batterij kunnen bepalen, zowel in hoeverre deze geladen is alsook een laad/ontlaad cyclus uitvoern om te zien of de batterij nog bruikbaar is. Voor deze opdracht zijn LiPo's beschikbaar.

### [W] Post-rescue Victim Comforting - Gregory Rochat
Maak een systeem dat op basis van een gegeven temperatuur en trek-tijd thee of koffie kan zetten voor een gered slachtoffer. Het systeem moet, afhankelijk van de gekozen drank, water naar de juiste temperatuur brengen en ervoor zorgen dat de thee of koffiebonen in de juiste dosis en voor de juiste tijd in het water zitten. Eventueel kan door middel van een kleursensor bepaald worden of de drank gereed is voor consumptie. Voor dit project kan een waterkoker (zelf aanschaffen) gedeclareerd worden bij het Turing-Lab. Implementatie van RFC 2324 is optioneel.