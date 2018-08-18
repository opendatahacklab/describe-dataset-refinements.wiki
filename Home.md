# Refining schools dataset daily log

Here we describe an experiment adout refining open data about schools provided by the Italian Education Ministery 
[Ministero dell'Istruzione dell'Università e della Ricerca](http://dati.istruzione.it/opendata/opendata/), in short _MIUR_.

## 2018-07-08 About the source dataset
The [MIUR Open Data Portal](http://dati.istruzione.it/opendata/opendata/catalogo/elements1/?area=Scuole) provide several datasets with different distributions. We are just interested in the _Anagraphics of state schools_ dataset. Data are released under the [IODL 2.0](http://www.dati.gov.it/iodl/2.0/) license. The web server is based on JBoss (we know this thanks to the error message _JBWEB000124: The requested resource is not available_). 

Now I want to get the [DCAT](https://www.w3.org/TR/vocab-dcat/) description of the dataset of interest. The MIUR open data portal is not federated in the [national public opendata catalogue](https://www.dati.gov.it/) (see [Elenco cataloghi sorgente](https://www.dati.gov.it/elenco-harvest-sources)). 

## 2018-07-09 Downloading the dataset

We are interested in the dataset of italian public schools. This dataset is provided in different formats: CSV, JSon, RDF, XML. The RDF version of this dataset, is just  trasposition of the CSV one. In other words, each school is identified by its own RDF resource with attached a fixed set of datatype properties describing the school. In addition, a SPARQL endpoint is provided. However a limit on the size of the returned result exists and paging of SPARQL result does not work.

## 2018-07-10

So which distribution should we use? In order to get an appropriate answer to this question we first need to envisage the products of our experiment: we are going to refine this dataset, thus we will produce new datasets from this source one. Let us attempt to describe some _transformation_ steps. As first, we may restrict the dataset with selecting the schools in the municipality of Catania. Focusing our attention on a small set of schools will speed up the development of our experiment due to the smallest amout of resources needed.

## 2018-08-18
The dataset of Italian public schools consists of a set of _records_, each one describing a school. Concerning the information about schools, the school web site is of our interest. Our first goal may be to produce _pieces_ of this dataset (i.e. sets of school records) which satisfy certain properties. The first partition may distinguish schools in the municipality of Catania from others. 
