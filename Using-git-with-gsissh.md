This is actually easier than you might assume. Given the fact that the `gsissh` options are compatible with `ssh` options, you only need to change the local `ssh` command to point to the `gsissh` command and to change the remote address (usually you only need to add the TCP port (usually `2222`) that is used by `gsisshd`)

## Prerequisites ##

  * valid GSI proxy certificate
  * local `gsissh` client tools
  * remote installation of `gsisshd`

## Create remote repository ##

Create your remote repository with your method of choice (e.g. clone from GitHub, untar tarball of your local repository, etc.) and remember the path to your repository, e.g.:

`home/user/git-projects/gsatellite`

## Make use of the remote repository (push, pull, etc.) ##

Depending on your remote server's address, the full remote string is something like:

`ssh://user@host.domain.tld:2222/~/git-projects/gsatellite`

You can now add this string as remote address or use `git clone` and the string to clone this dir locally (which will include the remote address automatically for the local repo). To avoid a permanent change for the `ssh` command (e.g. by creating a link to the `gsissh` binary named `ssh` in `$HOME/bin`) you can use the `GIT_SSH` environment variable instead:

```shell
$ GIT_SSH=/usr/bin/gsissh git clone ssh://user@host.domain.tld:2222/~/git-projects/gsatellite
Cloning into gsatellite...
remote: Counting objects: 445, done.
remote: Compressing objects: 100% (186/186), done.
remote: Total 445 (delta 234), reused 445 (delta 234)
Receiving objects: 100% (445/445), 187.93 KiB, done.
Resolving deltas: 100% (234/234), done.
```

List remote addresses:

```shell
$ git remote -v
origin	ssh://user@host.domain.tld:2222/~/git-projects/gsatellite (fetch)
origin	ssh://user@host.domain.tld:2222/~/git-projects/gsatellite (push)
```

Show status:

```shell
$ git status
# On branch master
nothing to commit (working directory clean)
```

If you use the `GIT_SSH` environment variable with `git pull [origin master]` and `git push [origin master]` you can use your remote repository available via `gsissh` just like any other repository available via `ssh`.
