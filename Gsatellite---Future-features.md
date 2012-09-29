# Gsatellite - Future features

## Using System V IPC for intra-node IPC
The currently used messaging system was designed with inter-node IPC in mind. It works on shared (inter-/intra-node IPC possible) file systems like NFS and non-shared file systems (only intra-node IPC possible) but 

## Notifications
Sending notifications by e.g. email like OpenPBS for job termination (`-m e`), begin of execution (`-m b`) or abort (`-m a`).
