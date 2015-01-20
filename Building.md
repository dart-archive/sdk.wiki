# Building Fletch (Mac and Linux only)

Fletch uses the Chromium *gclient* tool for managing dependencies (install
[depot_tools](http://www.chromium.org/developers/how-tos/install-depot-tools) to get gclient)
and the [scons](http://www.scons.org/) build system for building. It only works on Mac and
Linux at the moment.

Setup Fletch repo (assumes that you have GitHub ssh keys setup):

    $ mkdir fletch-repo
    $ gclient config git@github.com:dart-lang/fletch.git
    $ gclient sync
    $ cd fletch

Build Fletch:

    $ scons

Test Fletch:

    $ ./tools/test.py

