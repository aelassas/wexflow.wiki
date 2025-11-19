## Docker Hub
You can run Wexflow using Docker from the official image on Docker Hub:
```bash
docker run -d -p 8000:8000 --name wexflow aelassas/wexflow:latest
```

Then access the Wexflow Admin Panel at: http://localhost:8000
- **Username:** `admin`  
- **Password:** `wexflow2018`

### Walkthroughs

* [Set up SSL in the Docker image](https://github.com/aelassas/wexflow/blob/main/src/docker/ssl-image.md)
* [Set up SSL with Docker Compose](https://github.com/aelassas/wexflow/blob/main/src/docker/ssl-compose.md)
* [Set up SSL with a gateway or reverse proxy](https://github.com/aelassas/wexflow/blob/main/src/docker/ssl-gateway.md)
* [Run Wexflow inside a Docker container](https://github.com/aelassas/wexflow/blob/main/src/docker/windows.md)

For full Docker usage and available options, see the [Docker Hub page](https://hub.docker.com/r/aelassas/wexflow).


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
