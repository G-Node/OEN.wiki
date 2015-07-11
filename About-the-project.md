Several projects in the Neuroinformatics community are currently developed or used to store electrophysiology data and metadata like [Carmen](https://portal.carmen.org.uk/), [Helmholtz](https://github.com/apdavison/helmholtz),[G-Node data portal ](http://g-node.github.io/g-node-portal/), the [EEGBase](https://eegdatabase.kiv.zcu.cz/home-page;jsessionid=tijemwtj9eei?0), [CRCNS](https://crcns.org/) and [the INCF Data Space](http://www.incf.org/resources/data-space). 

Semantic web technologies allow federating these different web-based resources around a common semantic model, namely an ontology. Analysis of existing Neuroscience and Biomedical ontological resources reveals a lack of terms for accurately and unambiguously describing electrophysiological data and metadata. With the development of different resources for sharing this particular type of data, the community needs controlled vocabularies to describe the different types of electrophysiology recording paradigms. 

The goal of OEN is to propose such a unique controlled vocabulary, relying on existing biomedical and neuroscience ontologies, which will allow the annotation of these emerging resources and provide a framework for enhancing interoperability and exploit the full potential of Linked Data to build new scientific knowledge. 

Experts from [G-Node] (www.g-node.org), the [INCF task force on standards for sharing of electrophysiology data] (www.incf.org/programs/datasharing/electrophysiology-task-force), [EEGBase](https://eegdatabase.kiv.zcu.cz/home-page;jsessionid=tijemwtj9eei?0), [NIF] (www.neuinfo.org), [Neuroelectro.org] (www.neurolectro.org) and e-Science Data Factory gathered into a dedicated workgroup with the aim to create a common terminology, called the Ontology for Experimental Neurophysiology (OEN), that could support the aggregation of data from different data sharing platforms.

![Figure 1: Using OEN to enrich the different aspects of Neurophysiology data: experimental context and neuroscientific content.](https://github.com/G-Node/OEN/blob/master/documentation/images/Summary_OEN_branch.jpg)

_Figure 1: Using OEN to enrich the different aspects of Neurophysiology data: experimental context and neuroscientific content._

The scope of OEN is to describe both the context of the data (experimental procedures, devices, setup description, acquisition settings,…) and the content of the data by providing general neuroscience concepts used to describe neurophysiology data (firing pattern, spike characteristics,…).

As the scope of OEN is broad and multifaceted, the development of OEN has been separated along two main branches: 
* a branch considering devices and methods and 
* a branch considering neurophysiological concepts. 

## The device and methods branch

The scope of this branch is to provide a structured terminology to annotate experimental metadata such as set-up description/configuration/ settings and the methodology used.

As the scopes of OEN device branch and the Ontology for Biomedical Investigation are largely overlapping, we are interacting with the OBI developers to extend the current OBI model for describing neurophysiological experiments, as proposed in figure 2 (see below). 

![Figure 2: Extending the OBI model](https://github.com/G-Node/OEN/blob/classif/documentation/images/OBIextension.png)

_Figure 2: Extending the OBI model._

To guarantee that our work can be merged easily within OBI, we are developing OEN using the OBI metadata schema. 
We are proposing a simple knowledge model linking the device to the experimental settings, using named class to represent complex device entities such as an electrophysiology set-up (Moucek et al., 2014, see figure 3 below). 
To build such model, we will use as much as possible the relations used in OBI.

![Figure 3: A preliminary model for the device branch](https://github.com/G-Node/OEN/blob/classif/documentation/images/Device_initial_model.png)

_Figure 3: A preliminary model for the device branch (Moucek et al., 2014)_

To support our approach, we are creating models to describe several use-cases. As first attempt, we modeled the metadata acquired in the EEGBase portal.  The EEGBase portal has been developed to store, manage, and share EEG/ERP data and the metadata related to different experiments (Measurement of driver’s attention, Classic oddball stimulation test).

![Figure 4: driver's attention experimental set-up](https://github.com/G-Node/OEN/blob/classif/documentation/images/Virtual_drive_model.png)

_Figure 4: A model for the driver's attention experimental set-up (Moucek et al., 2014)_

As first test, we developed a model to describe the driver’s attention experimental set-up used in experiments to test drivers’ attention during Monotonous Driving (see figure 4 above). The subject attention is tested with auditory stimuli. To model this setup we are using terms (labels/name in bold) from OBI (obi_xxxxxxx), NEMO (NEMO_xxxxxx), OEN (oen_xxxxxxx) and relations (dashed arrow, label and id) used in OBI or coming from the relation ontology.
This model can be further extended with the description of each device characteristics. 

## The Neurophysiological Concepts branch

The scope of the Neurophysiology concept branch is to provide a structured terminology to annotate the description of the experimental data with common neurophysiology terms such as “action potential”, “firing patterns”, …

Neuroelectro.org provides a list of terms describing electrophysiological and biophysical neuron characteristics (e.g., input resistance, spike amplitude, etc) that could be used by other initiative such the Neuron Registry (http://incfnrci.appspot.com/signin). To make these terms immediately available, we imported Neuroelectro.org terms into Neurolex, using OEN ids. 

![Figure 5: Neurophysiology concepts in Neurolex](https://github.com/G-Node/OEN/blob/classif/documentation/images/NEurolexPhys.png)

_Figure 5: Neurophysiology concepts in Neurolex_

Neuroscience concepts such as action potential or synaptic plasticity are multi-faceted. The definition of these terms and the related concepts may vary from a neuroscientist to another, depending on their methodological approach. Therefore the knowledge model to describe these concepts should be different (cf. Martone et al., 2012). 

In order to assess this variability, we created a test questionnaire for the community using Google documents. The focus of this questionnaire was the definition of the action potential. As of now, we have 9 contributions with diverse need for the knowledge model. 
Increasing the outreach of this initiative should allow us to gather more inputs.

![Figure 6: Querying the community](https://github.com/G-Node/OEN/blob/classif/documentation/images/Google_form.png)

_Figure 6: A questionnary to ask the community_


![Figure 7: Analyzing answers](https://github.com/G-Node/OEN/blob/classif/documentation/images/GoogleAnswers.png)

_Figure 7: Answers_
