# Inleiding
In deze handleiding leer je hoe je MongoDB kunt gebruiken met Docker. Docker is een programma dat helpt om software makkelijk te installeren en te gebruiken. We gaan MongoDB, een populaire database, opzetten met Docker.
## Waarom MongoDB?
MongoDB is een database die snel en flexibel is. Dit betekent dat je gemakkelijk gegevens kunt opslaan en aanpassen zonder ingewikkelde stappen. Hier zijn een paar redenen waarom MongoDB handig is:
* Flexibel: Je kunt gemakkelijk dingen toevoegen en veranderen.
* Schaalbaar: Het werkt goed, zelfs als je veel gegevens hebt.
* Snel: Het kan snel gegevens lezen en schrijven.
# Stappenplan
## Stap 1: Docker installeren
Ga naar de [website van Docker](https://www.docker.com/get-started/) en installeer Docker voor jouw besturingssysteem.

## Stap 2: Aanmaken Docker Compose bestand
1. Maak een nieuwe map aan
1. Maak in de map een bestand aan genaamd 'docker-compose.yml' met daarin volgende code:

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