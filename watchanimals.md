### Watchdog

Default loops over all crab_* folders in current dir. If the samples are finished they are written to our database! The number of events is parsed from the crab.log files so if the log file is corrupt perhaps don't create a entry.

### Watchfrog

Displays the status in a curses gui, resubmission sometimes works :-)

### General job watching

Crab3 resubmits most of the files automatically!!
A nice overview of your jobs is at the [glidemon page](http://glidemon.web.cern.ch/glidemon/users.php?type=crab3).

In some cases crab3 sets its own python version, be sure to set up cmssw when using the animals.
