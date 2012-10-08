# Gsatellite - Future features / ideas

## Using System V IPC for intra-node IPC
The currently used messaging system for gsatellite was designed with inter-node IPC in mind. It works on shared (inter-/intra-node IPC possible) file systems like NFS and non-shared file systems (only intra-node IPC possible). But if gsatellite is only used on a single machine the ability for inter-node IPC is not needed. Therefore different (and maybe better performing) mechanisms could be used in such a setup.

System V IPC message queues look like a perfect alternative. [The Linux Programmer's Guide](http://tldp.org/LDP/lpg/lpg.html) provides a good [introduction](http://tldp.org/LDP/lpg/node27.html) to SysV IPC message queues and also the [source code](http://tldp.org/LDP/lpg/node45.html) for a small tool that can be used from the shell to access these facilities.

## Notifications
Sending notifications by e.g. email like OpenPBS/Torque for job termination (`-m e`), begin of execution (`-m b`) or abort (`-m a`) could be a nice feature. 

### Implementation

This could be implemented by specific service hooks in `gsatlc`. E.g. `gsatlc` could call an `onEvent()` function and provide the event and other information (like job id, job exit value, etc.).

Exemplary `onEvent()` function:

```shell
gsatlc/onEvent()
{
        local _event="$1"
        #  info or env vars provided by gsatlc
        local _info="$2"

        #  call user or system provided scripts from service dir named after the triggered event
        for _systemScript in [...]/services/on${_event}/*; do
                if [[ -x "$_systemScript" && -r "$_systemScript" ]]; then
                        "$_systemScript" &
                fi
        done
        for _userScript in [...]/.gsatellite/services/on${_event}/*; do
                if [[ -x "$_userScript" && -r "$_userScript" ]]; then
                        "$_userScript" &
                fi
        done

        return
}
```

Environment vars to be exported could maybe prepared in a file. The `onEvent` function would then just source this file before starting to execute the service scripts.

### Notify users if GSI proxy certificates are going to expire soon

A background process could wake up gsatlc before a used GSI proxy certificate expires. Gsatlc could then notify a user to extend the lifetime of the used proxy certificate:

1. get the lifetime of the proxy certificate in seconds
1. substract 1 hour (3600s) and fork a background process that sleeps for the remaining time in seconds
1. after the time is up, the background process sends a message to gsatlc and wakes it with SIGCONT
1. gsatlc sends a message to the user (and hopes for the best ;)

## Small file stage in/out

Small files could be staged in/out by gqsub. The file size could be checked and a user could
be notified, if the file size exceeds certain limits. A use case for small file stage in/out
would be tgftp batch files for batch tests.

## Export specific environment
Enable special environment variables (e.g. a variable containing the job id, etc.) to the shell that executes the job.