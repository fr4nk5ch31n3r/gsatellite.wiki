# Gsatellite - Future features

## Using System V IPC for intra-node IPC
The currently used messaging system for gsatellite was designed with inter-node IPC in mind. It works on shared (inter-/intra-node IPC possible) file systems like NFS and non-shared file systems (only intra-node IPC possible). But if gsatellite is only used on a single machine the ability for inter-node IPC is not needed. Therefore different (and maybe better performing) mechanisms could be used in such a setup.

System V IPC message queues look like a perfect alternative. [The Linux Programmer's Guide](http://tldp.org/LDP/lpg/lpg.html) provides a good [introduction](http://tldp.org/LDP/lpg/node27.html) to SysV IPC message queues and also the [source code](http://tldp.org/LDP/lpg/node45.html) for a small tool that can be used from the shell to access these facilities.

## Notifications
Sending notifications by e.g. email like OpenPBS for job termination (`-m e`), begin of execution (`-m b`) or abort (`-m a`) could be a nice feature. Could be realized by specific service hooks in gsatlc.

## Export specific environment
Enable special environment variables (e.g. a variable containing the job id, etc.) to the shell that executes the job.