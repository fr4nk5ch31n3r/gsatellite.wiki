```
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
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
johndoe@nfs-client2:~/tmp/gsat_tests$ gqstat
   job.state	      job.id	job.execHost	    job.name
------------	------------	------------	------------
finished    	00064       	nfs-client1.asc	succeed.job 
finished    	00065       	nfs-client1.asc	succeed.job 
running     	00066       	            	gt_job.job  
queued      	00067       	            	succeed.job 
queued      	00068       	            	succeed.job 
queued      	00069       	            	succeed.job 
queued      	00070       	            	succeed.job 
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