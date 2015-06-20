## parseSampleList
This script is used to create config files e.g. for [music_crab3](https://github.com/Aachen-3A/tools3a/wiki/music_crab3).

**What is does**
 * Create a abbreveate for each datasetpath. This removes tuninfos, versioninfo, etc. and replaces generator names with short tags add the end of the abbreveated datasetpath
* Sort samples by Generator. It has been proven to be useful to skim per generator, because reskims sometimes only influence certain generators.
* (Optional) Add name of a pset CMSSW config file e.g. for music_crab3
* (Optional) Add a cms energy e.g. for music_crab3