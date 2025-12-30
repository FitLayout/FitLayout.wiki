# FitLayout/2 - Web Page Analysis Framework
(c) 2015-2021 Radek Burget (burgetr@fit.vutbr.cz)

FitLayout/2 is an extensible framework for creating applications and algorithms that analyze rendered web documents. It simplifies and automates the tasks related to web document rendering, modeling and analysis. Its main features include the following:

- A unified Java API for representing rendered pages and their contents, page segmentation results and other related artifacts.
- Easy integration with non-Java applications via the command-line interface (CLI) or a web API (REST).
- A workflow for processing the documents from their rendering through segmentation, post-processing, annotation and other analytical steps up to the storage of the results and export to different formats.
- Implementation of different page rendering backends (including a Chromium backend) and page segmentation methods.
- Ontology-based RDF representation of the documents, their storage and querying.

## Table of Contents

- [[ Basic concepts | Basic-Concepts ]]
- [[ Installation and Setup | Installation ]]
- [[ Java API | Java-API ]]
- [[ Command-line Interface | Command-line-Interface ]]
- [[ REST API | REST-API ]]
- [[ FitLayout Ontology | FitLayout-Ontology ]]

## Publication

If you find FitLayout useful for your research, please cite [the following paper](https://link.springer.com/chapter/10.1007/978-3-319-25518-7_7):

```
MILIČKA Martin and BURGET Radek. Information Extraction from Web Sources based on Multi-aspect Content Analysis. In: Semantic Web Evaluation Challenges, SemWebEval 2015 at ESWC 2015. Communications in Computer and Information Science, vol. 2015. Portorož: Springer International Publishing, 2015, pp. 81-92. ISBN 978-3-319-25517-0. ISSN 1865-0929.
```

```bibtex
@INPROCEEDINGS{fitlayout:eswc,
   author = {Martin Mili{\v{c}}ka and Radek Burget},
   title = {Information Extraction from Web Sources based on Multi-aspect Content Analysis},
   pages = {81--92},
   booktitle = {Semantic Web Evaluation Challenges, SemWebEval 2015 at ESWC 2015},
   series = {Communications in Computer and Information Science},
   journal = {Communications in Computer and Information Science},
   volume = {2015},
   number = {548},
   year = {2015},
   location = {Portoro{\v{z}}, SI},
   publisher = {Springer International Publishing},
   ISBN = {978-3-319-25517-0},
   ISSN = {1865-0929},
   language = {english},
}
```