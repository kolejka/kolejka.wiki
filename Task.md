Task specification

```json
{
    "id" : "str",
    "image" : "str",
    "files" : {
        "str" : {
            "path" : "str",
            "reference" : "str"
        },
        "..." : "..."
    },
    "args" : [ "str", "..." ],
    "environment" : {
        "str" : "str",
        "..." : "..."
    },
    "stdin" : "str",
    "stdout" : "str",
    "stderr" : "str",
    "requires" : [ "str", "..." ],
    "exclusive" : "bool",
    "limits" : {
        "cpus" : "int",
        "cpus_offset" : "int",
        "memory" : "mem",
        "network" : "bool",
        "pids" : "int",
        "storage" : "mem",
        "image" : "mem",
        "workspace" : "mem",
        "time" : "time"
    },
    "collect" : [
        {
            "glob" : "str",
            "strip" : "int",
            "prefix" : "str"
        },
        "..."
    ],
    "callback_url" : "str"
}
```

`id` is anything you like.
When you submit task to kolejka server, it is going to get a new id anyway.

`image` is the name of `docker` image that is used for the execution.
You can use any image you like, but you should keep in mind, that some basic linux tools (like `sh`, `find`, `which`) must be operational inside the container.
Kolejka server may limit your choices.

`files` is a list of files that should be included in the execution environment.
Each file may specify a `path` (from which the file should be copied), or a `reference` (if it is stored on kolejka server).

`args` is a command to run.

`environment` is a set of ENV variables to set.

`stdin` is the path to a file that should be redirected as standard input for the command.

`stdout` / `stderr` is the path to a file that should contain the standard output / error of the command.
If set, these files will be included in the result.

`requires` is a list of tags that a foreman needs to provide to run the task.

When task is `exclusive` then foreman can't schedule other tasks simultaneously.

`limits` defines various resource limits for the task.
These limits may be further decreased by kolejka server.
- `cpus` limits the number of cores used by the task
- `cpus_offset` defines which cores are used (this will be set by a foreman to schedule tasks simultaneously)
- `memory` limits the ammount of RAM used (in bytes)
- `network`: if set to `no`, the container will not be connected to the network
- `pids` limits the number of pids used
- `storage` limits the ammount of disk space used in the container file system (in bytes)
- `image` limits the size of the docker image used (in bytes)
- `workspace` limits the ammount of disk space used in the work directory (this is a separate file system) (in bytes)
- `time` limits execution real time (in seconds)

`collect` is a list of files that should be collected after execution into the result.
Each element of the list specifies:
- `glob` is a shell glob that selects files to collect
- `strip` is the number of leading folders to strip from the file name
- `prefix` is the folder into which matching files are put

For example, `{ "glob" : "result/**", "strip" : 2, "prefix" : "res" }` will collect file from the path `result/a/b.txt` in the container and store it in the file `res/b.txt` in the result.

`callback_url` is a url that gets a callback from server upon getting a result for the task.
Server sends a http or https POST request to the specified callback url.
The content of the request is a json dictionary with task specification in the key `task`, and result specification in the key `result`.
