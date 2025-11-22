## Docker Hub
You can run Wexflow using Docker from the official image on Docker Hub:
```bash
docker run -d -p 8000:8000 --name wexflow aelassas/wexflow:latest
```

Then access the Wexflow Admin Panel at: http://localhost:8000
- **Username:** `admin`  
- **Password:** `wexflow2018`

Using compose, here's a sample `docker-compose.yml`:
```yml
services:
  wexflow:
    image: aelassas/wexflow:latest
    container_name: wexflow
    ports:
      - "8000:8000"
    volumes:
      # - ./wexflow-config/Wexflow.xml:/opt/wexflow/Wexflow/Wexflow.xml
      # - ./wexflow-config/Database:/opt/wexflow/Wexflow/Database
      # - ./wexflow-config/appsettings.json:/opt/wexflow/Wexflow.Server/appsettings.json
      # - ./wexflow-config/settings.js:/opt/wexflow/Admin/js/settings.js
    restart: unless-stopped
```

To run the compose:
```bash
docker compose up
```

For full Docker usage and available options, see the [Docker Hub page](https://hub.docker.com/r/aelassas/wexflow).

## Walkthroughs

* [Set up SSL in the Docker image](https://github.com/aelassas/wexflow/blob/main/src/docker/ssl-image.md)
* [Set up SSL with Docker Compose](https://github.com/aelassas/wexflow/blob/main/src/docker/ssl-compose.md)
* [Set up SSL with a gateway or reverse proxy](https://github.com/aelassas/wexflow/blob/main/src/docker/ssl-gateway.md)
* [Run Wexflow inside a Windows container](https://github.com/aelassas/wexflow/blob/main/src/docker/windows.md)
* [Change the default port](https://github.com/aelassas/wexflow/blob/main/src/docker/change-port.md)

## Build and Run Docker Image Locally

This section describes how build and run Wexflow Docker image.

* Download and unzip the latest version of [wexflow-x.x-linux-netcore.zip](https://github.com/aelassas/wexflow/releases/latest):

```bash
unzip wexflow-x.x-linux-netcore.zip
```
The folder **./wexflow/** will be created on your current folder.

* Download [Dockerfile and docker-compose.yml](https://github.com/aelassas/wexflow/tree/main/src/docker) files and copy them on your current folder (next to wexflow folder). The folder structure should be like this:
```
./
├── wexflow/
├── Dockerfile
├── docker-compose.yml
```
* Run the following command on your current folder:
```bash
docker compose up
```

The folder **./wexflow/** will be mounted during the compose at runtime so you can have access to **./wexflow/Wexflow** configuration folder and add custom tasks and their references at runtime, access log files and change the configuration if you want.

That's it Wexflow will start and the backend will be accessible from: http://localhost:8011/

If you've already deployed the Wexflow image and want to upgrade to a newer version, run the following commands to ensure you get all the latest updates:
```bash
docker compose build --no-cache
docker compose up
```

If you want to use MongoDB instead of SQLite, follow the instructions in [docker-compose.yml](https://github.com/aelassas/wexflow/blob/main/src/docker/docker-compose.yml) file.
