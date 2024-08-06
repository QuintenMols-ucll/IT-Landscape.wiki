# Inleiding tot jouw gekozen CMS
## Wat is Drupal?
Drupal is een open-source CMS waarmee je websites en applicaties kunt bouwen en beheren. Het is geschreven in PHP en maakt gebruik van een MySQL-database.

## Waarom Drupal?
Ik heb gekozen voor Drupal, omdat ik het in een vorig opleidingsonderdeel heb gebruikt en er goede ervaringen mee heb. Het is een krachtige en flexibele CMS dat geschikt is voor allerlei soorten websites.

## Belangrijkste concepten van Drupal
1. Content Types: Verschillende soorten content zoals artikels en pagina's.
1. Modules: Uitbreidingen die extra functionaliteit toevoegen.
1. Themes: Bepalen het uiterlijk van de website.
1. Blocks en Layouts: Herbruikbare content-elementen en paginalay-outs.
1. Users en Rollen: Beheer van gebruikers en hun toegangsrechten.

## Bekende websites met Drupal
* NASA
* Tesla
* Oxford University


# Opstart‐instructies
## Stap 1: Docker installeren
Ga naar de [website van Docker](https://www.docker.com/get-started/) en installeer Docker voor jouw besturingssysteem.

## Stap 2: Aanmaken Docker Compose bestand
1. Maak een nieuwe map aan
1. Maak in de map een bestand aan genaamd 'docker-compose.yml' met daarin volgende code:
![Schermafbeelding 2024-05-23 231159](https://github.com/QuintenMols-ucll/IT-Landscape/assets/113980537/b29c3dae-4b4e-4eb3-951c-8d2ac55c0e3c)
```yaml
version: "3.1"

services:
  drupal:
    image: drupal:9
    ports:
      - 4080:80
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
```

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


# CV pagina
## Stap 1
Navigeer naar "Inhoud"
![Schermafbeelding 2024-05-23 231536](https://github.com/QuintenMols-ucll/IT-Landscape/assets/113980537/2d9947d3-ef7a-4153-a198-ff3383ec44e4)

## Stap 2
Klik op "Inhoud toevoegen"
![Schermafbeelding 2024-05-23 231612](https://github.com/QuintenMols-ucll/IT-Landscape/assets/113980537/aff7dfa4-6ced-412b-bc3e-42d24e45ffab)

## Stap 3
Voeg een eenvoudige pagina toe
![Schermafbeelding 2024-05-23 231635](https://github.com/QuintenMols-ucll/IT-Landscape/assets/113980537/e18bea08-b21c-492a-8afb-74ae92f71127)

## Stap 4
Vul de titel en inhoud in. Vergeet niet op te slagen
![Schermafbeelding 2024-05-23 231728](https://github.com/QuintenMols-ucll/IT-Landscape/assets/113980537/dc1c9934-ac72-4b9e-92d6-9c32fec528d2)

## Eindresultaat:
![Schermafbeelding 2024-05-23 232215](https://github.com/QuintenMols-ucll/IT-Landscape/assets/113980537/8f299b29-fcee-4b08-97ae-31a96619cbe2)