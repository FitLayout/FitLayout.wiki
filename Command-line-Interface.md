# FitLayout/2 Command-line Interface

The command line interface (CLI) is invoked by running `FitLayout.jar` (see Compilation from Source above) or by running the corresponding [docker container](https://github.com/FitLayout/docker-images/tree/main/fitlayout-cli). In both cases, it accepts a list of commands as explained below.

For the local installation (FitLayout.jar) run:
```
java -jar FitLayout.jar <commands>
```
Make sure that the `FitLayout.jar` and optionally the `config.properties` configuration file (see [[Configuration|Installation#configuration]]) are in the current working directory.

For the docker container, get the `fitlayout.sh` script according to the [configuration instructions](https://github.com/FitLayout/docker-images/tree/main/fitlayout-cli) and then run:

```
./fitlayout.sh <commands>
```

## Commands

The CLI tool understands a small set of commands such as `RENDER` for rendering the page, `SEGMENT` for performing page segmentation or `EXPORT` for exporting the result. Typically, multiple commands can be used in a chain where each command operates on the results of the previous ones. Several examples are given below. See the [[command reference | Command-line-Interface#command-reference]] for a complete list o of commands.

## Usage examples

[[Online rendering a segmentation | Command-line-Interface#online-rendering-and-segmentation ]] | [[Using the artifact repository | Command-line-Interface#using-the-artifact-repository ]]

### Online rendering and segmentation

Render a page using the puppeteer backend and export the model to a XML file:

```
./fitlayout.sh \
    RENDER -b puppeteer http://cssbox.sf.net \
    EXPORT -f xml
```

Render a page using the puppeteer backend, perform segmenation using VIPS and export to a XML file:

```
./fitlayout.sh \
    RENDER -b puppeteer http://cssbox.sf.net \
    SEGMENT -m vips -O pDoC=9 \
    EXPORT -f xml
```

Render a page using the cssbox backend, store a screenshot, perform segmentation using BCS, store a screenshot of the segmented page, export areas in RDF/turtle.

```
./fitlayout.sh \
    RENDER -b cssbox http://cssbox.sf.net \
    EXPORT -f png -o /tmp/page.png \
    SEGMENT -m bcs \
    EXPORT -f png -o /tmp/segments.png \
    EXPORT -f turtle
```

### Using the artifact repository

The *artifact repository*, i.e. internal storage can be used for storing the artifacts (rendered pages, segmentation area trees, etc.) for further processing. It allows for example re-using a single rendered page for multiple segmentation experiments with different methods and their parameters or post-processing the obtained area trees. The storage may be *local* or remote via *http*. The `USE`, `LIST`, `LOAD` and `STORE` commands are used for working with the repository.

Render a page and store it in a repository

```
./fitlayout.sh \
    RENDER -b cssbox http://cssbox.sf.net \
    USE local \
    STORE
```

List stored artifacts

```
./fitlayout.sh \
    USE local \
    LIST
```

Retrieve an artifact (e.g. a page), perform segmentation and export to XML:

```
./fitlayout.sh \
    USE local \
    LOAD http://fitlayout.github.io/resource/art1 \
    SEGMENT -m bcs \
    EXPORT -f png -o /tmp/segments.png \
    EXPORT -f turtle
```

Retrieve an artifact (e.g. a page), perform segmentation and store the obtained area tree:

```
./fitlayout.sh \
    USE local \
    LOAD http://fitlayout.github.io/resource/art1 \
    SEGMENT -m bcs \
    STORE
```
## Command reference

