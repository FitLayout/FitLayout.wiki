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

The CLI tool understands a small set of commands such as `RENDER` for rendering the page, `SEGMENT` for performing page segmentation or `EXPORT` for exporting the result. Typically, multiple commands can be used in a chain where each command operates on the results of the previous ones. Several examples are given below. See the [[command reference | Command-line-Interface#command-reference]] for a complete list of commands.

## Usage examples

[[Online rendering a segmentation | Command-line-Interface#online-rendering-and-segmentation ]] | [[Using the artifact repository | Command-line-Interface#using-the-artifact-repository ]] | [[Querying the artifact repository | Command-line-Interface#querying-the-artifact-repository ]]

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

### Querying the artifact repository

SPARQL `SELECT` queries may be executed on top of the repository using the `QUERY` command. The result is a CSV file.

**Example:** Render a page, select all boxes directly containing text, and print their font sizes and text content.

The SPARQL query (`query.sparql`):
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX box: <http://fitlayout.github.io/ontology/render.owl#>

SELECT ?box ?fsize ?text WHERE {  
  ?box rdf:type box:Box . 
  ?box box:fontSize ?fsize .
  ?box box:text ?text
}
```

Command line:

```
./fitlayout.sh \
    RENDER -b cssbox http://cssbox.sf.net \
    USE local \
    STORE \
    QUERY -i query.sparql -o results.csv
```

The results will be saved to `results.csv`.


## Command reference

[[ RENDER | Command-line-Interface#render ]]   Renders a page \
[[ SEGMENT | Command-line-Interface#segment ]]  Performs segmentation on a page \
[[ EXPORT | Command-line-Interface#export ]]   Exports the last created artifact (page or area tree) \
[[ USE | Command-line-Interface#use ]]      Opens a repository for loading or storing artifacts \
[[ LIST | Command-line-Interface#list ]]     Lists the repository contents \
[[ LOAD | Command-line-Interface#load ]]     Loads an artifact from the repository \
[[ STORE | Command-line-Interface#store ]]    Stores an artifact to the repository \
[[ BATCH | Command-line-Interface#batch ]]    Executes commands specified in an external file \
[[ IMPORT | Command-line-Interface#import ]]    Imports a RDF file to current repository \
[[ DUMP | Command-line-Interface#dump ]]    Dumps the entire repository to a file \
[[ CLEAR | Command-line-Interface#clear ]]    Clears the repository

### RENDER
Renders a page.

```
RENDER [OPTIONS] <url>
      <url>                                Input page URL
  -W, --width=width                        Browser window width in pixels (1200)
  -H, --height=height                      Browser window height in pixels (800)
  -b, --backend=backend_name               The backend to use: cssbox, puppeteer, pdf (cssbox)
  -O, --options=KEY=VALUE[,KEY=VALUE...]   Additional rendering backend options
  -h, --help                               print help
```
The rendering is provided by a backend. Currently, two backends are available (the `-b` flag):

- [CSSBox backend](https://github.com/FitLayout/FitLayout/tree/main/fitlayout-render-cssbox) (default) - a simple built-in backend that supports both HTML+CSS and PDF documents.
- [Puppeteer backend](https://github.com/FitLayout/FitLayout/tree/main/fitlayout-render-puppeteer) - a full-featured Chromium-based backend with JavaScript support.
- [PDF backend](https://github.com/FitLayout/FitLayout/tree/devel/fitlayout-render-pdf) - a PDF rendering backend based on [Apache PDFBox](https://pdfbox.apache.org/).

Additional options (the `-O` flag) are backend-specific. See the documentation of the individual backends for installation notes and options.

### SEGMENT
Performs segmentation on a previously obtained page. This command must be preceded by a `RENDER` or `LOAD` command that creates the page to perform segmentation on.

```
SEGMENT [OPTIONS]
  -m, --method=<method>                    Segmentation method: vips, bcs (vips)
  -O, --options=KEY=VALUE[,KEY=VALUE...]   Segmentation method options
  -h, --help
```

Currently, the following segmentation methods are available (the `-m` flag):

- [VIPS](https://github.com/FitLayout/FitLayout/tree/main/fitlayout-segm-vips) - Vision-based page segmentation
- [BCS](https://github.com/FitLayout/FitLayout/tree/main/fitlayout-segm-bcs) - Block clustering segmentation 

Additional options (the `-O` flag) are method-specific. See the documentation of the individual segmentation algorithms for configurable options.

### EXPORT
Exports the last artifact created by the previous commands: the page (for rendering) or area tree (for segmentation).

```
EXPORT [OPTIONS]
  -o, --output-file=path   output file path
  -f, --format=format      Output format: xml, turtle, html, png, pngi (xml). png uses a
                             screenshot provided by the renderer (if available), pngi
                             draws the internal page representation.
  -h, --help               print help
```

When no output file is specified, standard output is used. The output formats are the following:

- `xml` - a xml description of the page or area tree
- `turtle` - a Resource description framework (RDF) description of the page or area tree serialized using the Turtle format
- `png` - a graphical representation of the page. A screenshot of the page will be used when provided by the rendering backend. Otherwise, an approximate graphical representation of the individual boxes will be rendered based on their internal representation. For area trees, the detected area boundaries are included.
- `pngi` - the same as `png` except that the internal representation is always used instead of the screenshot.

### USE
Opens a repository for loading or storing artifacts. This command must be used before using the `LIST`, `LOAD` or `STORE` commands.

```
USE [OPTIONS] <repositoryType>
      <repositoryType>        Repository type: memory, local, http
  -a, --alias=<alias>         Repository alias; if a repository with the same alias was
                                already opened, it will be reused
  -d, --disconnect            Disconnect the repository instead of connecting it
  -s, --suffix=<pathSuffix>   Repository path suffix to be used with the local repository
                                (to distinguish multiple local repositories)
```

`local` repository type means a local repository on the local filesystem. `http` means a remote [RDF4J Server](https://rdf4j.org/documentation/tools/server-workbench/) accessible via HTTP. The connection parameters for both repository types are configured in the `config.properties` file (see [[ Configuration | Installation#configuration ]]). For local repositories, the suffix specified using the `-s` switch will be added to the path specified in the config file.

### LIST
Lists the repository contents: the stored artifacts, their IRIs and types.

```
LIST
```

### LOAD
Loads an artifact from the repository. The artifacts are identified by their IRIs.

```
LOAD iri
      iri   Artifact IRI
```

### STORE
Stores an artifact to the repository. The artifacts are identified by their IRIs.

```
STORE
```

### QUERY
Executes a SPARQL SELECT query on top of the repository and produces a CSV result.

```
QUERY [OPTIONS]
  -q, --query=query        SPARQL query string
  -i, --input-file=path    SPARQL input file path
  -o, --output-file=path   output file path
  -h, --help               print help
```
The repository must be previously opened using the USE command. The SPARQL query must be specified either by the `-q` or the `-i` option. When output path is not specified, the result is printed to stdout.

### BATCH
Executes commands specified in an external file. This is typically used for processing multiple artifacts (e.g. rendering or segmenting a set of pages) with possible parallelism.

```
BATCH [OPTIONS] batch_file
      batch_file            A text file containing commands to execute
  -i, --data=<inFile>       Input data file to iterate on
  -d, --delemiter=<delim>   Data field delimiter in the input data file (default TAB)
  -p, --threads=<threads>   Number of threads to use for iteration (default 1)
  -t, --timeout=<timeout>   Thread timeout in seconds (default 60 seconds)
```

The `inFile` is a text file that contains the source data (e.g. source page URLs to be rendered). Each line of the input file can contain one or more values separated by the delimiter specified using the `-d` switch (TAB by default). For each line in the source file, the commands specified in the `batch_file` are executed (one command with arguments per line). In the `batch_file`, the values from the input file can be referenced using `$1`, `$2`, etc.

For example, for rendering a set of page URLs, the corresponding batch file (e.g. `cmd_render`) would look like

```
RENDER -O width=1200,persist=3 -b puppeteer $1 
STORE
```

Then, assuming that the source URLs to render are stored in `urls.txt` (a URL per line), we may execute the batch as follows:

```
./fitlayout.sh USE local BATCH -p 1 -i urls.txt cmd_render
```

First, a local artifact repository is opened and then, the commands are executed in a batch.


### IMPORT
Imports a RDF file to current repository.

```
IMPORT [OPTIONS] rdf_file
      rdf_file                The input file to import
  -f, --format=format         Input file format: xml, turtle, ntriples, nquads (nquads).
  -b, --base=base_uri         The base URI used for import
  -c, --context=context_iri   The context (IRI) to import the file to
```
The repository must have been previously opened using the USE command.

### DUMP
Dumps the entire repository to a file.

```
DUMP [OPTIONS]
  -o, --output-file=path   output file path (uses stdout when not specified)
  -f, --format=format      Output format: xml, turtle, ntriples, nquads (nquads)
```
The repository must have been previously opened using the USE command.

### CLEAR
Clears the repository.

```
CLEAR
```

The repository must have been previously opened using the USE command.
