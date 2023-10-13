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

Note that for using the puppeteer (Chromium and node.js-based) renderer, the backend must be installed separately (see  [fitlayout-puppeteer](https://github.com/FitLayout/fitlayout-puppeteer)). The remaining renderers should work out of the box.

## Configuration

For using the RDF storage and the puppeteer renderer, some parametres need to be configured using the Java properties. The [CLI tool](https://github.com/FitLayout/FitLayout/wiki/Command-line-Interface) tries to find these properties in a `config.properties` file located in the current working directory. For the [FitLayout server](https://github.com/FitLayout/FitLayout/wiki/REST-API), the config file may be specified using the `--systemproperties` switch. Alternatively (in both cases), they may be configured via the java command line (the `-D` option).

The [server docker container](https://github.com/FitLayout/docker-images/tree/main/fitlayout-server) is trying to find the config file mounted externally to `/opt/config/config.properties`. If not found, a [default config file](https://github.com/FitLayout/docker-images/blob/main/fitlayout-server/config.properties) is used.

### Overview of Configuration Options

**FitLayout core** (applies to CLI and server as well)

Property | Description
---------| -------------
`fitlayout.puppeteer.backend` | Path to the configured [fitlayout-puppeteer](https://github.com/FitLayout/fitlayout-puppeteer) rendering backend (if used).
`fitlayout.puppeteer.workdir` | Chromium browser profile path. If not configured a temporary profile will be created for each execution. Set this to a fixed directory to preserve the browser configuration across the executions.
`fitlayout.puppeteer.wrapper` | A wrapper that should be used for running the backend. This is intended for using `xvfb-run` for runnung Chromium in a virtual framebuffer.

**CLI tool** ([example config file](https://github.com/FitLayout/docker-images/blob/main/fitlayout-cli/config.properties))

Property | Description
---------| -------------
`fitlayout.rdf.path` | The path used for the *local* repository (the [USE local](https://github.com/FitLayout/FitLayout/wiki/Command-line-Interface#use) command).
`fitlayout.rdf.server` | The remote RDF4J server endpoint used by the [USE http](https://github.com/FitLayout/FitLayout/wiki/Command-line-Interface#use) command.
`fitlayout.rdf.repository` | The remote RDF repository name used by the `USE http` command.


**FitLayout Server** (example files: [multi-repository mode](https://github.com/FitLayout/FitLayoutWeb/blob/main/FitLayoutWebService/src/main/resources/META-INF/microprofile-config-multi.properties), [single repository mode](https://github.com/FitLayout/FitLayoutWeb/blob/main/FitLayoutWebService/src/main/resources/META-INF/microprofile-config-single.properties))

Property | Description
---------| -------------
`fitlayout.rdf.storage` | RDF storage mode: `memory` - in-memory repository, `native` - local filesystem native repository, `http` - remote RDF4J repository over HTTP, `multi` - multi-repository mode (users may create multiple repositories, local filesystem storage)
`fitlayout.rdf.path` | Local filesystem path used by the storage (all except `http`)
`fitlayout.rdf.server` | The remote RDF4J server endpoint used by the `http` storage mode.
`fitlayout.rdf.repository` | The remote RDF repository name used by the `http` storage mode.
`fitlayout.rdf.maxQueryLimit` | Maximal allowed value of the query `limit` parameter (defaults to 2048)
`fitlayout.auth.guestEnabled` | Allow unauthenticated users to use the API (`true` or `false`)

**Mailer settings** (used in multi-repository mode for e-mailing the repository reminders to their owners)
Property | Description
---------| -------------
`fitlayout.smtp.host` | SMTP host
`fitlayout.smtp.port` | SMTP port
`fitlayout.smtp.username` | SMTP username (when SMTP authentication is used, optional)
`fitlayout.smtp.password` | SMTP password (when SMTP authentication is used, optional)
`fitlayout.mail.sender` | The e-mail address used in the From: field of the e-mail reminders
`fitlayout.repository.url` | The URL prefix to be used for creating links to repositories in the e-mail reminders.
