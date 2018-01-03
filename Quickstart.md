If you want to take **kolejka** for a quick test drive, then follow these instructions.

1. Create a python environment.
  * Install `venv` module for python:
```sh
sudo apt-get install python3-venv
```
  * Create python virtual environment. We will be using folder `kolejka-test` for that:
```sh
python3 -m venv kolejka-test
source kolejka-test/bin/activate
```
2. Install Client.
  * While in virtual environment (`source kolejka-test/bin/activate`):
```sh
pip install KolejkaClient
```
3. Configure Client.
  * Create and edit file `kolejka-test/kolejka.conf`:
```ini
[default]
config=test
repository=kolejka
username=test
password=tset
[test]
server=https://kolejka.matinf.uj.edu.pl/test/
[dev]
server=http://localhost:8000/
[matinf.uj.edu.pl]
server=https://kolejka.matinf.uj.edu.pl/kolejka/
username=real
password=laer
```
4. Write a sample task.
  * Create directory `sample` and edit `sample/kolejka_test.json`:
```json
{
    "image"  : "ubuntu:xenial",
    "args"   : [ "uname" ],
    "limits" : {
        "memory" : "64M",
        "cpus"   : 1,
        "pids"   : 16,
        "time"   : "1s"
    },
    "stdout" : "console.txt"
}
```
5. Run the task.
  * While in virtual environment (`source kolejka-test/bin/activate`):
```sh
kolejka-client --config-file kolejka-test/kolejka.conf execute sample sample-result
```
  * Wait for the command to end.
  * If everything went right, you can now inspect file `sample-result/console.txt` which contains the console output of the executed command.
  * Some details about the execution can be found in `sample-result/kolejka_result.json`
6. Write more tasks. Consult [specification](https://github.com/kolejka/kolejka/wiki/Task) for all the features.
7. You can execute tasks on your own computer.
  * Install docker. See [instructions](https://www.docker.com/community-edition). For ubuntu xenial, run:
```sh
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu xenial stable"
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key 7EA0A9C3F273FCD8
sudo apt-get install docker-ce
```
  * While in virtual environment (`source kolejka-test/bin/activate`):
```sh
pip install KolejkaWorker
```
```sh
sudo kolejka-observer --detach
```
```sh
kolejka-worker execute sample sample-result-local
```
