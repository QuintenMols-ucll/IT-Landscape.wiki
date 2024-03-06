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