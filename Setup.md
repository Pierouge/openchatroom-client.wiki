The following page will determine how to install the OpenChatRoom webapp through a nginx webserver all via docker.                             
**NOTE:** HTTPS configuration has not yet been implemented in the Docker script.
# Install dependencies (basically only Docker)
To start the installation, ensure you have docker installed on your machine. You can do this by typing the following command in your cmd/bash:
```
docker --version
```
If your cmd/bash answers with something like `Docker version <version number>, build <build number>`, you can freely go to the next part of the tutorial. Otherwise, please install [Docker](https://docs.docker.com/engine/install/#installation-procedures-for-supported-platforms) or [Docker Desktop](https://www.docker.com/products/docker-desktop/)
# Install the app
Please start by downloading the `openchatroom-client.tar` archive present in the latest release. (Not yet present, but later)               
Then, open your cmd/bash inside the folder where the archive was saved. In this terminal, type:
```
docker load -i openchatroom-client.tar
```
It should, after a small amount of time, answer with this: `Loaded image: openchatroom-client:latest`. Then, type this final command:
```
docker run --name openchatroom-client -d -p <port>:8080 openchatroom-client
```
Please replace the port by the forwarded port on your machine's network (Port 80 for HTTP and port 443 for HTTPS are the standards if you don't want any trouble typing ports in the URL)                               
And voilà, your web app should now be up and running.