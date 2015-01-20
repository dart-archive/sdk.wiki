# Building Fletch (Mac and Linux only)

Fletch uses the Chromium `gclient` tool for managing dependencies (install
[depot_tools](http://www.chromium.org/developers/how-tos/install-depot-tools) to get `gclient`)
and the [scons](http://www.scons.org/) build system for building. It only works on Mac and
Linux at the moment.

To setup a Fletch repository, you use the `gclient` tool. The operation assumes that you have
[GitHub ssh keys](https://help.github.com/articles/generating-ssh-keys/) set up on your system.

    $ mkdir fletch-repo
    $ cd fletch-repo
    $ gclient config git@github.com:dart-lang/fletch.git
    $ gclient sync
    $ cd fletch

If you plan on contributing to Fletch, we encourage you to fork the repository on GitHub in which case you need to modify the repository URL passed to `gclient config` to point to your own fork rather than the official `git@github.com:dart-lang/fletch.git` repository.

One you've gotten the source code pulled down, you can build Fletch by running `scons` on the command line (use the `-j <n>` option to execute some of the build steps in parallel):

    $ scons

After successfully building Fletch, you can run all the tests in the repository through the `tools/test.py` script:

    $ tools/test.py

