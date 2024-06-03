# Docker file

In onze voorbeeld zul je waarschijnlijk al gemerkt hebben dat er een dockerfile zit die als je hem opend er normaal zo zal uitzien:
![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/43cb2afa-35c0-4e75-91f2-d0fd1f17c8a9)

Als je een dockerfile moet aan maken voor bevoordeeld een ander project dan moet je gewoon een file aanmaken en die `Dockerfile` noemen in de zelfde map als de package.json file. Een dockerfile is zoals je kunt zien een file waarin alle instructies staan van hoe docker de docker image moet maaken.
Wil je een gedetailleerd uitleg van hoe je zon Dockerfile moet opstellen dan raat ik je aan om deze [video](https://www.youtube.com/watch?v=1ymi24PeF3M) te bekijken hierin word uitgelegd aan de hand van een demo hoe je dit exact moet aanmaken.

Ik zal een korte uitleg geven. In het algemeen bestaat een dockerfile uit instrukties en argumenten elke instructie is een nieuwe laag en deze moeten in de juiste volgorden worden uitgevoerd:

`FROM` is op de eerstelijn de instruktie en `node:14` is het argument, de instruktie die word gegeven is: maak een een basis image van node.js (versie 14).

`WORKDIR` kan je eigenlijke zien als een cd commando in de dockerfile alle opvolgende commando's in de dockerfile zullen zich in de aangewezen directory plaatsvinden in dit geval: `/usr/src/app`.

`COPY` kopieert naar de werkmap of naar de plaats waar `WORKDIR` naar wijst zo word alles in je image gezet de redden dat we eerst `package*.json ./` kopiëren (alle dependenties van je app) is omdat dit het proces versneld 