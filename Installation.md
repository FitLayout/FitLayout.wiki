# FitLayout/2 - Installation

## Docker Images

For using FitLayout as it is for web page rendering, segmenation and storage, the easiest way is to use the available [docker images](https://github.com/FitLayout/docker-images). For a command-line interface, use the [CLI docker image](https://github.com/FitLayout/docker-images/tree/main/fitlayout-cli).

## Maven Artifacts

When using FitLayout in your Java applications, the easiest way is to include the the artifacts available on Maven Cental in your project. For including all artifacts, simply add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>cz.vutbr.fit.layout</groupId>
    <artifactId>fitlayout-all</artifactId>
    <version>${fitlayout.version}</version>
    <type>pom</type>
</dependency>
```

Alternatively, the [individual maven artifacts](https://search.maven.org/search?q=g:cz.vutbr.fit.layout) may be added separately.


## Building from Source

FitLayout may be compiled using maven:

```bash
git clone https://github.com/FitLayout/FitLayout.git
cd FitLayout
mvn -DskipTests clean package install
```

After this, all the maven artifacts should have been installed. For building the runnable tools use

```bash
mvn -P assembly package
```

The runnable CLI tool should be then available under `fitlayout-tools/target/FitLayout.jar`.

Note that for using the Chromium-based (puppeteer) renderer, the backend must be installed separately (see  [fitlayout-puppeteer](https://github.com/FitLayout/fitlayout-puppeteer)).

## Configuration

For using the RDF storage and the puppeteer renderer, some parametres need to be configured using the Java properties. The CLI tool tries to find these properties in a `config.properties` file located in the current working directory. Alternatively, they may be configured via the java command line (the `-D` option). See the [example configuration file](https://github.com/FitLayout/FitLayout/blob/main/fitlayout-tools/config.properties) for a list of the most important properties.

### Overview of Configuration Options

**FitLayout core** (applies to CLI and server as well)

Property | Default value | Description
---------| ------------- | -------------
`fitlayout.puppeteer.backend` | *none* | Path to the configured [fitlayout-puppeteer](https://github.com/FitLayout/fitlayout-puppeteer) rendering backend.
`fitlayout.puppeteer.workdir` |        | Chromium browser profile path. If not configured a temporary profile will be created for each execution. Set this to a fixed directory to preserve the browser configuration across the executions.
`fitlayout.puppeteer.wrapper` |        | A wrapper that should be used for running the backend. This is intended for using `xvfb-run` for runnung Chromium in a virtual framebuffer.

**CLI tool** 

Property | Default value | Description
---------| ------------- | -------------
`fitlayout.rdf.path` | |
`fitlayout.rdf.server` | |
`fitlayout.rdf.repository` | |

**FitLayout Server**

Property | Default value | Description
---------| ------------- | -------------
`fitlayout.rdf.storage` | |
`fitlayout.rdf.path` | |
`fitlayout.auth.guestEnabled` | |
`fitlayout.smtp.host` | |
`fitlayout.smtp.port` | |
`fitlayout.smtp.username` | |
`fitlayout.smtp.password` | |
`fitlayout.mail.sender` | |
`fitlayout.repository.url` | |
