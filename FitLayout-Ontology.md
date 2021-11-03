# FitLayout Ontology

FitLayout defines a set of [ontologies](http://fitlayout.github.io/ontology/) for representing the individual artifacts obtained. The ontologies are organized in the following layers:

1. [FitLayout Core Ontology](http://fitlayout.github.io/ontology/fitlayout.html) - general definition of [Artifact](http://fitlayout.github.io/ontology/fitlayout.html#Artifact) and the related properties.
2. [Box Model Ontology](fitlayout.github.io/ontology/render.html) - rendered page description concepts, mainly the [Page](http://fitlayout.github.io/ontology/render.html#Page) and [Box](http://fitlayout.github.io/ontology/render.html#Box) and the related classes and properties.
3. [Document Visual Area Ontology](http://fitlayout.github.io/ontology/segmentation.html) - description of abstract visual organization of a page such as [AreaTree](http://fitlayout.github.io/ontology/segmentation.html#AreaTree), [Area](http://fitlayout.github.io/ontology/segmentation.html#Area) or [TextChunk](http://fitlayout.github.io/ontology/segmentation.html#TextChunk).

The ontologies are used for creating RDF-based descriptions of the artifacts that may be later [[serialized | Basic-Concepts#artifact-serialization]] to any RDF serialization format such as RDF/XML or Turtle or [[stored | Basic-Concepts#artifact-repository]] in a RDF storage. This allows to re-use the artifacts in different processing steps, sharing the artifacts in a cross-platform manner and querying the page descriptions using SPARQL.