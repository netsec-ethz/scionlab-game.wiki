See [[Setting up the game infrastructure]] if you want to create a new environment from scratch instead of working with the one we already have.

During the game, we need to manage the **webserver** (which provides the front-end for users and calculates scores) and the **master** (which coordinates the execution of rounds).

In the following, I indicate with `(master)` or `(webserver)` where to run the commands. (The webserver commands, i.e. `scionlab.sh`, can actually be run from a remote machine, assuming that the environment variables are set up.)

The commands need to be run within the respective virtualenv: run `pipenv shell` in the `master/` and `webserver/` directory respectively, or prefix everything with `pipenv run`. Also make sure you've set up the environment variables: see `example.env` in `master/` and `webserver/`.

# Clearing the state / removing data from a previous run

```sh
(master)     $ rm buildbot-master/state.sqlite   # removes the buildbot database
(master)     $ buildbot upgrade buildbot-master  # prepares the buildbot database
(webserver)  $ rm -rf teams/ configs/ rounds/    # removes team data from webserver
```

# Starting a contest

```sh
(webserver)  $ python ./webserver.py           # run the webserver; run the rest in a new window
(webserver)  $ ./scionlab.sh manage signup     # enable signup
             # now users can sign up using: $ ./scionlab.sh signup username
(webserver)  $ ./scionlab.sh manage signup     # disable signup
(webserver)  $ ./scionlab.sh manage teams      # create the teams/ folder (holds team data)
(webserver)  $ ./scionlab.sh manage config     # generate the configs/ folder (holds round configs)
             # now users can submit their code by running: $ ./scionlab.sh submit myprog.py
(master)     $ buildbot start buildbot-master  # start the master => will start running rounds
```

# What if it's broken?

Check the Buildbot dashboard: accessible over HTTP on http://<master_machine>:8010/. If something isn't green, look at its logs to find out why.

Both the master and the webserver can be restarted in place without losing data:
```sh
(webserver)  kill webserver; $ python ./webserver
(master)     $ buildbot restart buildbot-master
```

# Stopping a contest

```
(master)     $ buildbot stop buildbot-master
(webserver)  kill webserver
```