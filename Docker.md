# 1. Inleiding

Docker is een computerprogramma dat is ontworpen om het bouwen, delen en uitvoeren van containers te vereenvoudigen. Het wordt gebruikt om softwarepakketten uit te voeren die ‘containers’ worden genoemd. Met Docker kun je een Docker- image maken waarin staat welke software en instellingen moeten worden opgenomen, dan kan je die op de DockerHub zetten zodat iedereen het kan downloaden en gebruiken. Om Docker te gebruiken moet je het eerst downloaden door naar de officiële site te gaan en dan het te installeren. [docker](https://www.docker.com/get-started/)
Docker heeft ook veel voordelen zoals: 
1. Docker-containers beïnvloeden elkaar of de host waarop ze draaien niet.
2. Door de populariteit van Docker zijn er bovendien erg veel kant-en-klare Docker-images beschikbaar en allerlei handige tools om Docker te beheren.


# 2. Installatie docker

Om docker te installeren ga je naar de website van [docker](https://www.docker.com/get-started/) .
Daar kies je de download die geschikt is voor uw pc en dan druk je op downloaden.
eens het gedownload is moet je een account aanmaken om te kunnen starten, dit mag je zelf kiezen welke gebruikersnaam/mail en wachtwoord.
Erna ga je naar de terminal en typ je het commando 'docker -v' in daar ga je zien dat docker is gedwonload en welke versie je hebt, als er een error is dan heb je docker nog niet gedownload.

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/e4fdc67e-3f57-409c-918a-1872c77c8173)


# 3. Docker commands

1. docker build: maakt een image aan van een dockerfile.
2. docker pull:  haalt een image van Docker Hub naar je systeem.
3. docker run: Start een nieuwe container op basis van een image.
4. docker ps: Toont een lijst van draaiende containers.
5. docker stop: Stopt een draaiende container.
6. docker rm: Verwijdert een container.
7. docker images: Toont een lijst van gedownloade images.
8. docker rmi: Verwijdert een image.

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/2eae0d29-d6eb-413f-9cfc-9bc5dcc84c79)

Hier zie je dat er een lijst van draaiende containers wordt getoond en dan zie je ook dat die daarboven aan het draaien is.


![image](https://github.com/r0985769/It-Landscape-/assets/161525598/2c38e045-a6da-4207-a032-9a9a9f20c4aa)

Bij deze foto zie je dat ik 'docker stop [id van container] ' heb getypt en dan stopt de container ook met draaien.


# 4. Dockerfile

Een Dockerfile is een tekstdocument dat wordt gebruikt om een containerimage te maken. Het bevat instructies voor de image-builder over de commando’s die moeten worden uitgevoerd, bestanden die moeten worden gekopieerd, het opstartcommando en nog andere.
Hier zijn enkele instructies die je kunt gebruiken in een Dockerfile:

ADD: Voeg lokale of externe bestanden en mappen toe aan de image.

CMD: Specificeer standaardcommando’s.

COPY: Kopieer bestanden en mappen.

ENTRYPOINT: Specificeer het standaard uitvoerbare bestand.

ENV: Stel omgevingsvariabelen in.

EXPOSE: Beschrijf op welke poorten je applicatie luistert.

FROM: Creëer een nieuwe buildfase op basis van een basisimage.

LABEL: Voeg metadata toe aan een image.

RUN: Voer buildcommando’s uit.

VOLUME: Maak volumekoppelingen.

WORKDIR: Wijzig de werkdirectory.

hier een voorbeeld van een dockerfile:

<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/f5b50fac-2550-42db-b7d7-c9dcf8f0f301)

</details>


# 5. Docker compose

Compose is een tool voor het definiëren en uitvoeren van Docker-applicaties met meerdere containers. Met Compose gebruikt u een YAML-bestand om de services van uw applicatie te configureren. Vervolgens maakt en start u met één enkele opdracht alle services vanuit uw configuratie.
Stel dat u bijvoorbeeld een project bouwt met NodeJS en MongoDB samen. U kunt één image maken waarmee beide containers als een service worden gestart. U hoeft ze niet afzonderlijk te starten. Het opstelbestand is een YML-bestand dat services, netwerken en volumes voor een Docker-container definieert. 

Hier is een voorbeeld van een docker-compose file.

<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/f6e9c555-b020-4d37-b0dc-61222a61b3ef)

</details>



