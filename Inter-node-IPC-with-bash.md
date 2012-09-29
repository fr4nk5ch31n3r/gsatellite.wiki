# Inter-node IPC with bash

## Introduction
Gsatellite uses a [bash library](https://github.com/fr4nk5ch31n3r/gsatellite/blob/master/lib/ipc/file.bashlib) that provides inter-node IPC when used on a shared file system like NFS. This library provides message boxes (similar to message queues) and send and receive functions.

## Usage

### Include the library
To enable bash programs to use this feature you have to source the library in the respective programs:

```bash
[...]
. $_LIB/ipc/file.bashlib
[...]
```

In addition you also need a directory shared between the hosts or cluster you want to operate on that will be the base directory for message boxes. This is defined by the variable `_MBOXES`. Hence add a definition of this variable:

```bash
[...]
readonly _MBOXES="$HOME/mboxes"

. $_LIB/ipc/file.bashlib
[...]
```

### Create message boxes
Each process needs its own message box, so create one per process:

```bash
[...]
_self="$$"
_inboxName="$_self.inbox"

#  create inbox
_inbox=$( ipc/file/createMsgBox "$_inboxName" )
[...]
```

By default this should use the own PID as first part of the name plus a '.' and an arbitrary string afterwards. The example above shows a convenient naming.