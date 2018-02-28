Task specification

```json
{
    "id" : "str",
    "image" : "str",
    "files" : {
        "str" : "file",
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
        "time" : "time"
    },
    "collect" : [
        {
            "glob" : "str",
            "strip" : "int",
            "prefix" : "str"
        }, "..."
    ]
}
```

