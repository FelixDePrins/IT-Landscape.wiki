# Wat is Docker?

Docker is een open-source platform dat is ontworpen om te voorkomen dat applicaties wel op de ene computer werken, maar niet op een andere. Docker maakt hiervoor gebruik van containers. Containers zijn geïsoleerde omgevingen waarin de applicatie met al zijn afhankelijkheden draait.

##  Voordelen van containers

1. **Isolatie en Verplaatsbaarheid:** Omdat containers geïsoleerd zijn, zorgt dit ervoor dat de applicatie op vrijwel elke computer werkt die Docker heeft geïnstalleerd.

2. **Efficiëntie en Lichtgewicht:** Omdat een Docker-container alleen de nodige afhankelijkheden van de applicatie bevat, resulteert dit in hoge efficiëntie en een snel opstartproces.

3. **Schaalbaarheid:** Door de hoge efficiëntie is het mogelijk om snel meerdere containers op te starten als de vraag toeneemt.

## Docker Container Opbouwen

Je computer zal niet zomaar een container draaien; deze moeten eerst op je systeem worden opgebouwd:

* **Images:** Een Docker-image is de basis van je container. Het is een "read-only" bestand waarin alle informatie van je applicatie staat. Images bevatten de applicatiecode, runtime, bibliotheken, afhankelijkheden, enzovoort.
* **Containers:** Containers gebruiken de image om een geïsoleerde en bruikbare applicatieomgeving te creëren.
* **Dockerfile:** Een Dockerfile is een tekstbestand waarin alle instructies staan over hoe de image moet worden opgebouwd.

Met Docker kunnen ontwikkelaars en beheerders eenvoudig applicaties ontwikkelen, testen en implementeren in verschillende omgevingen, zonder zich zorgen te maken over compatibiliteitsproblemen.

 

