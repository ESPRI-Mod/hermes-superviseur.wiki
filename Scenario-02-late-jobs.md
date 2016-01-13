## Overview

TODO

## Detection

Each time either a compute or post-processing job starts the Prodiguer platform receives a notification.  The notification information includes the delay in seconds after which the job is considered to be late.  The Prodiguer platform places a **delayed** message (8000) upon the superviseur message queue, this delayed message does not appear in the queue until the specified time period has passed.  When this message finally appears in the queue the Prodiguer platform verifies that the job is indeed late.  If the job was late then the platform writes an entry in the supervision database table(s) and places a message (8100) in the superviseur queue.  

## Script Generation

TODO