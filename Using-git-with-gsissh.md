This is actually easier than you might assume. Given the fact that the `gsissh` options are compatible with `ssh` options, you only need to change the local `ssh` command to point to the `gsissh` command and to change the remote address (usually you just need to add the TCP port that is used by `gsisshd`)

## Prerequisites ##

  * valid GSI proxy certificate
  * local `gsissh` client tools
  * remote installation of `gsisshd`

## 