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

2.2 Daarna openen we visual studio code en maken we een mapje aan voor een docker-compose file, ik heb de folder de naam 'WordPress' gegeven maar dit kan je zelf kiezen.
2.3 Nu je een folder hebt aangemaakt gaan we een docker-compose file aanmaken met de naam 'docker-compose.yaml'.

2.4 We hebben nu een folder en een docker-compose file, nu gaan we alles installeren via de file. Deze code moet je kopiëren.

<details>
<summary>foto</summary>
`version: '3.9'`
`services:`
  `# database`
  `db:`
    `image: mysql:latest`
    `volumes:`
      `- db_data_volume:/var/lib/mysql`
    `restart: always`
    `environment:`
      `MYSQL_ROOT_PASSWORD: password`
      `MYSQL_DATABASE: wordpress`
      `MYSQL_USER: wordpress`
      `MYSQL_PASSWORD: wordpress`
    `networks:`
      `- dockerwp`
  `# phpadmin`
  `phpmyadmin:`
    `depends_on:`
      `- db`
    `image: phpmyadmin`
    `restart: always`
    `ports:`
      `- "8080:80"`
    `environment:`
      `PMA_HOST: db`
      `MYSQL_ROOT_PASSWORD: password`
    `networks:`
      `- dockerwp`
  `# wordpress`
  `wordpress:`
    `depends_on:`
      `- db`
    `image: wordpress:latest`
    `volumes:`
      `- wordpress_data_volume:/var/www/html`
      `- ./src:/var/www/html`
    `ports:`
      `- "8000:80"`
    `restart: always`
    `environment:`
      `WORDPRESS_DB_HOST: db`
      `WORDPRESS_DB_USER: wordpress`
      `WORDPRESS_DB_PASSWORD: wordpress`
      `WORDPRESS_DB_NAME: wordpress`
    `networks:`
      `- dockerwp`
`networks:`
  `dockerwp:`
`volumes:`
  `db_data_volume: {}`
  `wordpress_data_volume: {}`


</details>


 