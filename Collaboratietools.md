# Inleiding tot Docker
Docker is een platform voor het bouwen, verzenden en uitvoeren van applicaties in gestandaardiseerde containers. Deze containers bevatten alle benodigde code, afhankelijkheden en configuratie om de applicatie uit te voeren, waardoor deze gemakkelijk kan worden verplaatst tussen verschillende omgevingen.

Belangrijke Docker-concepten zijn onder meer:

* Containers: Geïsoleerde uitvoerbare eenheden die applicaties en hun afhankelijkheden bevatten.
* Images: Sjablonen waarop containers zijn gebaseerd, bevattende bestanden en configuratie.
* Dockerfile: Textbestanden met stappen voor het maken van Docker-images.
* Docker Hub: Cloudservice voor het delen en opslaan van Docker-images.

Docker wordt gebruikt vanwege zijn portabiliteit, isolatie, schaalbaarheid en snelle implementatiemogelijkheden, waardoor ontwikkelaars applicaties snel kunnen bouwen, testen en implementeren.


# Installatie‐instructies
Hier zijn stapsgewijze instructies voor het installeren van Docker op verschillende besturingssystemen:

### Windows:

1. Ga naar de officiële Docker-website en download de Docker Desktop installer voor Windows.
1. Voer het installatieprogramma uit en volg de instructies op het scherm.
1. Na de installatie wordt Docker Desktop automatisch gestart en kun je beginnen met het gebruik van Docker.

### macOS:

1. Ga naar de officiële Docker-website en download de Docker Desktop installer voor macOS.
1. Dubbelklik op het .dmg-bestand om het installatieproces te starten.
1. Sleep het Docker-pictogram naar de toepassingenmap om het te installeren.
1. Start Docker Desktop vanuit de toepassingenmap. Mogelijk moet je systeemwachtwoord invoeren tijdens het starten.
1. Docker Desktop wordt gestart.

### Linux:

1. Update pakketlijsten: `sudo apt update`
1. Installeer vereiste pakketten: `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
1. Voeg Docker APT-repository toe: `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`
1. Installeer Docker Engine:`sudo apt update`
`sudo apt install docker-ce`


Als u problemen ondervindt bij het installeren van Docker, kan u terecht bij de volgende links voor hulp:
* [Simplilearn](https://www.simplilearn.com/tutorials/docker-tutorial/how-to-install-docker-on-ubuntu)    
* [DigitalOcean](https://www.digitalocean.com/community/tutorial-collections/how-to-install-and-use-docker)


# Basiscommando's
Hier zijn enkele basiscommando's voor Docker, samen met een korte uitleg:

### docker run: 
Dit commando wordt gebruikt om een nieuwe container te maken en uit te voeren op basis van een Docker-image. Het neemt als argumenten het naam van de image en eventuele extra configuratieopties.

Voorbeeld:

`docker run <image_naam>`


### docker build: 
Met dit commando kun je een Docker-image bouwen vanuit een Dockerfile. Het zoekt naar een Dockerfile in de huidige directory en gebruikt deze om een image te bouwen.

Voorbeeld:


`docker build -t <image_naam>`


### docker ps: 
Dit commando geeft een lijst weer van actieve containers op het systeem. Het toont informatie zoals de container-ID, naam, status, enzovoort.

Voorbeeld:

`docker ps`


### docker images: 
Hiermee kun je een lijst bekijken van alle Docker-images die zijn gedownload of lokaal zijn gebouwd op het systeem.

Voorbeeld:

`docker images`


# Dockerfile
Een Dockerfile is een tekstbestand waarin de instructies worden gespecificeerd voor het bouwen van een Docker-image. Het bevat een reeks opdrachten waarmee je de configuratie van het besturingssysteem, de installatie van software en andere vereisten kunt definiëren die nodig zijn voor het uitvoeren van je applicatie binnen een Docker-container.

Voorbeeld Dockerfile:

```yaml
FROM node:20-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "./src/index.js"]
```


# Docker Compose
Docker Compose is een tool waarmee je meerdere Docker-containers kunt definiëren, configureren en beheren als één enkele applicatie. Het maakt gebruik van een YAML-configuratiebestand genaamd docker-compose.yml om de services, netwerken en volumes voor je applicatie te specificeren. Met Docker Compose kun je eenvoudig complexe applicatieomgevingen opzetten en beheren met meerdere onderling afhankelijke services.

Voorbeeld Docker Compose:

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