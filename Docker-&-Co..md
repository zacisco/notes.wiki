# Install
## Docker
### For Debian ([Source](https://docs.docker.com/engine/install/debian/)):
Add key:

```console
wget -qO - https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

Add repo:

```console
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install:

```console
sudo apt install docker-ce docker-ce-cli containerd.io
```

### Dockerfile documentation
[Link](https://docs.docker.com/engine/reference/builder/)

[Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)

## Compose
### Linux ([Source](https://github.com/docker/compose))
Download Docker Compose binaries from the
[release page](https://github.com/docker/compose/releases) on this repository.

Rename the relevant binary for your OS to `docker-compose` and copy it to `$HOME/.docker/cli-plugins` 

Or copy it into one of these folders for installing it system-wide:

* `/usr/local/lib/docker/cli-plugins` OR `/usr/local/libexec/docker/cli-plugins`
* `/usr/lib/docker/cli-plugins` OR `/usr/libexec/docker/cli-plugins`

(might require to make the downloaded file executable with `chmod +x`)

#### Latest now 2.4.1:

For active user:

```console
DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
```

For all users:

```console
DOCKER_CONFIG=${DOCKER_CONFIG:/usr/local/lib/docker}
```

then:

```console
mkdir -p $DOCKER_CONFIG/cli-plugins
wget -O $DOCKER_CONFIG/cli-plugins/docker-compose https://github.com/docker/compose/releases/download/v2.4.1/docker-compose-$(uname -s | tr '[A-Z]' '[a-z]')-$(uname -m)
chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose
```

## Run on usual user
### Rootless mode (prefered)

### Simple access
execute and relogin: `sudo usermod -aG docker $USER`
***
# Manuals
## Docker
* [Docker самый простой и понятный туториал](https://badcode.ru/docker-tutorial-dlia-novichkov-rassmatrivaiem-docker-tak-iesli-by-on-byl-ighrovoi-pristavkoi)
* [Docker - Всё что нужно знать чтобы начать работать с Docker, все основы в одном уроке](https://www.youtube.com/watch?v=I18TNwZ2Nqg)
* [5 приёмов уменьшения образа Docker](https://innerlife.io/ru/how-to-minimize-your-docker-image-2/)
* [ENTRYPOINT vs CMD: назад к основам](https://habr.com/ru/company/southbridge/blog/329138/)
* [Работа с сетью (Networking) в Docker](https://linux-notes.org/rabota-s-setju-networking-v-docker/)
* Docker (letsCode)
   * [Просто о контейнеризации](https://www.youtube.com/watch?v=Sa7uOGczoHc)
   * [Свои контейнеры и сборка на DockerHub](https://www.youtube.com/watch?v=Lu1ziKbQYIQ)
   * [Docker compose - группы контейнеров](https://www.youtube.com/watch?v=4KbL5lbjK-M)
   * [Docker toolkit: ctop vs lazydocker](https://www.youtube.com/watch?v=KOXHoj4SYAk)
### Dockerfile
#### Exec form
`CMD ["cmd", "param1", "param2"]` or `ENTRYPOINT ["cmd", "param1", "param2"]`
#### Shell form
`CMD cmd param1 param2` or `ENTRYPOINT cmd param1 param2` or `ENTRYPOINT exec cmd param1 param2`
## Kubernates
* [Кубернетес на ОЧЕНЬ простом языке](https://www.youtube.com/watch?v=q_nj340pkQo&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi)
***
# Troubleshooting
## Windows: //./pipe/docker_engine: Access is denied.
```
$env:DOCKER_HOST="tcp://0.0.0.0:2375"
docker ps
```
or
```
$env:DOCKER_HOST="tcp://localhost:2375"
docker ps
```
Since version 17.03.1-ce-win12 (12058) you must check Expose daemon on tcp://localhost:2375 without TLS if you use Docker for Windows and connecting via TCP

or
* [Run Linux and Windows Containers on Windows 10](https://stefanscherer.github.io/run-linux-and-windows-containers-on-windows-10/)
***
# Some dockerfiles
<details>
  <summary>Universal Java Build and Make Container (Gradle)</summary>

```Dockerfile
FROM gradle:jdk17-alpine AS build
#FROM gradle:jdk17 AS build
COPY --chown=gradle:gradle . /home/gradle/src
RUN cd /home/gradle/src && gradle build --no-daemon && echo $(ls -1 /home/gradle/src/build/libs/)
FROM openjdk:17-slim
#FROM openjdk:17-oracle

RUN mkdir /app
COPY --from=build /home/gradle/src/build/libs/*.jar /app/

EXPOSE 8080

#ENTRYPOINT ["java","-Djava.security.egd=file:/dev/./urandom","-jar","/app/*.jar"]
ENTRYPOINT exec java -Djava.security.egd=file:/dev/./urandom -jar /app/*.jar
```
</details>
<details>
  <summary>Universal NodeJS Build and Make Container with NGINX</summary>

```Dockerfile
# Stage 1 - build project
FROM node:18-alpine3.15 as build-deps
WORKDIR /app
#COPY package.json yarn.lock ./
COPY package.json package-lock.json ./
RUN npm install --legacy-peer-deps
COPY . ./
RUN npm run build

# Stage 2 - build server
FROM nginx:1.12-alpine
COPY nginx/fullchain.pem /etc/ssl/certs/fullchain.pem
COPY nginx/privkey.pem /etc/ssl/private/privkey.pem
COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build-deps /app/build/ /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```
</details>