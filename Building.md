# Building Fletch (Mac and Linux only)

## Prerequisites

* Install [depot_tools](http://www.chromium.org/developers/how-tos/install-depot-tools) (to get `gclient`, `git cl`, and `ninja`).

* Set up [GitHub ssh keys](https://help.github.com/articles/generating-ssh-keys/) on your system (if you plan to contribute).

## Getting the Sources

    mkdir fletch-repo
    cd fletch-repo

One of three possible options:

1. You're a committer on the dart-lang project, run:

 `gclient config git@github.com:dart-lang/fletch.git`

2. You're planning to contribute to Fletch. In that case use, fork it on GitHub and run:

 `gclient config <URL>`

 where `<URL>` is the SSH clone URL from GitHub.

3. You just want to checkout Fletch and build it:

  `gclient config https://github.com/dart-lang/fletch.git`

Then use `gclient` to create a local clone:

    gclient sync
    cd fletch

## Building Fletch

After getting the sources, build Fletch by running:

    make

## Testing Fletch

After building Fletch, you can test Fletch by running:

    tools/test.py

## Contributions

If you plan on contributing to Fletch, we encourage you to fork the repository on GitHub.

## Details

Fletch uses the Chromium `gclient` tool for managing dependencies and the [ninja](http://martine.github.io/ninja/) build system for building. It only works on Mac and Linux at the moment.