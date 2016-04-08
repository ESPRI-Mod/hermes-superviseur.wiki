## Overview

TODO

## Detection

Each time either a compute or post-processing job starts the Prodiguer platform receives a notification.  The notification information includes the delay in seconds after which the job is considered to be late.  The Prodiguer platform places a **delayed** message (8000) upon the superviseur message queue, this delayed message does not appear in the queue until the specified time period has passed.  When this message finally appears in the queue the Prodiguer platform verifies that the job is indeed late.  If the job was late then the platform writes an entry in the supervision database table(s) and places a message (8100) in the superviseur queue.  

## Script Generation

Concatenation of templates [late.txt](https://github.com/Prodiguer/prodiguer-superviseur/blob/master/superviseur/templates/late.txt) and [computing.txt](https://github.com/Prodiguer/prodiguer-superviseur/blob/master/superviseur/templates/computing.txt).

When the script is launched at the HPC, it will check if the job is still "alive" (= "false positive"). If not, it will use the libIGCM/clean_month.job script to relaunch the main job to run again the last period (if the error occurred before the packs have been created).
At IDRIS, a late job can have the following status : R (running), C (complete) or H (hold).