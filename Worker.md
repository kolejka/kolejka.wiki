**kolejka-worker** is a command line program that you can use to execute a single Kolejka Task.
The task is executed locally on your computer.
There are two modes of execution:

1. Execute. You run
```
kolejka-worker execute TASK_PATH RESULT_PATH
```
to execute the task in folder `TASK_PATH` and get the result in folder `RESULT_PATH`.
This mode uses `docker` to run the task in a container.
The tool accepts some command line options.
Options `--cpus`, `--memory`, `--pids`, `--network`, `--storage`, `--time` can be used to override task limits.
You can use option `--temp` to specify the path for temporary folders needed during task execution.
You shouldn't use option `--consume` unless you know what you're doing.
It's going to destroy your task.

2. Stage2. You run
```
kolejka-worker stage2 TASK_PATH RESULT_PATH
```
to execute the task in folder `TASK_PATH` and get the result in folder `RESULT_PATH`.
The difference is that in this mode you're executing the task in your operating system without docker container.
This is generally not a good idea, and should be used only for task debugging.
The tool accepts some command line options.
Options `--cpus`, `--memory`, `--pids` can be used to override task limits.
You shouldn't use option `--consume` unless you know what you're doing.
It's going to destroy your task.
