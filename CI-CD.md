## Voorbereidingen
* Installeer [Docker Desktop](https://docs.docker.com/get-docker/)
* Installeer [Git client](https://git-scm.com/downloads)
* Installeer [Visual Studio Code](https://code.visualstudio.com/)

## Maak een docker image
1. Clone de Github repository met volgend commando
`git clone https://github.com/docker/getting-started-app.git`
1. Ga naar de getting-started-app directory
`cd getting-started-app`
1. Maak een leeg bestand aan genaamd Dockerfile
`touch Dockerfile`
1. Open een IDE en zet er de volgende code in
`# syntax=docker/dockerfile:1 FROM node:18-alpine 
WORKDIR /app 
COPY . . 
RUN yarn install --production 
CMD ["node", "src/index.js"]
EXPOSE 3000`
1. Bouw de Docker image
`docker build -t getting-started .`
1. Start de container op
`docker run -dp 127.0.0.1:3000:3000 getting-started`
1. De applicatie is opgestart. Bekijk het via [http://localhost:3000](http://localhost:3000)