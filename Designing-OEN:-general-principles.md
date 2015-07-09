As the scope of OEN is broad and multifaceted, the development of OEN has been separated along two main branches: 
* a branch considering devices and methods and 
* a branch considering neurophysiological concepts. 

The development of OEN follows the [OBO Foundry principles](http://www.obofoundry.org/crit.shtml) and is made in collaboration with other key ontologies such as NIFSTD, [OBI](http://obi-ontology.org/page/Main_Page), [ERO](https://code.google.com/p/eagle-i/), [NEMO](http://nemo.nic.uoregon.edu/wiki/NEMO), [GO](http://geneontology.org/), [PATO](https://code.google.com/p/pato/) and [Neuroelectro](http://www.neuroelectro.org/).

## Creating the ontology owl file:

At first, we started working with the full version of OBI to guarantee the consistency of the term metadata schema. However, as the size of OBI is continuously growing and the model is getting more complex, it has become cumbersome to work with the full OBI ontology. 

In order to ease our development and make this work reusable by OBI, we created an OEN Terminology [oen_term.owl] (https://github.com/G-Node/OEN/blob/master/oen_term.owl) using the exact OBI metadata schema. For this purpose, we manually copied the main metadata fields in the latest OBI version into our owl document. 
In addition, we imported the relevant OBI/BFO classes using the [OntoFox service] (http://ontofox.hegroup.org/index.php). 
To import the terms, we created a unique Ontofox Input file, named [Ontofox_input](https://github.com/G-Node/OEN/blob/master/external-import/Ontofox_input). To simplify our approach

## Collecting relevant terms

The first phase of the design was the harvesting of terms/concepts from different resources and pull them into a spreadsheet. 