## Prerequisite instructions

The OEN python tool suite was developed and tested using Python 2.7.9

It relies on 3 main third party dependencies:

###1. [SPARQLWrapper](https://github.com/RDFLib/sparqlwrapper/releases), release 1.6.4

**How to install?**
* Download zip file
* Extract the folder in your python environment in the folder _"pythonpath"_\Lib\site-packages
* In command line:

          cd _pythonpath_/lib/site-packages
          python setup.py install
		
###2. [OntoSPy v1.2.3](https://github.com/lambdamusic/OntoSPy/tree/89715ccb1ead0838d959ea350dcbcd87603f2ccc) (05/05/2015)

**How to install?**
* Download zip file
* Extract the folder in your python environment in the folder _"pythonpath"_\Lib\site-packages
* Rename folder to OntoSPy-1.2.3
* In command line:

        cd .../Lib/site-package/OntoSPy-1.2.3 
        python setup.py install
	
###3. [OWLify](https://github.com/ngopal/OWLify) (version from the 24/12/2012)

**No need to install, bundled within OEN python tool suite.**
 
## Getting the scripts

Clone OEN repository on local machine.
 
* Command line

        git clone https://github.com/G-Node/OEN.git _"folder"_

* Web interface
	 
   Access https://github.com/G-Node/OEN using a web browser.

   Select master branch

   Click Download ZIP

   Extract files to disk on local machine.


##Run scripts 

* Command line:

          cd _"path"_/ontowriter_main.py
          _"pythonpath"_/python ontowriter_main.py
		
     Output files should get created as script finishes running.

* Python IDLE

Make sure to use the version of IDLE that corresponds to your python 2.7 version.

Start python IDLE (Integrated Development Environment)

Open script of interest, e.g. ontowriter_main.py

From “Run” menu select “Run Module”, or press F5

Output files should get created as script finishes running.

## OntoMapper

OntoMapper is a python script that connects to different SPARQL endpoint to map a list of terms against different  biomedical ontologies and return potential mappings (see figure 1 below). 

![Figure 1: OntoMapper](https://github.com/G-Node/OEN/blob/classif/documentation/images/OntoMapper_principle.jpg)

_Figure 1: OntoMapper: mapping terms to biomedical ontologies._

As [input](https://github.com/G-Node/OEN/tree/classif/pyscripts/data/OntoMapper_data/OntoMapper_input), OntoMapper takes a csv file containing a list of terms (see below, list of terms.csv) and a file defining the target ontologies and the associated term metadata (see below, ontology_metadata_schema.csv). Using these information, OntoMapper creates the related SPARQL query and gather the json result into a dedicated data model. This data is then exported into csv files that are described below and can be found [here](https://github.com/G-Node/OEN/tree/classif/pyscripts/data/OntoMapper_data/OntoMapper_output). 

OntoMapper can be used to map any list of terms with any biomedical ontologies as long as they can be accessed using Bioportal SPARQL endpoint, Ontofox SPARQL endpoint or Neurolex SPARQL endpoint. 

If you wish to use another endpoint, you will have to update the ontology_metadata_schema.csv file and the functions generated the SPARQL queries to take into account the specific requirements/formats of the new endpoint.

**list_of_terms.csv (no headers)**

_column A_, human readable label of the term which will compared to the content of the other ontologies

_column B_, provenance information corresponding to each term, terminology of origin (e.g. odML terminilogy, Helmholtz, EEGbase, etc.), may be left empty.

User may modify, add or remove freely inside this pattern.

![Figure 2: List of terms](https://github.com/G-Node/OEN/blob/classif/documentation/images/list_of_terms.png)

_Figure 2: OntoMapper input: list of terms._

**ontology_metadata_schema.csv (no headers)**

_column A_, row title providing indication of row content.

_rows 1-4_, each columnar block of 4 rows refers to one of the ontologies to be queried against. The user may remove or add information in such columnar blocks of 4 rows so as to remove or add these and other ontologies from the list of ontologies to be queried from. Information fields to be completed are: 

* “ontology” specifying the name of each ontology of interest, 
* “endpoint” specifying the endpoint to be used,
* “prefixes” specifying the prefixes to be used, and 
* “from_uri” specifying the URI to be used.

**Note**: 

in principle any ontology referenced in Ontobee or Bioportal could be included, however only those included in this demonstration were tested during development. No guarantee can yet be provided about including others.

_"rows 4-.."_, constitute lists of annotation properties to be included in queries.

_“mandatory”_ reminder that the annotation properties label and id are to be queried for each term, since its hardcoded in the script, a row with this title is in principle not strictly necessary but retained for clarity of the purpose.

_“optional”_, rows sporting this title indicate the annotation properties to be queried from each and all ontologies indistinctly. The user can add and remove annotation properties in these rows (one per cell), as well as add or remove rows with this title, to obtain the customised list of annotation properties to be included in queries.

![Figure 3: Ontology metadata](https://github.com/G-Node/OEN/blob/classif/documentation/images/ontology_metadata_schema.png)

_Figure 3: OntoMapper input: Ontology information._

Once list_of_terms.csv and ontology_metadata_schema.csv have been edited to some satisfactory degree, the queries can be performed. This is achieved by running the following python script: [ontomapper_main.py](https://github.com/G-Node/OEN/blob/classif/pyscripts/OntoMapper/ontomapper_main.py)

Provided the information contained in the csv files is correctly formatted and can be exploited by the script, the script will be performing sparql queries including all indicated annotation properties against each ontology for every term from the user-defined list (as well as individual words from compound terms), and return 3 files reporting the results of all the queries.
The contents of these files provide the user with an overview of the metadata attached to potentially pre-existing terms in the ontologies of interest. This allows informed decisions to be made about the opportunity for a particular term to eventually be imported from another ontology (when previous purpose and definition match the intended ones) or rather be created de novo.
Terms created de novo can be included as unclassified terms via the use of the OntoWriter python script (see below).
Terms to be imported can be retrieved in the form of an owl file called external.owl, later to be imported from within the owl file containing the unclassified terms, in order to provide some pre-existing structure to the upcoming classification. This is achieved via the use of a service such as that offered by the OntoFox website.

The 3 files are generated in the following folder:
OEN > pyscripts > data > OntoMapper_data > OntoMapper_output
The 3 files have the following names:
csvdict.csv
MappingDashboard.csv
MappingSummary.csv
About which more information regarding their reporting is provided thereafter.

csvdict.csv
Most complete report of sparql query results.
column A “term”, the particular label used to perform the sparql query, these are either terms from the custom list, or also individual words for those that were compound made of separate words.
column B “property”, the annotation properties for which some content was retrieved from query in each ontology about a particular (col A) term.
column C “content”, the corresponding content attached to the (col B) annotation property .
column D “id”, potential identifier attached to (col C) content, used when the annotation property “related” was included in custom list.
column E “definition” potential description attached to (col C) content, used when the annotation property “related” was included in custom list.

![csvdict](https://github.com/G-Node/OEN/blob/classif/documentation/images/csvdict.png)

MappingDashboard.csv
More compact report of sparql query results than csvdict.csv.
Similar to csvdict.csv, terms are listed in column A, however all the information collected by sparql queries for each term is displayed on a single row. For each type of annotation property included, the number of hits is indicated in one column, and the actual corresponding content in the column next to it. It is advised to increase the height of the formula bar in Excel to optimise data visualisation.

 ![Mapping Dashboard](https://github.com/G-Node/OEN/blob/classif/documentation/images/MappingDashboard.png)

MappingSummary.csv
Most compact report of sparql query results.
Similar to csvdict.csv, terms are listed in column A, however information for each term is displayed on a single row, and chiefly reports the number of results obtained in the sparql query for a particular category. Categories include: 
“direct mapping” for results with the exact label used in the query i.e. col A term, 
“post-splitting mapping” for results obtained matching exactly one or more of the words that constituted a compound term, 
“related terms” for results obtained that contained the label in col A, and 
“post-splitting related” for results obtained that contained one or more of the words that constituted a compound term.

![Mapping Summary](https://github.com/G-Node/OEN/blob/classif/documentation/images/MappingSummary.png)

##OntoWriter

Append new classes to pre-existing OWL file.

Each new class is allocated:
	- an incremental oen identifier,
	- one of the listed labels,
	- corresponding dc:source annotation,
	- direct superclass “unclassified term”.

![OntoWriter Principles](https://github.com/G-Node/OEN/blob/classif/documentation/images/OntoWriter_principle.jpg)

User can proceed with adequate modifications of files contained in the following folder:
OEN > pyscripts > data > OntoWriter_data > OntoWriter_input
The name of the file is:
unmapped_terms.csv

About which more information regarding its editing is provided below.

unmapped_terms.csv
column A, labels of terms to be included.
column B, provenance information corresponding to each term, terminology of origin (e.g. odML terminilogy or Helmholtz, etc.), will provide content to the annotation property “dc:source”.
User may modify, add or remove freely inside this pattern.

![OntoWriter Terms](https://github.com/G-Node/OEN/blob/classif/documentation/images/unmapped_terms.png)

Once unmapped_terms.csv has been edited to some satisfactory degree, and a copy of the owl file (named oen_term.owl) inside which terms should be included has been deposited alongside it in the OntoWriter_input folder, the including can be performed.

This is achieved by running the following python script:
ontowriter_main.py
Located in the following folder:
OEN > pyscripts > OntoWriter

Provided the information contained in the csv and owl files is correctly formatted and can be exploited by the script, the script will be loading the graph of the ontology provided in the owl file, and appending to its text content the necessary information for creating a class for each term from the user-defined list sporting its name as label and attributing to this class a new unique identifying number within the oen namespace.

The resulting ontology is provided as an owl file in the following folder:
OEN > pyscripts > data > OntoWriter_data > OntoWriter_output
The file has the following name:
oen_term.owl

This file can be used to perform further classification of the terms by opening it in an ontology editor such as Protégé.

OntoWriter changes to oen_term.owl as seen in Protégé 5.0

### BEFORE

![OntoWriter input](https://github.com/G-Node/OEN/blob/classif/documentation/images/OntoWriter_input.png)

### AFTER

![OntoWriter output](https://github.com/G-Node/OEN/blob/classif/documentation/images/OntoWriter_output.png)

##NeurolExporter

Creates a csv file of the information contained in an RDF/XML owl file according to some neurolex-specific formatting.
First the neurolex-specific formatting needs inspecting, this is achieved by opening the file contained in the following folder:
OEN > pyscripts > data > NeurolexPorter_data > NeurolexPorter_input
The name of the file is:
oen_ConceptBranch.csv
About which more information is provided thereafter.

oen_ConceptBranch.csv
The contents of the first row of this file are used as a template to determine the headers to be used in the csv file that is planned to include the owl contents.

![OEN in Neurolex](https://github.com/G-Node/OEN/blob/classif/documentation/images/oen_ConceptBranch.png)

In principle, since oen_ConceptBranch.csv is obtained directly from the neurolex website, no amount of editing should be necessary before so using its formatting as template for generating our own csv file.
Once a copy of the owl file (named oen_term.owl), the contents of which are to be exported to a new csv file, has been deposited alongside oen_ConceptBranch.csv in the NeurolexPorter_input folder, the exporting can be performed.

This is achieved by running the following python script:
neurolexporter_main.py
Located in the following folder:
OEN > pyscripts > NeurolexPorter

Provided the information contained in the csv and owl files is correctly formatted and can be exploited by the script, the script will be loading the graph of the ontology provided in the owl file, and appending to a new csv file for each class a new row containing the contents of the corresponding annotation properties under each of the neurolex-specific template headers.

The resulting file is provided in the following folder:
OEN > pyscripts > data > NeurolexPorter_data > NeurolexPorter_output
The file has the following name:
oen_DeviceAndMethodBranch.csv

This file is intended to ease the process of importing the OEN terminology within the neurolex namespace.