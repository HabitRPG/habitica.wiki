**Note: This branch is under development, and these instructions may fall out of date. They were accurate as of August 5, 2013.** Should you encounter this, join #habitrpg on IRC (Freenode) and talk to litenull.

The general steps are:

1. Clone the repo
1. Install all dependencies
1. Run the client

Or, expressed in commands on the command line:

1. `git clone --branch angular_rewrite git://github.com/lefnire/habitrpg habitrpg-angular`
1. `npm install`
1. `bower install`
1. `mv components app/`
1. `mv habitrpg-shared app/` (might not be necessary, if no `./habitrpg-shared` then skip)
1. `node server.js`