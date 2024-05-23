## Stap 1: Docker installeren
Ga naar de [website van Docker](https://www.docker.com/get-started/) en installeer Docker voor jouw besturingssysteem.

## Stap 2: Aanmaken Docker Compose bestand
1. Maak een nieuwe map aan
1. Maak in de map een bestand aan genaamd 'docker-compose.yml' met daarin volgende code:
![Schermafbeelding 2024-05-23 231159](https://github.com/QuintenMols-ucll/IT-Landscape/assets/113980537/b29c3dae-4b4e-4eb3-951c-8d2ac55c0e3c)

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