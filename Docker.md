# Wat is Docker

Docker is een opensource platform dat als doel heeft om te vermijden dat applicaties op 1 computer wel werkt maar niet op een andere.
Docker Gebruikt hiervoor containers (containers zijn een geïsoleerd ruimte waarin de applicatie met al zijn dependenties zit).

Voordelen van containers: 
1. Isolatie/ Verplaatsbaar:   Het Feit dat de container geïsoleerd zijn zorgt er voor dat de applicatie op ongeveer elke computer zal werken die Docker heeft geïnstalleerd. 

2. Efficiënt/ Licht gewicht: Aangezien in de Docker container alleen de nodige dependenties van de applicaties zal zorgt dit voor een Hooge efficiëntie en een snelle opstart proces.

3. Schaalbaar: Door de grootte efficiëntie is het mogelijke om snel meerdere containers op te starten als hier meer vraag naar komt.

## Docker Container Opbouwen

Je computer zal niet zo maar aan een container kommen deze moeten eerst op jou systeem moeten worden opgebouwd:

* Images: Een Docker image is de basis van je container het is een "Read only" file waarin al de informatie van van je applicatie,  Images bevatten de applicatiecode, runtime, bibliotheken, afhankelijkheden, ... 
* Containers: De containers zal de image "aflezen" en er een geïsoleerde gebruik bare applicatie van maken  
* Dockerfile: De Dockerfile is een tekst bestand op je waarin al informatie staat van hoe de image moet opgebouwd worden.

 

