The development of OEN follows the [OBO Foundry principles](http://www.obofoundry.org/crit.shtml) and is made in collaboration with other key ontologies such as NIFSTD, [OBI](http://obi-ontology.org/page/Main_Page), [ERO](https://code.google.com/p/eagle-i/), [NEMO](http://nemo.nic.uoregon.edu/wiki/NEMO), [GO](http://geneontology.org/), [PATO](https://code.google.com/p/pato/) and [Neuroelectro](http://www.neuroelectro.org/).

## Creating the ontology owl file:

At first, we started working with the full version of OBI to guarantee the consistency of the term metadata schema. However, as the size of OBI is continuously growing and the model is getting more complex, it has become cumbersome to work with the full OBI ontology. 

In order to ease our development and make this work reusable by OBI, we created an OEN Terminology [oen_term.owl] (https://github.com/G-Node/OEN/blob/master/oen_term.owl) using the exact OBI metadata schema. For this purpose, we manually copied the main metadata fields in the latest OBI version into our owl document. 
In addition, we imported the relevant OBI/BFO classes using the [OntoFox service] (http://ontofox.hegroup.org/index.php). 
To import the terms, we created a unique Ontofox Input file, named [Ontofox_input](https://github.com/G-Node/OEN/blob/master/external-import/Ontofox_input). To simplify our approach

## Collecting relevant terms

The first phase of the design was the harvesting of terms/concepts from different resources and pull them into a spreadsheet. 

## Mapping term collection to relevant existing ontologies

In this first phase, we focused on OBI, ERO, NEMO and Neurolex/NIFSTD

## Categorizing term and validating/extending mapping results

lead to two lists of terms: terms to be imported from OBI, ERO and other relevant ontologies from the OBO foundry repository using the Ontofox services. This service implements the recommandations developed by Melanie Courtot (cite Courtot).

## Importing terms from existing ontologies

Create a unique input file with key superclasses from OBI and the base ontology BFO.The key superclasses are "device", "device settings", ... to implement model (described in about the project - LINK)
Import terms as subclass of thing. This can be modified with a short script to direct import into OBI. 
Only import term metadata. 

Extend input file with list of mapped terms. Use superclasses to classify the imported terms. 

## Create new OEN terms

Write directly into the oen_term owl file with list from csv and attribute automatically oen_ids from "oen_0000001" to "oen_0000999". The set of value from oen_00001000 to oen_00001999" has been attributed to Neurophysiological Concepts. 
All the new terms are automatically considered as subclasses of oen_0000000: unclassified terms.

## Classifying the terms

## Defining the terms



