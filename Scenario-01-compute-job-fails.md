## Overview

Compute job in error ([1999](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Dictionary#1999) message) => internal message in queue 8100 to write the submission script corresponding to this case in the data base. Then a message is placed in queue 8200 to dispatch this script to the Computing Center.

## Detection

When a message type 1999 arrives, the platform writes an entry in the supervision database table(s) and places a message (8100) in the superviseur queue. 

## Script Generation

Concatenation of templates [fail.txt](https://github.com/Prodiguer/prodiguer-superviseur/blob/master/superviseur/templates/fail.txt) and [computing.txt](https://github.com/Prodiguer/prodiguer-superviseur/blob/master/superviseur/templates/computing.txt). 

The script will use the libIGCM/clean_month.job script to relaunch the main job to run again the last period (if the error occurred before the packs have been created).