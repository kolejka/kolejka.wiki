Kolejka Observer is a system daemon that provides basic cgroups limiting/accounting to all processes in the system.
Clients communicate with Observer using JSON HTTP queries over a unix socket (default location is `/var/run/kolejka/observer/socket`).
In particular, if this socket is forwarded to a docker container, processes runing inside the container can use cgroups for limiting and accounting.
Kolejka Worker forwards the socket inside the docker container in order to gather stats and limit resources used by the task execution.

Kolejka Observer handles the following operations:

* `open` - creates a new session and returns `session_id` and `secret`. This operation creates new folders in cgroups hierarchy.
Example:
```
POST /open HTTP/1.0
Content-Type: application/json; charset=utf-8
Content-Length: 2

{}
```

```
HTTP/1.0 200 OK
Content-Type: application/json; charset=utf-8
Content-Length: 137

{
    "session_id" : "793a6dfe19c145c6ad2288824bff6f12",
    "secret" : "32a125046bb443bd8ed53e2590bc4ceb44d175df"
    "status" : "ok"
}
```

* `attach` - moves the calling process to cgroups corresponding to the session.
```
POST /attach
{
    "session_id" : "793a6dfe19c145c6ad2288824bff6f12",
    "secret" : "32a125046bb443bd8ed53e2590bc4ceb44d175df"
}
```
```
{
    "status" : "ok"
}
```

* `limits` - applies limits to the cgroups corresponding to the session. Currently, cpus, pids, and memory can be limited.
```
POST /limits
{
    "session_id" : "793a6dfe19c145c6ad2288824bff6f12",
    "secret" : "32a125046bb443bd8ed53e2590bc4ceb44d175df",
    "limits" : {
        "cpus" : 1,
        "cpus_offset" : 1,
        "pids" : 16,
        "memory" : "256M",
    }
}
```
```
{
    "status" : "ok"
}
* `stats` - returns avaialable usage statistics for the session.
* `freeze` - freezes execution of processes in the session.
* `thaw` - unfreezes execution of processes in the session.
* `kill` - kills all the processes in the session.
* `close` - moves all the process in the session to parent cgroups and removes folders from cgroups hierarchy. No further operations on a session are possible. 
