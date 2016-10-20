This is sort of transcript for a [Shelr](http://shelr.tv/) video showing basic usage of gsatellite. The video was available [here](http://shelr.tv/records/50a8d9969660807dc7000184) but the shelr service is no longer available. Please read [Gsatellite explained](https://github.com/fr4nk5ch31n3r/gsatellite/wiki/Gsatellite-explained) for reference.

## GSATELLITE DEMO ##
This demo makes use of three hosts in total. There is one NFS server available:
* `nfs-server.asc`

There are two NFS client systems available:
* `nfs-client1.asc`
* `nfs-client2.asc`

***

## AVAILABLE GSATELLITE COMMANDS ##
We start by logging into one of the two NFS client systems. As gsatellite can do [_inter-node IPC_](https://github.com/fr4nk5ch31n3r/gsatellite/wiki/Inter-node-IPC-with-bash) it makes no difference to which system a user connects. But for this demo we assume the _gsatellite launch control_ (`gsatlc`) is running on `nfs-client2.asc` and the user logs into `nfs-client1.asc`.

```
$ ssh johndoe@nfs-client1
```

Users can access gsatellite via the _gsatellite controller_ (`gsatctl`):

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

`gsatctl` is a _multi-call script_, hence the main functions can also be used by short name links:

```
$ gq[TAB][TAB]
gqdel gqhold gqrls gqstat gqsub
```

People familiar with _OpenPBS_ will recognize that the names are designed to reflect the tools available there.

To get an overview of running or terminated jobs use `gqstat`:

```
$ gqstat
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00010           nfs-client2.asc succeed.job
finished        00011           nfs-client2.asc succeed.job
failed          00012           nfs-client2.asc fail.job
finished        00013           nfs-client2.asc succeed.job
```

As you can see, all of johndoe's jobs terminated already. Some finished (i.e. exited with `0`) and some failed (i.e. exited with `!0`). To keep things easy I've created two basic jobs for this demo:
* `succeed.job`

```
$ cat tmp/gsat_demo/succeed.job
#!/bin/bash

# always succeed

sleep 20

/bin/true

exit
```

...which sleeps 20s and always exits with `0`. And...
* `fail.job`

...which is basically the same script, but uses `/bin/false` to always exit with `1`.

****

## JOB SUBMISSION ##
To submit a job use `gqsub` and a prepared job script. But before submission let's do some cleanup:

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

`gqsub` (or `gsatctl --qsub <JOB>`) returns the job ID after the submission has finished. This ID is needed to interact with a submitted job.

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

```
$ gqstat
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00014           nfs-client2.asc succeed.job
failed          00015           nfs-client2.asc fail.job
```

As expected our second job exited with `!0` ( _failed_ state). By default `gsatlc` uses a _FIFO_ scheduler, hence submitted jobs will execute in the order of their submission (i.e. jobs with greater IDs will execute after jobs with smaller IDs). To see the FIFO scheduling in action we'll now submit multiple jobs in a row.

```
$ gqsub tmp/gsat_demo/succeed.job
00016
$ gqsub tmp/gsat_demo/succeed.job
00017
$ gqsub tmp/gsat_demo/succeed.job
00018
$ gqsub tmp/gsat_demo/succeed.job
00019
$ gqsub tmp/gsat_demo/fail.job
00020
$ gqsub tmp/gsat_demo/fail.job
00021
$ gqsub tmp/gsat_demo/fail.job
00022
$ gqsub tmp/gsat_demo/fail.job
00023
```

After issuing a `qqstat running` you'll see, that only one job is running at a time:

```
$ gqstat running                                                       
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
running         00018           nfs-client2.asc succeed.job
```

***

## MANIPULATE EXECUTION ORDER ##
The next job that will be executed after the current running job with ID `00020` is the one with ID `00021`. To change this, e.g. if we want to make sure a specific job will be executed now or next, we can put a _hold_ on a job using `gqhold`:

```
$ gqhold 00021
$ gqstat
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00014           nfs-client2.asc succeed.job
failed          00015           nfs-client2.asc fail.job
finished        00016           nfs-client2.asc succeed.job
finished        00017           nfs-client2.asc succeed.job
finished        00018           nfs-client2.asc succeed.job
finished        00019           nfs-client2.asc succeed.job
running         00020           nfs-client2.asc fail.job
held            00021                           fail.job
queued          00022                           fail.job
queued          00023                           fail.job
```

We can now wait until job `00022` has started and then remove the hold from `00021` with `gqrls`:

```
$ gqstat                                                               
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00014           nfs-client2.asc succeed.job
failed          00015           nfs-client2.asc fail.job
finished        00016           nfs-client2.asc succeed.job
finished        00017           nfs-client2.asc succeed.job
finished        00018           nfs-client2.asc succeed.job
finished        00019           nfs-client2.asc succeed.job
failed          00020           nfs-client2.asc fail.job
held            00021                           fail.job
running         00022                           fail.job
queued          00023                           fail.job

$ gqrls 00021

$ gqstat                                                               
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00014           nfs-client2.asc succeed.job
failed          00015           nfs-client2.asc fail.job
finished        00016           nfs-client2.asc succeed.job
finished        00017           nfs-client2.asc succeed.job
finished        00018           nfs-client2.asc succeed.job
finished        00019           nfs-client2.asc succeed.job
failed          00020           nfs-client2.asc fail.job
running         00021                           fail.job
failed          00022                           fail.job
queued          00023                           fail.job
```

Now after `00022` has finished, `00021` was started.

```
$ gqstat                                                               
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00014           nfs-client2.asc succeed.job
failed          00015           nfs-client2.asc fail.job
finished        00016           nfs-client2.asc succeed.job
finished        00017           nfs-client2.asc succeed.job
finished        00018           nfs-client2.asc succeed.job
finished        00019           nfs-client2.asc succeed.job
failed          00020           nfs-client2.asc fail.job
failed          00021           nfs-client2.asc fail.job
failed          00022           nfs-client2.asc fail.job
running         00023           nfs-client2.asc fail.job

$ gqstat                                                               
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00014           nfs-client2.asc succeed.job
failed          00015           nfs-client2.asc fail.job
finished        00016           nfs-client2.asc succeed.job
finished        00017           nfs-client2.asc succeed.job
finished        00018           nfs-client2.asc succeed.job
finished        00019           nfs-client2.asc succeed.job
failed          00020           nfs-client2.asc fail.job
failed          00021           nfs-client2.asc fail.job
failed          00022           nfs-client2.asc fail.job
running         00023           nfs-client2.asc fail.job

$ gqstat                                                               
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
finished        00014           nfs-client2.asc succeed.job
failed          00015           nfs-client2.asc fail.job
finished        00016           nfs-client2.asc succeed.job
finished        00017           nfs-client2.asc succeed.job
finished        00018           nfs-client2.asc succeed.job
finished        00019           nfs-client2.asc succeed.job
failed          00020           nfs-client2.asc fail.job
failed          00021           nfs-client2.asc fail.job
failed          00022           nfs-client2.asc fail.job
failed          00023           nfs-client2.asc fail.job
```

## END OF DEMO ##