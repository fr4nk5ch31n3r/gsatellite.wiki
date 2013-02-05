This is sort of transcript for a [Shelr](http://shelr.tv/) video showing automatic restart of failed jobs by gsatellite. The video will be available soon. Please read [Gsatellite explained](https://github.com/fr4nk5ch31n3r/gsatellite/wiki/Gsatellite-explained) for reference.

## GSATELLITE DEMO ##
This demo makes use of five hosts in total. There is one NFS server available:
* `nfs-server.asc`

There are two NFS client systems available:
* `nfs-client1.asc`
* `nfs-client2.asc`

There are two GridFTP servers available:
* `gridftp.omicron.jupiter`
* `gridftp.omicron.neptune`

***

We start by logging into one of the two NFS client systems. As gsatellite can do [_inter-node IPC_](https://github.com/fr4nk5ch31n3r/gsatellite/wiki/Inter-node-IPC-with-bash) it makes no difference to which system a user connects. But for this demo we assume the _gsatellite launch control_ (`gsatlc`) is running on `nfs-client1.asc` and the user logs into `nfs-client2.asc`.

```
$ ssh johndoe@nfs-client2
```

For this demo I use three basic jobs:
* The already known (see demo01) `succeed.job`
* A gtransfer job `gt_job.job`
```
johndoe@nfs-client2:~/tmp/gsat_tests$ cat gt_job.job
#!/bin/bash
#GSAT -T gtransfer

gt --guc-max-retries 0 --gt-max-retries 0 -s gsiftp://gridftp.omicron.jupiter:2811/mnt/scratch/johndoe/32x32MB/* -d gsiftp://gridftp.omicron.neptune:2811/mnt/scratch/johndoe/32x32MB/
```
* A gtransfer job using a nonexistent option (`-t`) `gt_job__wrong_usage.job`
```
johndoe@nfs-client2:~/tmp/gsat_tests$ cat gt_job__wrong_usage.job 
#!/bin/bash
#GSAT -T gtransfer

gt -s gsiftp://gridftp.omicron.jupiter:2811/mnt/scratch/johndoe/32x32MB/* -t gsiftp://gridftp.omicron.neptune:2811/mnt/scratch/johndoe/32x32MB/
```

Let's start with all old gsatellite jobs removed:
```
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
```

Then submit the following jobs:
```
johndoe@nfs-client2:~/tmp/gsat_tests$ gqsub succeed.job 
00064
johndoe@nfs-client2:~/tmp/gsat_tests$ gqsub succeed.job 
00065
johndoe@nfs-client2:~/tmp/gsat_tests$ gqsub gt_job.job
00066
johndoe@nfs-client2:~/tmp/gsat_tests$ gqsub succeed.job 
00067
johndoe@nfs-client2:~/tmp/gsat_tests$ gqsub succeed.job 
00068
johndoe@nfs-client2:~/tmp/gsat_tests$ gqsub succeed.job 
00069
johndoe@nfs-client2:~/tmp/gsat_tests$ gqsub succeed.job 
00070
```

The first job's already `finished` and the second is in `running` state:
```
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
running     	00065       	nfs-client1.asc	succeed.job 
queued      	00066       	            	gt_job.job  
queued      	00067       	            	succeed.job 
queued      	00068       	            	succeed.job 
queued      	00069       	            	succeed.job 
queued      	00070       	            	succeed.job 
```

Let's wait until the gtransfer job is started:
```
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
finished    	00065       	nfs-client1.asc	succeed.job 
running     	00066       	nfs-client1.asc	gt_job.job  
queued      	00067       	            	succeed.job 
queued      	00068       	            	succeed.job 
queued      	00069       	            	succeed.job 
queued      	00070       	            	succeed.job 
```

Now to simulate a failed transfer, the easiest way is to simply kill the `globus-url-copy` (guc) process started by `tgftp` on gtransfer's command. Let's log into `nfs-client1.asc` - where the gtransfer job is actually running -
and kill guc:

```
johndoe@nfs-client2:~/tmp/gsat_tests$ ssh johndoe@nfs-client1
johndoe@nfs-client1:~/$ cd  ~/.gsatellite/gschedule/jobs
johndoe@nfs-client1:~/.gsatellite/gschedule/jobs$ killall globus-url-copy
```

Back on `nfs-client2.asc` `gqstat` gives the following output:
```
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
finished    	00065       	nfs-client1.asc	succeed.job 
queued      	00066       	nfs-client1.asc	gt_job.job  
running     	00067       	nfs-client1.asc	succeed.job 
queued      	00068       	            	succeed.job 
queued      	00069       	            	succeed.job 
queued      	00070       	            	succeed.job 
```

What has happened? Actually `gsatlc` has detected (by evaluating the exit value), that the gtransfer job failed temporarily (i.e. it can be restarted). The procedure for a job restart due to a temporary error, is to block the failed job from execution (i.e. put a hold on the job), start the next job and then unblock the failed job from execution (i.e. release a hold on the job). Hence the gtransfer job (with job id `00066`) is in state `queued` and the following job is in state `running` currently.

```
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
finished    	00065       	nfs-client1.asc	succeed.job 
running     	00066       	nfs-client1.asc	gt_job.job  
finished    	00067       	nfs-client1.asc	succeed.job 
queued      	00068       	            	succeed.job 
queued      	00069       	            	succeed.job 
queued      	00070       	            	succeed.job 
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
finished    	00065       	nfs-client1.asc	succeed.job 
queued      	00066       	nfs-client1.asc	gt_job.job  
finished    	00067       	nfs-client1.asc	succeed.job 
running     	00068       	            	succeed.job 
queued      	00069       	            	succeed.job 
queued      	00070       	            	succeed.job 
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
finished    	00065       	nfs-client1.asc	succeed.job 
running     	00066       	nfs-client1.asc	gt_job.job  
finished    	00067       	nfs-client1.asc	succeed.job 
finished    	00068       	            	succeed.job 
queued      	00069       	            	succeed.job 
queued      	00070       	            	succeed.job 
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
finished    	00065       	nfs-client1.asc	succeed.job 
queued      	00066       	nfs-client1.asc	gt_job.job  
finished    	00067       	nfs-client1.asc	succeed.job 
finished    	00068       	            	succeed.job 
running     	00069       	            	succeed.job 
queued      	00070       	            	succeed.job 
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
finished    	00065       	nfs-client1.asc	succeed.job 
running     	00066       	nfs-client1.asc	gt_job.job  
finished    	00067       	nfs-client1.asc	succeed.job 
finished    	00068       	nfs-client1.asc	succeed.job 
finished    	00069       	nfs-client1.asc	succeed.job 
queued      	00070       	            	succeed.job 
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
finished    	00065       	nfs-client1.asc	succeed.job 
failed      	00066       	nfs-client1.asc	gt_job.job  
finished    	00067       	nfs-client1.asc	succeed.job 
finished    	00068       	nfs-client1.asc	succeed.job 
finished    	00069       	nfs-client1.asc	succeed.job 
running     	00070       	            	succeed.job 
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
finished    	00065       	nfs-client1.asc	succeed.job 
failed      	00066       	nfs-client1.asc	gt_job.job  
finished    	00067       	nfs-client1.asc	succeed.job 
finished    	00068       	nfs-client1.asc	succeed.job 
finished    	00069       	nfs-client1.asc	succeed.job 
finished    	00070       	nfs-client1.asc	succeed.job
```


```
johndoe@nfs-client1:~/.gsatellite/gschedule/jobs$ killall globus-url-copy
johndoe@nfs-client1:~/.gsatellite/gschedule/jobs$ cat 00066.d/job.restarts 
1
johndoe@nfs-client1:~/.gsatellite/gschedule/jobs$ killall globus-url-copy
johndoe@nfs-client1:~/.gsatellite/gschedule/jobs$ cat 00066.d/job.restarts 
2
johndoe@nfs-client1:~/.gsatellite/gschedule/jobs$ killall globus-url-copy
johndoe@nfs-client1:~/.gsatellite/gschedule/jobs$ cat 00066.d/job.restarts 
3
johndoe@nfs-client1:~/.gsatellite/gschedule/jobs$ killall globus-url-copy
johndoe@nfs-client1:~/.gsatellite/gschedule/jobs$ cat 00066.d/job.restarts 
3
```