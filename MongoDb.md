# Wat is MongoDb en express?
MongoDb is een NoSQL databasesysteem, een NoSQL/ niet relationele database werkt zonder schema's.
De database slaat gegevens op in json achtige documenten, die documenten worden dan opgeslagen in een BSON(Binary json) formaat.
Mongo wordt vooral veel gebruikt in applicaties voor het opslaan van gebruikergegevens, inhoudsbeheersystemen en nog meer.
Het is vooral heel flexibel om mee te werken en op te slaan.
Je hebt dan ook nog Mongo express, dat is een administratieve gebruikersinterface(GUI) voor uw Mongo database.
Mongo express wordt gebruikt om met de mongo databases te communiceren en die dan te beheren via een interface in een webbrowser.
Je kan er ook gegevens toevoegen, verwijderen, bekijken en nog veel meer.

# opstarten MongoDb en express
1. Om te beginnen maak je een mapje aan waar je in gaat werken, dat kan in je terminal(mkdir "naam") of gewoon in je windows verkenner.
2. het mapje dat je hebt aangemaakt doe je open in je vscode.
3. In je vscode maak je een nieuwe file aan met de naam "docker-compose.yml".
4. nadat je dit hebt gedaan ga je deze code in de file zetten.

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/7ddf0199-f9d3-441e-8033-e2422b75c8bb)
### Services:
 **version:** 3.8 betekent dat die de versie van docker compose 3.8 gebruikt.

**image:** 'mongo:latest' betekent dat je de nieuwste versie gebruikt van mongo image.

**ports:** betekent dat poort 27017 van de container gemapt wordt naar poort 27018 op de host, waardoor de database beschikbaar is op poort 27018 van de host.

**volumes:** betekent dat die gegevens opslaat van de mongodatabase, ook als je containers verwijderd worden of opnieuw worden gestart dan wordt dat naar die map opgeslagen.

### Express:
**image:** is terug hetzelfde, dat je de laatste versie gebruikt van de mongo image.

**Ports:** ook hetzelfde, dat poort 8081 van de container gemapt wordt naar poort 8082 op de host, waardoor de database beschikbaar is op poort 8082 van de host.

**Environment:** Hier worden je gebruikersnaam en wachtwoord ingesteld om in je database te kunnen.

**Volumes:** docker-volume met de naam 'my data' , wordt gebruikt om gegevens op te slaan.


5. Je hebt je code geïmplementeerd nu open je een terminal in je vscode.

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/16a26f1d-f7d2-4f9d-93ac-f11403a0ae7c)

6. In de terminal gaan we docker-compose up typen, die zoekt het docker-compose.yml bestand, leest het bestand uit, bouwt docker images, start containers en nog meer.

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/ff11741d-00e4-4231-841b-8470cfe85994)

7. Nu je alles hebt aangemaakt gaan we naar de docker desktop, naar containers en druk je op 8082:8081.

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/871c9824-e77e-45e1-ae12-584d1da0a559)

8. Dan kom je op een pagina uit waar je je naam en wachtwoord moet geven, daar heb ik staan als naam 'username' en als wachtwoord 'password'.
9. Als je dat hebt gedaan kom je op een pagina uit van Mongo Express.
   Daar zie je alle databases staan en kan je er ook nieuwe toevoegen via create database.

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/6d2b115c-c086-4ec0-8936-709cf2e1b343)


# Gebruik mongodb express

Nu gaan we een nieuwe database creëren, dus geef je je database een naam en druk je op 'create database'.
Dan staat je database tussen de andere databases en druk je op de groene knop 'view' om naar je database te gaan.
Nu ben je op deze pagina.
![image](https://github.com/r0985769/It-Landscape-/assets/161525598/a27a287f-6e80-4ab5-a015-a3ad53631cb7)
Dan druk je nog eens op de groene knop 'view' waar dit naar een andere pagina leidt.
nu je op de pagina bent gaan we een document toevoegen via 'new document'.
Daar ga je iets schrijven zoals dit en druk je op 'save'.
Als je dat hebt gedaan zie je je document van onder staan.
![image](https://github.com/r0985769/It-Landscape-/assets/161525598/77b8b98c-6b4e-4e66-aa58-246f340327da)











