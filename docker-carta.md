
### (optional) Download docker image first 
CARTA docker image is on https://hub.docker.com/r/carta/cartabuild/, use one of the following to download

1. docker pull carta/cartabuild:base_20170105 or 20170603 (for new namespace of casa libs used by latest CARTA) #it is based on ubuntu 14.04+ gcc 4.8.4
2. use docker GUI helper tool, https://github.com/docker/kitematic/releases to search and download docker image.
3. [Recommend] Not download now. When you `docker run` to create a `docker container process` which download its corresponding docker image which is not downloaded yet.

### Prerequisite 1-1: on Linux

1. Install Docker engine on Linux https://docs.docker.com/engine/installation/
2. (optional) You can setup your account belonging to linux group, “docker”, otherwise you need `sudo` to run docker every time. Ref: http://askubuntu.com/questions/477551/how-can-i-use-docker-without-sudo

### Prerequisite 1-2: on Mac

Install Docker for Mac, https://docs.docker.com/docker-for-mac/, check if your Hardware fits its requirement first.

For CARTA Server, that's all.

For CARTA desktop, you need to do the extra following thing.

1. install XQuartz (>=2.7.10 beta2, latest:2.7.11) from https://www.xquartz.org/.
2. Launch XQuartz (for desktop version) and enable "Allow connections from network clients”. More figure guides: https://fredrikaverpil.github.io/2016/07/31/docker-for-mac-and-gui-applications/

### Prerequisite 2: download CARTA source code

1. git clone the code: `git clone https://github.com/CARTAvis/carta.git CARTAvis` (which renames carta ->CARTAvis)

### Prerequisite 3: prepare something if you want to run CARTA Server version

1. put the license in the git project root folder.

### Run dockerized CARTA-1: the common first several steps. Run docker container and build CARTA

1. in root folder, `./carta/scripts/dockerrun.sh` -> Going into docker container, if docker image is not download, it will automatically download
2. in the terminal running this docker container, `~/src/CARTAvis/carta/scripts/dockerbuildcarta.sh 2`, your can change `2` to the number of your computer's cores and this is for `make -jN`.

**The built folder is mounted in your host machine, which means even you close this docker container but not delete this folder. Next time you will not actually build again.**

### Run dockerized CARTA-2: desktop version and see its x11 window of CARTA desktop

In the terminal running dockerized CARTA, `~/src/CARTAvis/carta/scripts/dockerlaunchDesktop.sh`

**(Optional) add your `fit image /casa image/miriad image files` to CARTA Desktop**:
1. put images under this git project folder path. it will map to ~deverloper/src/Cartavis, or
2. you can use "./carta/scripts/dockerrun.sh yourimagefolderpath" to mount it to become the default image folder of CARTA in docker.

### Run dockerized CARTA-2-2: server version

1. `~/src/CARTAvis/carta/scripts/dockerlaunchServer.sh`
2. Outside this terminal (docker), in your host machine, use your browser to open http://localhost:8080, then login your account
3. (optional) If you want to use your fit images, you can mount as like this, “./carta/scripts/dockerrun.sh yourimagefolderpath”

## FAQ & Troubleshooting

1. On Mac, You can not see any x11 window of CARTA desktop.

If you see some error messages like “can not connect to display:0, you may need to check “ifconfig en0” in dockerrun.sh which needs to get your network ip first, and you may need to setup to en1 on old Macs).

2. On Linux, You can not see any x11 window of CARTA desktop.

You may need to change `xhost + -> xhost +local:docker` for `dockerrun.sh`, then try again. This error happens on our trial for Ubuntu 15.04. Additionally, you may need to setup `DISPLAYARG=${ip}":0"`, ip is your local machine's ip (e.g. 196.168.1.123).

### The original and more detailed google document including Python interface part

[How to Use Docker to run Carta desktop, server on Mac, Linux](https://docs.google.com/document/d/1d8meTYMgXQYBryLp5zSsgmEfKseEOsTr3_YUjXFCVgs/edit)
