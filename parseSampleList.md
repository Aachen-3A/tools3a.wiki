This script is used to create config files e.g. for [music_crab3](https://github.com/Aachen-3A/tools3a/wiki/music_crab3).

**What is does**
* Create a abbreveate for each datasetpath. This removes tuninfos, versioninfo, etc. and replaces generator names with short tags add the end of the abbreveated datasetpath
* Sort samples by Generator. It has been proven to be useful to skim per generator, because reskims sometimes only influence certain generators.
* (Optional) Add name of a pset CMSSW config file e.g. for music_crab3
* (Optional) Add a cms energy e.g. for music_crab3

**Example:**

Suppose you want to skim a list of datasetpaths for 50ns data using the config file mc_SP14_miniAOD_cfg.py for 13TeV and add a 50ns tag to the output file names. Make sure that your file with the datasets has no empty lines (especially check the last line).

`parseSampleList.py firstSkim50ns.txt -c mc_SP14_miniAOD_cfg.py -e 13`