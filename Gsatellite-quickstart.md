## Install gsatellite ##

```
user@host:~$ mkdir -p tmp && cd tmp && wget -c https://github.com/fr4nk5ch31n3r/gsatellite/archive/master.tar.gz

user@host:~/tmp$ tar -xzf master.tar.gz

user@host:~/tmp$ cd gsatellite-master && ./install.sh
```

## Start up gsatellite launch control (gsatlc) ##

```
user@host:~/tmp/gsatellite-master$ gsatlcd --start
```

## Create job ##

```
user@host:~/tmp/gsatellite-master$ cd

user@host:~$ cat > gsat.job <<EOF
> #!/bin/bash
> sleep 20
> /bin/true
> exit
> EOF
```

## Submit jobs ##

```
user@host:~$ gqsub gsat.job
00000

user@host:~$ gqsub gsat.job
00001
```

## Get information about jobs ##

```
user@host:~$ gqstat
   job.state          job.id    job.execHost        job.name
------------    ------------    ------------    ------------
running         00000           host            gsat.job
queued          00001               	        gsat.job
```