Several tools exist to access the aix3adb.

## Available Tools
**watchdog** The watchdog is explained in the article [watchanimals](https://github.com/Aachen-3A/tools3a/wiki/watchanimals)

**aix3adbSampleFinder** This is a simple command line tool to retrieve basic information based on a list of datasetpaths or sample names. The number of options is limited at the moment. Please feel free to extend the tool !

**remoteAnalysis** This is a tool for submissions to the computing element using information from aix3adb.
                   Registered samples may be specified by skimid, samplename or datasetpath. 

**aix3adb2music** This is a tool which creates configs files specific for the MUSiC analysis. It may serve as a blueprint for other analyses how such a tool can be build, especially how to deal with different configs (music_crab3, remoteAnalysis etc)  as input. The code structured of this tool makes it also possible to import only some functions in remoteAnalysis.py to create configs on-the-fly during submission. You may add a similar option in remoteAnalysis for your needs.