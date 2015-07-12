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
