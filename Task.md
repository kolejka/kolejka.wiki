Task specification

```json
{
    "id" : "str",
    "image" : "str",
    "requires" : [ "str", "..." ],
    "exclusive" : "bool",
    "limits" : {
        "cpus" : "int",
        "cpus_offset" : "int",
        "memory" : "mem",
        "network" : "bool",
        "pids" : "int",
        "storage" : "mem",
        "time" : "time"
    }
    "environment" : {
        "str" : "str",
        "..." : "..."
    }
    "args" : [ "str", "..." ],
    "stdin" : "str",
    "stdout" : "str",
    "stderr" : "str",
    "files" : {
        "str" : "file",
        "..." : "..."
    }
}
```
