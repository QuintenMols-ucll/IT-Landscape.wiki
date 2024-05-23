## Stap 1: Docker installeren
Ga naar de [website van Docker](https://www.docker.com/get-started/) en installeer Docker voor jouw besturingssysteem.

## Stap 2: Aanmaken Docker Compose bestand
1. Maak een nieuwe map aan
1. Maak in de map een bestand aan genaamd 'docker-compose.yml' met daarin volgende code:
`version: '3.1'

services:
  drupal:
    image: drupal:9
    ports:
      - 8080:80
    environment:
      DRUPAL_DB_HOST: db
      DRUPAL_DB_NAME: drupal
      DRUPAL_DB_USER: drupal
      DRUPAL_DB_PASSWORD: drupal
    volumes:
      - drupal-data:/var/www/html
    depends_on:
      - db

  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: example
      MYSQL_DATABASE: drupal
      MYSQL_USER: drupal
      MYSQL_PASSWORD: drupal
    volumes:
      - db-data:/var/lib/mysql

volumes:
  drupal-data:
  db-data:
`

## Stap 3: Docker containers opstarten
Voer het volgende commando uit:
`docker-compose up -d`

## Stap 4: Installatie Drupal
1. Open [http://localhost:8080](http://localhost:8080)
1. Kies je taal.
1. Selecteer "Standard" installatie.
1. Database naam: drupal
1. Gebruikersnaam: drupal
1. Wachtwoord: drupal
1. Database host: db
1. Vul je website informatie in

Als je problemen ondervindt, kan je terecht bij de volgende sites: [Docker](https://docs.docker.com/) en [Drupal](https://www.drupal.org/documentation)