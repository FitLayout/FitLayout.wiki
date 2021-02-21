# FitLayout/2 - Installation

## Docker Images

For using FitLayout as it is for web page rendering, segmenation and storage, the easiest way is to use the available [docker images](https://github.com/FitLayout/docker-images). For a command-line interface, use the [CLI docker image](https://github.com/FitLayout/docker-images/tree/main/fitlayout-cli).

## Compilation from Source

FitLayout may be compiled using maven. It requires a non-standard rdf4j dependency which is provided in the `lib` folder. The following steps should be sufficient for compiling:

```bash
git clone https://github.com/FitLayout/FitLayout.git
cd FitLayout
cd lib
./install.sh
cd ..
mvn -DskipTests clean package install
```

After this, all the maven artifacts should have been installed and moreover a runnable CLI tool should be available under `fitlayout-tools/target/FitLayout.jar`.

Note that for using the Chromium-based (puppeteer) renderer, the backend must be installed separately (see  [fitlayout-puppeteer](https://github.com/FitLayout/fitlayout-puppeteer)).

## Configuration

For using the RDF storage and the puppeteer renderer, some parametres need to be configured using the Java properties. The CLI tool tries to find these properties in a `config.properties` file located in the current working directory. Alternatively, they may be configured via the java command line (the `-D` option). See the [example configuration file](https://github.com/FitLayout/FitLayout/blob/main/fitlayout-tools/config.properties) for a list of the most important properties.
