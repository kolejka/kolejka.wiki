**kolejka-foreman** is a command line program that you can use to fetch pending tasks from Kolejka Server, execute them, and submit results.
Basically, you want to run Kolejka Foreman on grid nodes.
Kolejka Foreman runs [workers](Worker) to execute tasks.

You run
```
sudo kolejka-foreman
```
to start an infinite loop of fetching, executing, and submitting results.
The tool accepts some command line options.
Options `--config-file`, and `--config` can be used to set [configuration](Configuration).
Options `--cpus`, `--memory`, `--pids`, `--network`, `--storage`, `--time` can be used to set execution limits.
Grid nodes should set those values to sensible values.
Option `--tags` can be used to specify tags for this instance.
Option `--auto-tags` can be used to enable automatic tagging if this instance -- automatically generated tags that describe hardware (like `cpu:intel` etc.) will be added.
You can use option `--temp` to specify the path for temporary folders needed during task execution.
Option `--interval` sets query interval, i.e. how often you want to ask Kolejka Server for new tasks.
Option `--concurency` sets the maximal number of workers to run in parallel.
