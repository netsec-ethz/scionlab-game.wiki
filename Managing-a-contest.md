Quick reference for how to run a contest.

See [[Setting up the contest infrastructure]] if you want to create a new environment from scratch instead of working with the one we already have.

TODO explain this:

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