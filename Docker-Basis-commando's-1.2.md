# Basis commando's

## Docker image opstarten

Hier leg ik uit hoe je een Docker-app opstart aan de hand van een voorbeeld. Ga naar de volgende GitHub-link: [UCLL-IT-Landscape/docker-example](https://github.com/UCLL-IT-Landscape/docker-example). Download de zipfile en pak deze uit:
  
![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/f051f948-0509-4c9d-a433-6fe4ed7d31a9)
Open nu deze folder met je favoriete code-editor. Ik zal het uitleggen via Visual Studio Code. Je document zou er als volgt uit moeten zien eenmaal geopend in Visual Studio Code:

![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/c8787d06-1eb2-4eb4-bca6-9d731ed698e6)

Zoals je kunt zien, is in dit geval al een Dockerfile aangemaakt. Hier hoef je voor dit voorbeeld dus niet meer op te letten (meer uitleg hierover later).

Om het project op te starten, moeten we de volgende commando's uitvoeren in de command prompt: docker build en docker run. Maar voordat we deze commando's kunnen uitvoeren, moet je eerst naar de juiste directory gaan in je command prompt. Doe dit door in je bestanden naar de juiste folder te gaan en dan met de rechtermuisknop in die folder te klikken en "Openen in Terminal" te selecteren (je kunt ook het "cd"-commando gebruiken als je weet hoe dit moet).

![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/bbf4c998-5c49-4205-adbc-f1883fd67d7f)

Wanneer je in de juiste directory bent, voer dan het volgende docker build-commando uit (dit kan even duren):

`docker build -t docker_example .`

Dit commando bouwt je image. Het -t-commando tagt de image met de naam docker_example, en de punt . aan het einde geeft aan dat het de image moet bouwen met de Dockerfile in de huidige directory.

Nu je de image hebt gebouwd, wil je deze ook opstarten. Dit doen we met het volgende commando:

`docker run -d -p 3000:3000 docker_example`

Het docker run-commando start de applicatie. -d start de app in detached mode (op de achtergrond). -p 3000:3000 geeft aan op welke localhost-poort de computer de app zal draaien. In ons geval moet dit 3000:3000 zijn, zoals aangegeven in de Dockerfile. docker_example is de naam die we aan de app hebben gegeven.

Nu zou je naar [localhost:3000](http://localhost:3000/) moeten kunnen surfen in je browser. Je kunt ook via Docker Desktop gaan; als de app goed is opgestart, zou je deze nu op het dashboard moeten zien.
![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/1607b2cd-c890-46e4-91b2-652acf07eaf5)

Om de container stop te zetten gebruik dan het volgende commando:

`docker stop <container-id>`

Om de container-id te vinden gebruik je dit commando:

`docker ps`

Om de container te verwijderen, gebruik je het volgende commando:

`docker rm <container-id>` , Gebruik `docker rm -f <container-id>` om de container te stoppen en te verwijderen tegelijk.

Als je de app aanpast, moet je het docker build en docker run commando opnieuw uitvoeren en de oude container verwijderen, aangezien je niet twee applicaties op dezelfde localhost kunt draaien. dit is natuurlijk een heel gedoe daarom zal ik nu uitleggen hoe dit anders kan.

## Deelen van image

Ga naar [Docker Hub](https://hub.docker.com/) en maak een account aan. 1 maal je dit hebt gedaan klik dan op de creat repository knop:

![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/3dbd2377-cdb0-4d25-874c-3b40e7a8e2c0)

noem je repository bv docker_example en zorg dat Visibility op public staat en klik op create.

![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/f95839db-548c-4b81-b558-0e905fe8d318)

Voor je het kunt `push` commando kunt uitvoeren moet je eerst je repetitor tagen met het volgende commando uitvoeren:

`docker tag docker_example <jouw-dockerhub-username>/docker_example`

Nu kan je het push commando uitvoeren:

`docker push <jouw-dockerhub-username>/docker_example`

Om je aplicatie nu te bekijken zullen we [docker playground](https://labs.play-with-docker.com/). Gebruiken klik op +ADD NEW INSTANCE en voer het volgende start commando in de command prompt van docker playground:

`docker run -dp 3000:3000 <jouw- dockerhub-username>/docker_example`

![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/9afe21ca-11f9-459a-a3d9-5303de01f42c)

Als alles goed gaat dan komt er een knop "3000" te staan klik hier op om je app te zien.
