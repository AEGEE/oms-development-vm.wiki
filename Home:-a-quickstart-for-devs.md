## Development environment

First things first: you are going to develop on your own virtual environment, that you take from the VM hosted at:

https://github.com/aegee/oms-development-vm

The machine will automatically set up the packages, and even clone the two main repositories: 

https://github.com/AEGEE/oms-core

https://github.com/AEGEE/oms-profiles-module

although it will *not* start the services: “node server.js &” should be invoked manually on each folder - perhaps using a terminal multiplexer. This is good for checking console.log output, since logging has to be improved (it is one of the issues)

More on these repositories in a moment.

# In short, how to start?
As per described here: https://github.com/AEGEE/oms-development-vm/blob/master/README.md

`git clone --recursive git@github.com:<your fork>/oms-development-vm.git -b dev `

`vagrant up`

The machine will provision

Unfortunately due to a bug of npm package “forever” the upscript does not work, so you will have to run:

`vagrant ssh`

`cd /srv/oms-core/lib && node server.js &`

`cd /srv/oms-profiles-module/lib && node server.js &`

The machine is working fine, and the server is listening at localhost:8081

## Git conventions

You are going to use this branching model when doing changes to the repository:

http://nvie.com/posts/a-successful-git-branching-model/

You will submit a pull request to the main repository (either AEGEE/oms-core or AEGEE/oms-profiles-module).

Please follow/use/contribute to the issue trackers


## Development methods

Please use test driven development (TDD). So far a proper testing structure is not present yet, but I am going to implement it soon. Therefore, since it takes only 10% of the time but saves 60-70% of the time later, use TDD. You are free to discuss with me your strategy, and you can have mostly decision power on that.

## Repositories explanation

The first mentioned (“core”) is the service provider, the second is the consumer. The service provided is a simple “user handling”: saving and retrieving from the database. The backend database is LDAP. Probably you will not need to touch oms-core, but if so you are free to do that and most importantly free to contact me. However I believe that most of your interactions will be on the second repository (“profiles-module”), which contains both the “back-end” (of the service consumer) and the “front-end”.

## Service functioning

As of right now, the profiles module will request a token (JWT signed) to the core. This allows the core to trust the API call made, for instance, to the registration endpoint, and it allows even unauthenticated users to use the service.

Authentication for the users does not influence above mentioned tokens or mechanism: it is processed using passport.js library with the strategy “LDAP” (i.e. direct database access)

Find some example users and password here, or register some yourselves: https://github.com/AEGEE/oms-core/blob/dev/schema/testdata/12-users.ldif


## Documentation

The documentation is going to be released: I will provide you with Functional specification and a description of the reality and the domain. It is going to be a google drive link.
So far, I have not attempted any technical documentation except the one already present on [github.com/AEGEE/oms-core/wiki](github.com/AEGEE/oms-core/wiki). Please contribute to the documentation and feel free to suggest ways to improve it - especially on my side if I lacked some important information.

The API documentation is located at [docs.omscore.apiary.io](docs.omscore.apiary.io)

## Communication

Do not hesitate to ask me through email and through skype. Notice that email is preferred as Skype has sync issues when ran on multiple devices. Please in both cases try to involve Pablo Hernandez in the discussion (cc or create group)

Additionally I have set a chatroom on gitter.io - works like a charm similarly to slack and the messages are “all there”. Tell me what is your favourite communication channel





