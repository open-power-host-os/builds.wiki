# Table of contents

* [Table of contents](#table-of-contents)
  * [Introduction](#introduction)
    * [Considerations](#considerations)
	* [Repositories](#repositories)
	* [Releases](#releases)
	* [Help](#help)
	* [Bugs and Issues](#bugs-and-issues)
  * [Building](#building)
    * [Building a custom HostOS kernel](#building-a-custom-hostos-kernel)

# Introduction

The [OpenPOWER Host OS Respository](https://github.com/open-power-host-os/)
contains the latest and greatest bits for virtualization on Power
platform, including [kernel](https://github.com/open-power-host-os/linux/),
[libvirt](https://github.com/open-power-host-os/libvirt/),
[qemu](https://github.com/open-power-host-os/qemu/),
[kimchi](https://github.com/open-power-host-os/kimchi/),
[SLOF](https://github.com/open-power-host-os/slof/), and other components.

There are also [build scripts](https://github.com/open-power-host-os/builds/) and
[test suite](https://github.com/open-power-host-os/tests/).

This document will teach you how to build HostOS packages on your own.

## Considerations

The terms **HostOS** and **Host OS** (with blank space) are commonly
used to refer to the output of
[open-power-host-os/builds](https://github.com/open-power-host-os/builds/)
repository, i.e. a set of packages that can be installed on top of the
[supported GNU/Linux distributions](https://github.com/open-power-host-os/builds/blob/master/README.rst).

## Repositories

Just a very brief overview about
[open-power-host-os/builds](https://github.com/open-power-host-os/builds/)
and
[open-power-host-os/versions](https://github.com/open-power-host-os/versions/)
repositories.

The
[open-power-host-os/builds](https://github.com/open-power-host-os/builds/)
repository contains all build scripts used to build HostOS packages.

During the build process, scripts will consume the content of
[open-power-host-os/versions](https://github.com/open-power-host-os/versions/)
repository to know where components are located (e.g. URLs) and which
versions will be used (e.g. commit ID and branch names).

## Releases

Information about HostOS Releases can be found at
[OpenPOWER Host OS Releases](https://open-power-host-os.github.io/)
page.

## Help

Users and developers hang around in the `#hostos` channel at Freenode.

## Bugs and Issues

Bugs and issues regarding build scripts and versions can be reported
at https://github.com/open-power-host-os/builds/issues/.

Specific issues of a component can be reported at the **Issues** page
of each repository.

# Building

For the impatients, building HostOS packages consist in the following
steps:

1. Forking the desired repository and pushing changes to the forked
   tree.
1. Forking [open-power-host-os/versions](https://github.com/open-power-host-os/versions/)
   repository and pushing updated YAML files for the desired packages.
1. Cloning [open-power-host-os/builds](https://github.com/open-power-host-os/builds/)
   repository.
1. Actually building packages with `host-os-build.py` script.

As an example, we will teach you how to build a customized HostOS
kernel using HostOS build scripts.

## Building a custom HostOS kernel

1. Fork [open-power-host-os/linux](https://github.com/open-power-host-os/linux/)
   repository.  Instructions on how to fork a GitHub repository can be
   found [here](https://help.github.com/articles/fork-a-repo/).

   For the sake of this example, we will consider that your forked
   repository resides at https://github.com/myuser/linux/.

1. Push changes to the `myuser/linux` repository.

1. Fork [open-power-host-os/versions](https://github.com/open-power-host-os/versions/)
   repository.

1. Clone `myuser/versions` repository:

   ```
   git clone https://github.com/myuser/versions.git
   cd versions
   ```

   And update `clone_url`, `branch`, and `commit_id` variables in the
   `kernel/kernel.yaml` configuration file to point to the forked
   kernel code at `myuser/linux`.  For example:

   ```
   Package:
    name: 'kernel'
    clone_url: 'https://github.com/myuser/linux.git'
    branch: 'master'
    commit_id: '7d157d7c000ae27db146575c08ce30df893d3a64'
   ```

   The `branch` and `commit_id` values should be the ones available at
   the forked `myuser/linux` repository.

1. Commit and push changes to `myuser/versions` repository.

   Now, everything is in place for `host-os-build.py` build script.

1. Clone [open-power-host-os/builds](https://github.com/open-power-host-os/builds/)
   repository:

   ```
   git clone https://github.com/open-power-host-os/builds.git
   cd builds
   ```

   Make sure you setup your environment by running
   `setup_environtment.py` script:

   ```
   sudo python setup_environment.py mylogin
   ```

1. Build kernel package using your forked `myuser/versions`
   repository:

   ```
   python host-os-builds.py -p kernel --build-versions-repository-url https://github.com/myuser/versions --build-version master -p kernel
   ```

   The value `master` of `--build-version` option is the branch name
   of where you pushed changes to the `myuser/versions` repository.

   Now wait until `mock` does the job and place resulting packages
   under the `results` directory.