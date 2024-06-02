# Basis commando's

## Docker image opstarten

Hoe je een docker "app" opstart zal ik uitleggen aan de hand van een voorbeeld ga naar de volgende github link: https://github.com/UCLL-IT-Landscape/docker-example. Download de zipfile en pak deze folder uit:  
![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/f051f948-0509-4c9d-a433-6fe4ed7d31a9)
Open nu deze folder met je favoriete code editer ik zal het uitleggen via Visual studio code. Je document zou er als het volgt moeten uitzien eenmaal geopend in visual studio code. 

![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/c8787d06-1eb2-4eb4-bca6-9d731ed698e6)

Zoals je al kunt zien is in dit geval al een Dockerfile aangemaakt hier moet je voor dit voorbeeld dus al niet meer op letten (meer uitleg hier later over).
Om het project op te starten zullen we de volgende commando's moeten uitvoeren in de command prompt:
`docker build` en `docker run`.
Maar voor we deze commando's kunnen uitvoeren moet je eerst je naar de juiste directy gaan in je command prompt doe dit door in je bestanden naar de juiste folder te gaan en dan te rechter muisklikken in die folder klik dan op "openen in Terminal" (je kan ook het "cd" commando gebruiken als je weet hoe dit moet).

![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/bbf4c998-5c49-4205-adbc-f1883fd67d7f)

Wanneer dat je juist zit voor dan het volgende docker build commando uit (dit kan even duren):

`docker build -t docker_example .`

Dit comand zal je image nu bouwen het `-t` commando tags de image met de volgende naam in dit geval: `docker_example` is de naam die je de image geeft en de punt `.` op het einde zegt dat het de image moet bouwen met de dockerfile in de file waarin je zich nu bevind.


Nu dat je de Image hebt gebouwd wil je hem natuurlijk ook opstarten dit zullen we doen met het volgende comando:

`docker run -d -p 3000:3000 docker_example`

Het `docker run` commando start de aplicatie, `-d` start de app in detached mode (in de achtergrond). `-p 3000:3000` zecht ons op welke localhost server de computer de app zal runnen dit moet in ons gavel op 3000:3000 zijn aangezien dit zo staat in de dockerfile. `docker_example` is hoe we de app hebben genoemt.

Normaal gezien kan je nu naar [localhost:3000](http://localhost:3000/) te surfen in je browser of je kan ook via docker desktop gaan (als de app goed is opgestart zou je hem nu op het dashboard moeten zien).
![image](https://github.com/FelixDePrins/IT-Landscape/assets/160498736/1607b2cd-c890-46e4-91b2-652acf07eaf5)

Om de container stop te zetten gebruik dan het volgende commando:

``

``

``


