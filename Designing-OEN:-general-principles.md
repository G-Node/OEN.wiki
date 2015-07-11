The development of OEN follows the [OBO Foundry principles](http://www.obofoundry.org/crit.shtml) and is made in collaboration with other key ontologies such as [NIFSTD](http://neuinfo.org/vocabularies/index.shtm), [OBI](http://obi-ontology.org/page/Main_Page), [ERO](https://code.google.com/p/eagle-i/), [NEMO](http://nemo.nic.uoregon.edu/wiki/NEMO), [GO](http://geneontology.org/), [PATO](https://code.google.com/p/pato/) and [Neuroelectro](http://www.neuroelectro.org/).

## Creating the ontology owl file:

To start building the ontology, we created a dedicated namespace: http://purl.org/incf/ontology/ExperimentalNeurophysiology/oen_term.owl and a range of ids: oen_xxxxxxx (7digits).

The first version of the OEN owl file, called [oen_obi.owl](https://github.com/G-Node/OEN/blob/classif/oen_obi.owl) imports the full version of OBI to guarantee the consistency of the term metadata schema. However, as the size of OBI is continuously growing and the model is getting more complex, it has become cumbersome to work with this first version of OEN. 

To quick start our work, we created an OEN Terminology [oen_term.owl] (https://github.com/G-Node/OEN/blob/master/oen_term.owl) using the same exact OBI metadata schema. For this purpose, we manually copied the main metadata fields in the latest OBI version into our owl document. 
In addition, we imported the relevant OBI/BFO classes using the [OntoFox service](http://ontofox.hegroup.org/index.php). The key superclasses that were selected are the following:
* device (OBI)
* device setting (OBI)
* role (BFO)
* assay (OBI)
* information content entity (IAO)
* plan specification (IAO)
* process (BF0)
* quality (BFO)

The imported information for each term only concern the term's metadata. In latter version of the ontology, we will consider the relations and the exact OBI model.
To import the terms, we created a unique Ontofox Input file, named [Ontofox_input](https://github.com/G-Node/OEN/blob/master/external-import/Ontofox_input). From this file, we can generate the owl file, named [external.owl](https://github.com/G-Node/OEN/blob/master/external-import/external.owl) containing the extracted terms which will be then imported into oen_term.

Import terms as subclass of thing. This can be modified with a short script to direct import into OBI. 
## Building the terminology

The creation of the OEN terminology followed the simple iterative process described in figure 1 (see below). 

![Figure 1: OEN design workflow](https://github.com/G-Node/OEN/blob/classif/documentation/images/OEN_Workflow.png)
_Figure 1: OEN design workflow_

The first step was to collect terms and concepts from various sources. Once these terms centralized, we started to categorize them into concepts describing the content of the data (Neurophysiological concept) and concepts describing the context of the data (Device/Method concept).
We then searched for equivalent concepts in other ontologies (Mapping). Depending on the outcome of the mapping, we then either directly imported the terms already existing or we created the terms with an oen id. 
Once this process was done, we then started re-organizing the terms into a hierarchy. During this step, we identified missing concepts and collected them to start this small workflow again.
In the following paragraphs, we are describing in more details the work done in the first iteration.

###1. Collecting relevant terms

The first phase of the design was about harvesting of terms/concepts from different resources and pulling these concepts into a unique spreadsheet. These terms were manually collected from various sources: NIF internal spreadsheet, [Neuroelectro.org](http://www.neuroelectro.org), the [odML terminologies](https://github.com/INCF/odml-terminologies), [Helmholtz](https://github.com/apdavison/helmholtz) and [EEGBase](https://eegdatabase.kiv.zcu.cz/home-page;jsessionid=tijemwtj9eei?0). 

In the second phase, we separated terms from Neurophysiological concepts from the terms related to devices and methods. As most of the Neurophysiological concepts will not find a exact equivalent in other ontologies or will require a long-term collaborative effort with other ontologies, we chose to attribute them directly a oen id from a dedicated range "oen_00001000" to "oen_00001999". The new oen terms were then imported into Neurolex (see figure 5 in ["About the project"](https://github.com/G-Node/OEN/wiki/About-the-project)). The attribution of the id range allowed us to separate the development of the two branches. As of now, there are 259 Neurophysiological concepts.

Terms from odML and Helmholtz were then analyzed to disambiguate their label i.e. a "type" can be found in several parts of the odML terminology but will be related to different aspects e.g. experiment, microscope objective, recording, ... To account for this, we transformed the ambiguous label "type" by "experiment type", "microscope objective type",...

The 692 terms describing devices were collected in a spreadsheet for mapping with terms in related ontologies.

###2. Mapping device term collection to relevant existing ontologies

With such large number of terms, it is clearly cumbersome to do such mapping manually. In order to ease the process, we developed [OntoMapper](https://github.com/G-Node/OEN/blob/classif/pyscripts/OntoMapper/ontomapper_main.py), a python script to automatically connect to the defined sparql endpoint (here Ontofox, Bioportal and Neurolex), format a query specific to each repositories to gather terms with the same label. This is done using a string comparison (REGEX). For composed words, we mapped for the whole word and its parts. All the results of these mapping are stored in a dedicated data model and were exported in various csv files (see [csvdict.csv](https://github.com/G-Node/OEN/blob/classif/pyscripts/data/OntoMapper_data/OntoMapper_output/csvdict.csv), [MappingSummary.csv](https://github.com/G-Node/OEN/blob/classif/pyscripts/data/OntoMapper_data/OntoMapper_output/MappingSummary.csv) and [MappingDashboard.csv](https://github.com/G-Node/OEN/blob/classif/pyscripts/data/OntoMapper_data/OntoMapper_output/MappingDashboard.csv)).
As the number of Biomedical ontologies is large, we selected few ontologies of interest for this mapping: [Neurolex](http://neurolex.org/wiki/Main_Page), [OBI](http://obi-ontology.org/page/Main_Page), [ERO](https://code.google.com/p/eagle-i/) and [NEMO](http://nemo.nic.uoregon.edu/wiki/NEMO). 

###3. Categorizing term and validating/extending mapping results

This first sweep allowed to identify potential mappings. These mappings were then analyzed to verify the validity of the mapping. Terms were then classified into two lists of terms: 
* terms to be imported from OBI, ERO and other relevant ontologies from the OBO foundry repository using the Ontofox services. 
* terms to be created in oen.

###4. Importing terms from existing ontologies

To import parts of ontologies, we are using MIREOT (Courtot et al., 2011) through the web service [Ontofox](http://ontofox.hegroup.org/). 

We extended the Ontofox_input file with the terms to be imported and we classified them using the superclasses imported earlier (see Creating the oen owl file). To simplify the model, we only import the concepts metadata and not the relations and the full class hierarchy. As the project progresses, we will add the relations to import parts of the OBI model.


Extend input file with list of mapped terms. Use superclasses to classify the imported terms. 

###5. Create new OEN terms

For this, we created the [OntoWriter script](https://github.com/G-Node/OEN/blob/classif/pyscripts/OntoWriter/ontowriter_main.py). This script writes directly terms into the oen_term.owl file from a csv file and attribute automatically oen_ids from "oen_0000001" to "oen_0000999".
All the new terms are automatically considered as subclasses of oen_0000000: unclassified terms.

###6. Classifying the terms

Once the term were created, we re-organized them into the various superclasses we imported previously. 
This step allowed to identify further possible mappings with ontologies like [PATO](http://wiki.obofoundry.org/wiki/index.php/PATO:Main_Page) and the [Unit Ontology](https://code.google.com/p/unit-ontology/)