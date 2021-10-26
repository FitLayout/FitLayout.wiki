# FitLayout REST API

The REST API is implemented as a part of the [FitLayoutWeb](https://github.com/FitLayout/FitLayoutWeb) project.

## API documentation

**[REST endpoint documentation](https://github.com/FitLayout/FitLayout.github.io/blob/main/restapi/README.md)**
([HTML version](http://fitlayout.github.io/restapi/)) ([openapi.yaml](http://fitlayout.github.io/restapi/openapi.yaml))

## Installation

FitLayoutWeb is a Java microservice that can run on any *microprofile* compliant application server, e.g. Glassfish, Payara or Open Liberty. For compiling the project, use

```bash
git clone https://github.com/FitLayout/FitLayoutWeb.git
cd FitLayoutWeb
mvn clean package
```

The compiled application can be found in `FitLayoutWebService/targer/fitlayout-web.war` and it is ready for deployment on a server.

Additionally, a standalone all-in-one server with an embedded Payara-micro server can be built using

```bash
cd FitLayoutWebService
mvn payara-micro:bundle
```

Then the server can be started:

```bash
java -jar target/fitlayout-web-microbundle.jar
```
Use ``--help`` for additional options. The server configuration can be defined in a *properties* file (see [an example configuration](https://github.com/FitLayout/FitLayoutWeb/blob/main/FitLayoutWebService/src/main/resources/META-INF/microprofile-config-single.properties) here) and used using the `--systemproperties` switch.


## Docker Images

The configured **fitlayout-server** docker image with the rest API is available. It also contains the configured rendering backends. See the [docker-images](https://github.com/FitLayout/docker-images/tree/main/fitlayout-server) repository for related configuration files and example `run.sh` script. The image is also available on [Docker hub](https://hub.docker.com/repository/docker/fitlayout/fitlayout-server).
