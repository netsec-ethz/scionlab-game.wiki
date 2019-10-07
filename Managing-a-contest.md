Quick reference for how to run a contest.

# Setup:
This is already done on the prod machines, so you can skip this if you're only touching that.

1. Clone this repo on the master machine.
2. Create the infrastructure files, which list the source and sink machines.
   * We currently create these files from the Ansible inventory of machines:
     1. clone the SCIONLab Ansible repo
     2. run `./master/ansible-inv-to-infrastructure.py < path/to/scionlab/ansible/inventories/viscon`
     3. copy `{src,dst}_addr.csv` to `webserver/infrastructure/` and `worker_to_ssh.csv` to `master/`.
   * Some details about those files:
     * The webserver needs `src_addr.csv` and `dst_addr.csv`. These list the SCION addresses of source (i.e. player) and destination (i.e. sink) machines, together with how many bytes people should be expected to transfer from/to that machine (the actual task will be the minimum of the two numbers).
     * Buildbot needs `worker_to_ssh.csv` (it actually only uses the first two columns, i.e. worker names and SCION addresses).
4. Create the Buildbot master
   * `cd master; pipenv sync; pipenv run buildbot create-master buildbot-master`
3. Create and start the Buildbot workers
   * An included helper script can automate worker management by running SSH commands on the machines listed in `worker_to_ssh.csv`: see `master/manage_workers.py --help`. It can also create local rather than remote workers for testing.

# Running a contest

```
(master)     buildbot stop buildbot-master
(master)     rm buildbot-master/state.sqlite
(master)     buildbot upgrade buildbot-master
(webserver)  python ./webserver.py
(webs-shell) ./scionlab.sh manage signup
>>>          ./scionlab.sh signup kamila
(webs-shell) ./scionlab.sh manage signup
(webs-shell) ./scionlab.sh manage teams
(webs-shell) ./scionlab.sh manage config
(master)     buildbot start buildbot-master
>>>          ./scionlab.sh submit thingy.py
```