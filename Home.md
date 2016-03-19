#AutoX Wiki & Documentation

##Quick Information

AutoX is intended to be a hands free bash shell. By hands free I mean not a bunch of opening-editing-backup-saving cycles, just declare aliases and they stay, functions can be declared to (with 'func' command). For the most stable version use the MASTER branch, but for the latest semi-stable features (meaning not fully tested with all environments) use the DEV branch. You are also welcome to fork, make changes, and request them to be merged back in since this is an open project.

###Installing

The auto install script is available for the DEV branch at this time, and also a backported version has been released for the MASTER branch as well. It is in the root directory of the source tree. Just execute this file from the shell (do not 'source' it, just run it!).


##News

* **3-20-16** New AutoX feature, compint, greatly speeds up start times by compiling the environment for you and only needs recompiled if new changes (like new aliases, etc) are made to the sources. It uses SHA512-TEXT to check the sources so it wont reload sources if 'touched', the contents of the files are what matters.
* **3-20-16** Added The Wiki Page (this page)



##Extra Information

For now, please visit the autox website

[http://osirisgothra.github.io/autox](http://osirisgothra.github.io/autox)