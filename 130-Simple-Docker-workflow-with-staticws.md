## Simple Docker workflow on Docker (play-with-docker)
A simple workflow is build-(share)-run

### Sources for staticws
The needed sources are on github.

Clone staticws repo or download a zip file
```
git clone https://github.com/Sim007/staticws.git
```
Goto the source directory
```
cd staticws/
```
### build the container image
```
docker image build -t mystaticws:2022 .
```
### buildx the container image (alternative with buildx)
```
docker buildx build -t mystaticws:2022 .
```
### run container
```
docker container run --name mystaticws -d -p 4200:80 mystaticws:2022
```
It is very easy to run another container, try:

```
docker container run --name mystaticws1 -d -p 4201:80 mystaticws:2022
```
### show result in Play with Docker
```
open port (button) 4200 or 4201
```
### show result in browser (Docker Desktop)
```
open browser
localhost:4200
localhost:4201
```