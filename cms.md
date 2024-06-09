# 1. Inleiding
CMS (Content Management Systems) is een software waarmee je een website kunt maken en beheren, die toegankelijk is voor iedereen.
Je kan onder andere foto's, tekst, pagina's en nog meer toevoegen op je website. Iedereen kan via CMS een website maken, niet alleen developers.
Er zijn verschillende CMS-systemen die je kunt gebruiken, maar de populairste zijn: Wordpress, Drupal en Joomla. Het populairste dat gebruikt wordt is Wordpress. Hier zie je een grafiek waar dat Wordpress het meeste gebruikt wordt.

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/d24ef96e-c2c3-4748-94de-93342e678c32)

Ik heb dan gekozen voor Wordpress omdat ik daar gemakkelijk iets over vond op het internet en het niet zo moeilijk is om mee te starten. Ook is het makkelijk om te gebruiken, Het zijn maar knoppen waar je op moet drukken om iets aan te passen of iets toe te voegen aan je website in plaats van een hele code te schrijven.


# 2. set-up
Voor met wordpress een website te maken met een docker-compose moeten we eerst een paar dingen aanmaken.

2.1 Om te beginnen openen we de docker desktop app door te drukken op dit icoontje op je laptop.
![image](https://github.com/r0985769/It-Landscape-/assets/161525598/93b95a78-ae42-4bf8-ab66-24f92b425f24)

2.2 Daarna openen we visual studio code en maken we een mapje aan voor een docker-compose file, 
ik heb de folder de naam 'WordPress' gegeven maar dit kan je zelf kiezen.

2.3 Nu je een folder hebt aangemaakt gaan we een docker-compose file aanmaken met de naam 'docker-compose.yaml'.

2.4 We hebben nu een folder en een docker-compose file, nu gaan we alles installeren via de file. Deze code moet je kopiëren, zie foto.

<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/f6e9c555-b020-4d37-b0dc-61222a61b3ef)

</details>


Services:
version: 3.8 betekent dat die de versie van docker compose 3.8 gebruikt.

image: 'mongo:latest' betekent dat je de nieuwste versie gebruikt van mongo image.

ports: betekent dat poort 27017 van de container gemapt wordt naar poort 27018 op de host, waardoor de database beschikbaar is op poort 27018 van de host.

volumes: betekent dat die gegevens opslaat van de mongodatabase, ook als je containers verwijderd worden of opnieuw worden gestart dan wordt dat naar die map opgeslagen.

Express:
image: is terug hetzelfde, dat je de laatste versie gebruikt van de mongo image.

Ports: ook hetzelfde, dat poort 8081 van de container gemapt wordt naar poort 8082 op de host, waardoor de database beschikbaar is op poort 8082 van de host.

Environment: Hier worden je gebruikersnaam en wachtwoord ingesteld om in je database te kunnen.

Volumes: docker-volume met de naam 'my data' , wordt gebruikt om gegevens op te slaan.





2.5 Na dat we de code hebben gekopiëerd, gaan we de terminal openen via terminal bovenaan en dan new terminal.

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/424b0021-f3bd-4812-9594-685f2d6d291a)

2.6 Als de terminal is geopend gaan we de command 'docker-compose up -d' in typen en daarna op enter drukken.
Nu worden alle files gedownload wat we nodig hebben voor de website op te zetten.

2.7 nu ga je terug naar de app van docker en bij containers zie je je container van Wordpress staan.
Nu kan je bij actions op de play button drukken om de container aan te zetten.

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/b9836afc-b00e-4fd0-8582-dd72ac865909)

2.8 Daarna gaan we naar localhost:8000 of druk je op de port van Wordpress in je container. 

2.9 Als je dat hebt gedaan kom je op een inlog uit en die hebben we ingesteld bij stap 2.4, daar moet je dan gewoon je wachtwoord en naam in geven en dan kom je op de site van WordPress uit.


#  3. Gebruik WordPress

Ik heb een cv gemaakt met wordpress en dat ziet er zo uit:

<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/1f11bddc-f9a5-4a5c-ab55-ede0b66e40f4)

</details>


<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/7422abdd-0e52-403f-af0a-548728c66901)

</details>


<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/fe9bc75a-4a41-4cfb-94a9-efbfb082cb40)

</details>



<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/f4f7076c-c1a8-48a5-ba81-9202cf43c9dc)

</details>


<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/bf34dcee-db64-4eb1-bb54-e375336859e1)

</details>

Nu ga ik alles uitleggen hoe ik dit heb gedaan.
Ik heb mijn site gemaakt via een theme, als je hetzelfde wilt doen als mij druk je eerst op de 'W' van wordpress bovenaan in de balk.

<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/c3c0dfce-e026-4355-b4ff-551d2a86e167)

</details>

Nu kom je op een startpagina van wordpress en ga je aan de linkerkant in de navigatie drukken op 'weergave' en daarna op thema's.

<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/a3923d6f-ee28-4276-abf5-759c5485451b)

</details>
 
Nu je dit hebt gedaan kom je op een pagina vol thema's uit en kan je nieuwe thema's toevoegen en druk je erop.
Je kan dan een thema kiezen en druk je op installeren als je over de thema hovert.
Als je je thema hebt geïnstalleerd druk je op activeren en is je thema geactiveerd voor je website.

<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/8b4092c9-f140-477e-b648-2ec032b5a095)

</details>

Ik ga nu naar mijn website gaan via de navigatiebalk van boven en hover je over je naam naast de 'w' en druk je op 'website bezoeken'.
Als je dat hebt gedaan druk je op 'website bewerken' dat naast je naam staat.
Hier kan je je site bewerken hoe jij dit zelf wilt, door op het plusje te duwen in het blauw zie je verschillende elementen om je site te kunnen bewerken. nu ga ik elk element 1 voor 1 uitleggen.

Dit zijn alle tekst elementen die je kan gebruiken voor je site voor je tekst te veranderen naar een tabel bv of een lijst en nog veel meer andere dingen. Dan heb je de sectie 'media'.
daar kan je afbeeldigen, video's, audio's en nog meer toevoegen.
Dan heb je 'ontwerp'. 
Bij deze sectie kan je knoppen maken zodat je op die knop kan duwen, kolommen, rijen en nog meer.
Je hebt ook nog 'widgets' waar je dan een kalender kan toevoegen, een zoekbalk en andere dingen.
Bij de sectie 'Thema' kan je je navigatie maken hoe je wilt met navigatie knoppen enz..

<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/78cf55b6-fa1f-4382-9ccc-7b0a7166dff1)

</details>


<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/410f2a73-2802-44b2-b454-7075730650c1)

</details>


<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/61d2d435-e35d-4808-930b-e9b64bab8b3e)

</details>



<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/896d98a0-0dc4-4f45-ba8d-1f3dd1936240)

</details>



<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/97fa9bc8-6a4b-45d5-a69a-bdf00c3ccd57)

</details>

Als je je navigatie een kleurtje wilt geven moet je op je navigatieblok drukken en op 'bewerken' duwen, dan kom je op een pagina terecht met alleen je navigatie en druk je bovenaan op een zwart-wit bolletje.
Het bolletje is voor je kleuren aan te passen naar welke kleur je wilt.
Ook kan je je lettertypes veranderen en er zelf toevoegen via google fonts.
De lettertypes kan je zelf downloaden door op deze knop te duwen en dan komt er een scherm tevoorschijn waar je dan op 'lettertypes installeren' moet duwen.

<details>

<summary>foto</summary>

![image](https://github.com/r0985769/It-Landscape-/assets/161525598/32354bd5-3bfc-40d9-981b-eb8d3b912cde)

</details>
