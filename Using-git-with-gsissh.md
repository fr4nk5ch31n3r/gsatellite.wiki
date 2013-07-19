This is actually easier than you might assume. Given the fact that the `gsissh` options are compatible with `ssh` options, you only need to change the local `ssh` command to point to the `gsissh` command and to change the remote address (usually you only need to add the TCP port that is used by `gsisshd`)

## Prerequisites ##

  * valid GSI proxy certificate
  * local `gsissh` client tools
  * remote installation of `gsisshd`

## Create remote repository ##

Create your remote repository with your method of choice (e.g. clone from GitHub, untar tarball of your local repository, etc.) and copy the path to your repository, e.g.:

`home/user/git-projects/gsatellite`

##  ##

Depending on your remote server's address, the full remote string is something like 
