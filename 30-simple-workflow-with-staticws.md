## Simple Docker workflow on Docker (play-with-docker)
A simple workflow is build-share-run

### Sources for staticws
The needed sources are on github.

Clone staticws repo or copy the zip
```
git clone https://github.com/Sim007/staticws.git
```
Goto the source directory

### build the container image
```
docker image build -t mystaticws .
```
### run container
### build the container image
```
docker container run --name mystaticws -d -p4200:80 mystaticws
```
