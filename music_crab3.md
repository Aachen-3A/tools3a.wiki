This article describes music_crab3, a tool to submit analysis jobs to the GRID using crab3.
The script is optimized to handle job submissions for the TAPAS/PxlSkimmer, but it can be used to submit other crab jobs too.

### Preparing your skimlist
The basic starting point for each skim is a simple text file with one datasetpath per line. You may find
your samples using the [CMS Data Aggregation Service](https://cmsweb.cern.ch/das/).

The next step is to prepare your list using the script [parseSampleList](https://github.com/Aachen-3A/tools3a/wiki/parseSampleList) from the [TAPAS/tools3a](https://github.com/Aachen-3A/tools3a) repository.

### Setting up crab3
Make sure to source crab3
`source /cvmfs/cms.cern.ch/crab3/crab.sh`

### Job submission with music_crab3
Once your skimlist is ready and crab3 is set up you may submit crab jobs for all datasets with the specified config file. Music_crab3 may be called with several command line options. Most of the may be used to set crab options in the crab config file used to submit the job and are documented in [this](https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3ConfigurationFile) Twiki article. 

#### music_crab3 for PxlSkimmer
Most defaults are set correctly if music_crab3 is used with the PxlSkimmer, make sure you have sourced the set_env.sh script in the skimmer directory to set all environment variables.

**Always make sure to set the correct GlobalTag using the option -g !**

`music_crab3.py -g MCRUN2_74_V9 mc_test.txt`

#### music_crab3 for a general CMSSW analysis
Make sure to set the following options if you want to use music_crab3 for analysis other than the PxlSkimmer
* **-c or --config** Use FILE as CMSSW config file, instead of the one declared in DATASET_FILE
* **--config-dir** Directory containing CMSSW configs  
* **--lumi-dir** Directory containing luminosity-masks  
* **--ana-dir** Directory containing the analysis 

#### Important command line options
* **--noTag** music_crab3 checks if the analysis repository (e.g. the skimmer repo) is currently at a tagged commit. The default option does not perform any submissions without a tag in order to prevent you from unintended submissions with a development state of the repo. Use --noTag if you want to submit anyways

### Data aggregation by music_crab
Music_crab3 gathers information about the dataset from several sources (das, MCM, etc.) and stores it together with submission information into a csv file. This information includes cross sections, filter efficiencies, the analysis repo tag, the used global tag and more.


### watching the jobs:
Use watchdog.py (simple and works) or watchfrog.py to watch the progress.
More information on [watchanimals](https://github.com/Aachen-3A/tools3a/wiki/watchanimals)

### Troubleshooting:
* ** If you encounter the following error message when running music_crab3.py:
'ImportError: Bad magic number in /.../TAPAS/tools3a/scripts/crabConfigParser.pyc'
the .pyc file was created with a wrong python version. To fix this, delete the file and rerun music_crab3.py. Make sure that you have the proper python version (the one from source /cvmfs/cms.cern.ch/crab3/crab.sh)

