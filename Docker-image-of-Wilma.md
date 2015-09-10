## Docker Hub Repositories
Two repository exist at Docker Hub:

- **[epam/wilma](https://hub.docker.com/r/epam/wilma/)** - This image contains basic setup, and need to start Wilma by calling `start_wilma.sh` script.

- **[epam/wilma-with-message-search](https://hub.docker.com/r/epam/wilma-with-message-search/)** - This image contains basic setup of both Wilma and Wilma Message Search applications, and need to start them by calling `start_wilma_and_message_search.sh` script.

You might need to adjust the start scripts (like specify VM memory usage), or change the configuration settings too, but that can be done by you.

The docker images are based on Debian, using OpenJdk 7, default ports, and nothing extra.

**Note:**
To start both applications, the recommended host memory size is >=2G. 

## How to get it from Docker Hub?
Use the following command to get Wilma only:
```
docker pull epam/wilma
```
Use the following command to get Wilma together with Wilma Message Search application:
```
docker pull epam/wilma-with-message-search
```

## How to run Wilma?
After you pulled it from Docker Hub, run the image:
```
docker run -i -t epam/wilma /bin/bash
```
Then you will get the prompt. Call:
```
./start_wilma.sh
```
After displaying the network details of the running image, Wilma will be started. The default UI port is 1234 (so the UI is available: `http://ip-of-the-running-docker-image:1234/index`), the default proxy port is 9092.

## How to run both Wilma and Wilma Message Search?
After you pulled it from Docker Hub, run the image:
```
docker run -i -t epam/wilma-with-message-search /bin/bash
```
Then you will get the prompt. Call:
```
./start_wilma_and_message_search.sh
```
After displaying the network details of the running image, first Wilma Message Search will be started, and after 10 seconds, Wilma will be started too. The default UI port of Wilma is 1234 (so the UI is available: `http://ip-of-the-running-docker-image:1234/index`), the default proxy port is 9092. The default UI port of Wilma Message Search is 9093 (so the UI is available: `http://ip-of-the-running-docker-image:9093/`).

## Additional Information
Wilma is installed in `/data/wilma/`, Wilma Message Search is installed in `/data/wilma-ms/` folders. Nohup.out txt file is in use for both applications during the execution. 

## Crating you own Docker image (note: it is not yet on master, only on docker branch!)
The `Dockerfile` and the start scripts can be found at `config/docker` folder in source repository. So for example, you can recreate the Wilma image by using the following commands:
```
cd config/docker
docker build -t <your-own-repo-name> -f Dockerfile-Wilma .
```
Also, you may create you own setup based on the offered images.
