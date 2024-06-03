# Docker Compose

### Wat is Docker Compose?

Docker Compose is een hulpmiddel dat helpt bij het beheren van applicaties die meerdere containers gebruiken. Door gebruik te maken van een YAML-bestand waarin alle logica staat van hoe de containers moeten worden opgestart, is het mogelijk om alle containers met één commando op te starten of stop te zetten. Dit maakt het beheer van multi-container applicaties veel eenvoudiger en efficiënter dan het handmatig opstarten van elke container afzonderlijk. Hierboven op maakt dit het ook veel gemakkelijker voor anderen om mee te werken aan de applicatie zij moeten dan niet de logica kennen van hoe al de containers in elkaar zitten.

### Docker Compose beginen

Het Zal niet meer nodig te zijn om Docker Compose nog te downloaden aangezien je docker desktop al hebt heb je docker compose. Als je docker desktop nog niet hebt [download](https://github.com/FelixDePrins/IT-Landscape/wiki/Docker--Installeren-1.1) het dan.

Opnieuw zal ik dit uitleggen aan de hand van een voorbeeld: [download](https://github.com/UCLL-IT-Landscape/docker-compose-example) de zipfile en pak de zipfile uit. open deze folder in Visual Studio code. Normaal gezien zou je nu een deze fills moeten zien:

![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/ef927c15-4ec9-4c57-926b-9dd9c1071d62)

Op de Afbeelding kan je zien dat ik de Docker Compose file heb aangeduid en nog 2 andere files namelijk "start.sh" en "stop.sh" in de start.sh file staat welk commando je moet in voeren in je comand prompt (zorg dat je in de juiste directory zit) :

`docker compose up --build`

In stop.sh file staat hoe je de docker compose stopt:

`docker compose down`

Als je het eerste comando goed uitvoerd dan zal je het volgende zien op docker desktop:
![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/a3ae9de4-b411-4b26-a92b-d5891724c6c9)

Wanneer je hier op verder klikt zal je al de containers van deze compose zien.

### docker compose file

Dit is onze docker compose file:

![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/297fcbd5-9b86-4ff2-bd67-068bc180c7e9)

Als je wilt weten hou je zon docker compose file moet opbouwen kijk dan deze [video](https://www.youtube.com/watch?v=SXwC9fSwct8&t=16m:13s)




