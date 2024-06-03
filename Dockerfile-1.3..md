# Dockerfile
In ons voorbeeld heb je waarschijnlijk al gemerkt dat er een Dockerfile aanwezig is. Als je deze opent, ziet deze er normaal gesproken zo uit:

![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/43cb2afa-35c0-4e75-91f2-d0fd1f17c8a9)

Als je een Dockerfile moet aanmaken voor bijvoorbeeld een ander project, maak je eenvoudigweg een bestand aan en noem dit Dockerfile in dezelfde map als de package.json file. Een Dockerfile bevat instructies over hoe Docker de Docker image moet maken.

Wil je een gedetailleerde uitleg over hoe je een Dockerfile moet opstellen? Dan raad ik je aan om deze [video](https://www.youtube.com/watch?v=1ymi24PeF3M) te bekijken. Hierin wordt aan de hand van een demo uitgelegd hoe je dit precies moet doen.

Ik zal een korte uitleg geven. Over het algemeen bestaat een Dockerfile uit instructies en argumenten. Elke instructie vormt een nieuwe laag, en deze moeten in de juiste volgorde worden uitgevoerd:

* `FROM `is de eerste instructie. node:14 is het argument. Deze instructie maakt een basis image van Node.js (versie 14).

* `WORKDIR `werkt als het `cd`-commando in een Dockerfile. Alle volgende commando's in de Dockerfile zullen in de aangegeven directory plaatsvinden, in dit geval: `/usr/src/app`.

* `COPY `kopieert bestanden naar de werkmap of naar de locatie waar `WORKDIR` naar verwijst. Zo wordt alles in je image geplaatst.

* `RUN npm install` zal alle afhankelijkheden downloaden. De reden dat we dit doen voordat we de rest van de applicatiecode kopiëren (`COPY . .`) samen met de package*.json-bestanden, is omdat dit het proces versnelt.

* `EXPOSE 3000` opent poort 3000 waarop de applicatie zal draaien, in ons geval localhost:3000.

* Ten slotte, `CMD ["node", "src/server.js"]`. `CMD `geeft aan wanneer de applicatie moet starten, in dit geval wanneer de container wordt opgestart.

Naast deze instructies zijn er nog veel meer. Als je deze wilt ontdekken, gebruik dan deze [link](https://docs.docker.com/reference/dockerfile/).