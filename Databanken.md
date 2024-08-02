## Inleiding


## Stap 1: Docker installeren
Ga naar de [website van Docker](https://www.docker.com/get-started/) en installeer Docker voor jouw besturingssysteem.

## Stap 2: Aanmaken Docker Compose bestand
1. Maak een nieuwe map aan
1. Maak in de map een bestand aan genaamd 'docker-compose.yml' met daarin volgende code:
![mongodb](https://github.com/QuintenMols-ucll/IT-Landscape/assets/113980537/5a51fe73-069e-499a-9cdc-8b8aa8a4cb8b)

```yaml
    version: "3.1"

    services:
      mongodb:
        image: mongo:latest
        environment:
          MONGO_INITDB_ROOT_USERNAME: mijnGebruiker
          MONGO_INITDB_ROOT_PASSWORD: mijnWachtwoord
        ports:
          - "8080:8080"
        volumes:
          - mongodb_data:/data/db

    volumes:
      mongodb_data:
    ```

## Stap 3: Docker containers opstarten
Voer het volgende commando uit:
`docker-compose up -d`

## Stap 4: Controleer of container draait
Voer het volgende commando uit:
`docker-compose ps`

## Stap 5: Maak verbinding
Voer het volgende commando uit:
`docker exec -it mongodb mongo -u mijnGebruiker -p mijnWachtwoord`