Kolejka executables can read configuration from a configuration file.
Options `--config-file`, and `--config` can be used to set the location of a configuration file and choose one of the configs specified in a file.
If configuration file location is not specified, executables look for a file `kolejka.conf` in standard configuration locations:
- On linux:
  - `~/.config/kolejka/kolejka.conf`
  - `/etc/kolejka/kolejka.conf`
  - `/etc/xdg/kolejka/kolejka.conf`
- On windows:
  - `C:\Users\<username>\AppData\Local\kolejka\kolejka\kolejka.conf`
  - `C:\ProgramData\kolejka\kolejka\kolejka.conf`
- On mac os x:
  - `~/Library/Preferences/kolejka/kolejka.conf`
  - `/Library/Application Support/kolejka/kolejka.conf`

Example config file:
```ini
[default]
config=test
repository=kolejka

[test]
server=https://kolejka.matinf.uj.edu.pl/test/
username=test
password=tset

[dev]
server=http://localhost:8000/

[foreman]
cpus=8
pids=4096
memory=16G
time=10s
network=false
storage=8G
tags=dev
auto_tags=true
```

Command line options override settings from configuration files.
