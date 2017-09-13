## Install workflow submitter
The workflow submitter consists of HTCondor master and submitter that run in the flocking mode. Pegasus is installed on the HTCondor submitter. The workflow submitter flock workflow jobs to other HTCondor pools with available resources. 

To install the workflow submitter, follow the instructions on the main page to install the HTCondor master and submitter using Docker. To enable flocking, 
1. set `TCP_FORWARDING_HOST` in `condor_config.local.submitter` with the public/external IP address of the host,
2. set `FLOCK_TO` as a comma-separated list of HTCondor pool addresses where the workflow jobs will flock to, 
3. and remember to run `docker_run_htcondor.sh` with `-f`.
