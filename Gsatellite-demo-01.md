This is sort of transcript for a Shelr video showing basic usage of gsatellite. The video is available [here](http://shelr.tv/records/50a8d9969660807dc7000184).

## GSATELLITE DEMO ##
This demo makes use of three hosts in total. There is one NFS server available:
* nfs-server.asc

There are two NFS client systems available:
* nfs-client1.asc
* nfs-client2.asc

***

## AVAILABLE GSATELLITE COMMANDS ##
We start by logging into one of the two NFS client systems. As gsatellite can do inter-node IPC it makes no difference to which system a user connects. But for this demo we assume the gsatellite launch control (gsatlc) is running on nfs-client2.asc and the user logs into nfs-client1.asc.

```
$ ssh johndoe@nfs-client1
```

Users can access gsatellite via the gsatellite controller (gsatctl):

```
$ gsatctl

usage: gsatctl [--help]
       gsatctl --qsub jobFile
       gsatctl --qhold jobId
       gsatctl --qrls jobId
       gsatctl --qdel jobId
       gsatctl --qstat [jobState]

--help gives more information
 
```

Gsatctl is a multi-call script, hence the main functions can also be used by short name links:

```
$ gq[TAB][TAB]
gqdel gqhold gqrls gqstat gqsub
```

People familiar with OpenPBS will recognize that the names are designed to reflect the tools available there.

To get an overview of running or terminated jobs use gqstat:

```
$ gqstat
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00010           nfs-client2.asc succeed.job
finished        00011           nfs-client2.asc succeed.job
failed          00012           nfs-client2.asc fail.job
finished        00013           nfs-client2.asc succeed.job
```

As you can see, all of johndoe's jobs terminated already. Some finished (i.e. exited with 0) and some failed (i.e. exited with !0). To keep things easy I've created two basic jobs for this demo:
* succeed.job

```
$ cat tmp/gsat_demo/succeed.job
#!/bin/bash

# always succeed

sleep 20

/bin/true

exit
```

...which sleeps 20s and always exits with 0. And...
* fail.job

...which is basically the same script, but uses /bin/false to always exit with 1.

****

## JOB SUBMISSION ##
To submit a job use gqsub and a prepared job script. But before submission let's do some cleanup:

```
$ gqstat
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00010           nfs-client2.asc succeed.job
finished        00011           nfs-client2.asc succeed.job
failed          00012           nfs-client2.asc fail.job
finished        00013           nfs-client2.asc succeed.job

$ gqdel 00010
$ gqdel 00012
$ gqstat
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00011           nfs-client2.asc succeed.job
finished        00013           nfs-client2.asc succeed.job

$ gqdel 00011
$ gqdel 00013
$ gqstat
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
```

Let's submit two jobs now:

```
$ gqsub tmp/gsat_demo/succeed.job
00014
```

Gqsub (or "gsatctl --qsub <JOB>") returns the job ID after the submission has finished. This ID is needed to interact with a submitted job.

```
$ gqsub tmp/gsat_demo/fail.job
00015
```

Now let's check what's currently running:

```
$ gqstat
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00014           nfs-client2.asc succeed.job
running         00015           nfs-client2.asc fail.job
```

The first job has already terminated and exited with `0` ( _finished_ state). Our second job is currently in the _running_ state. Let's wait some time for it to terminate. Later there will be an additional functionality available that provides a tool (`gqwait`) that will block until a job identified by its ID has
terminated.

