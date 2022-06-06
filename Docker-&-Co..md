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

# Manuals
## Docker
* [Docker самый простой и понятный туториал](https://badcode.ru/docker-tutorial-dlia-novichkov-rassmatrivaiem-docker-tak-iesli-by-on-byl-ighrovoi-pristavkoi)
* [Docker - Всё что нужно знать чтобы начать работать с Docker, все основы в одном уроке](https://www.youtube.com/watch?v=I18TNwZ2Nqg)
* [5 приёмов уменьшения образа Docker](https://innerlife.io/ru/how-to-minimize-your-docker-image-2/)
* [ENTRYPOINT vs CMD: назад к основам](https://habr.com/ru/company/southbridge/blog/329138/)
## Kubernates
* [Кубернетес на ОЧЕНЬ простом языке](https://www.youtube.com/watch?v=q_nj340pkQo&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi)
