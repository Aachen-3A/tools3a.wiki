This article describes music_crab3, a tool to submit analysis jobs to the GRID using crab3.
The script is optimized to handle job submissions for the TAPAS/PxlSkimmer, but it can be used to submit other crab jobs too.

### Preparing your skimlist
The basic starting point for each skim is a simple text file with one datasetpath. You may find
your samples using the [CMS Data Aggregation Service](https://cmsweb.cern.ch/das/).

The next step is to prepare your list using the script [parseSampleList](https://github.com/Aachen-3A/tools3a/wiki/parseSampleList) from the [TAPAS/tools3a](https://github.com/Aachen-3A/tools3a) repository.

### Setting up crab3
Make sure to source crab3
`source /cvmfs/cms.cern.ch/crab3/crab.sh`

### Job submission with music_crab3
Once your skimlist is ready and crab3 is set up you may submit crab jobs for all datasets with the specified config file 

#### music_crab3 for PxlSkimmer
Most defaults are set correctly if music_crab3 is used with the PxlSkimmer, make sure you have sourced the set_env.sh script in the skimmer directory to set all environment variables.

**Always make sure to set the correct GlobalTag using the option -g !**

`music_crab3.py -g MCRUN2_74_V9 mc_test.txt`

#### Important command line options
* **--noTag** music_crab3 checks if the analysis repository (e.g. the skimmer repo) is currently at a tagged commit. The default option does not perform any submissions without a tag in order to prevent you from unintended submissions with a development state of the repo. Use --noTag if you want to submit anyways
