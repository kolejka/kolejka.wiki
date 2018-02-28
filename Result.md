Result specification

```json
{
    "id" : "str",
    "result" : "int",
    "files" : {
        "str" : {
            "path" : "str",
            "reference" : "str"
        },
        "..." : "..."
    },
    "stdout" : "str",
    "stderr" : "str",
    "tags" : [ "str", "..." ],
    "stats" : {
        "cpus" : {
            "*" : {
                "usage" : "time",
                "user" : "time",
                "system" : "time"
            }
            "0" : { "..." : "..." },
            "..." : "..."
        },
        "memory" : {
            "max_usage" : "mem",
            "failures" : "int"
        },
        "pids" : {
            "max_usage" : "int",
            "failures" : "int"
        },
        "time" : "time"
    },
    "limits" : {
        "cpus" : "int",
        "cpus_offset" : "int",
        "memory" : "mem",
        "network" : "bool",
        "pids" : "int",
        "storage" : "mem",
        "time" : "time"
    }
}
```

