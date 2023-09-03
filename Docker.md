This section describes how build and run Wexflow Docker image.

* Download and unzip the latest version of [wexflow-linux-netcore.zip](https://github.com/aelassas/wexflow/releases/latest):

```bash
unzip wexflow-linux-netcore.zip
```
The folder **./wexflow/** will be created on your current folder.

* Download [Dockerfile and docker-compose.yml](https://github.com/aelassas/wexflow/tree/main/src/docker) files and copy them on your current folder (next to wexflow folder). The folder structure should be like this:
```
|-- ./
|-- ./wexflow/
|-- ./Dockerfile
|-- ./docker-compose.yml
```
* Run the following command on your current folder:
```bash
sudo docker compose up
```

That's it Wexflow will start and the backend will be accessible from: http://localhost:8011/

If you have already deployed Wexflow image and want to upgrade to another version, run the following commands to make sure you get all features updated:
```bash
sudo docker compose build --no-cache
sudo docker compose up
```

If you want to use MongoDB instead of SQLite, follow the instructions in [docker-compose.yml](https://github.com/aelassas/wexflow/blob/main/src/docker/docker-compose.yml) file.