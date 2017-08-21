

For information on newest releases, see [release notes](https://github.com/hfst/hfst-ospell/releases) on our Github pages. 

## Installing hfst-ospell to Mac OS X

Up-to-date, statically linked universal binaries for HFST command line tools are available via Apertium on their [web pages](http://apertium.projectjj.com/osx/nightly/).
Extract either file hfst-ospell-latest.7z or hfst-ospell-latest.zip and go to folder hfst-ospell/bin/ where the binaries are located.


## Installing hfst-ospell to Windows

Up-to-date, statically linked executables for HFST command line tools are available via Apertium on their [web pages](http://apertium.projectjj.com/win32/nightly/).
Extract either file hfst-ospell-latest.7z or hfst-ospell-latest.zip and go to folder hfst-ospell/bin/ where the executables are located.


## Installing hfst-ospell to Linux

The latest stable debian packages are distributed as part of Apertium on their [web pages](http://apertium.projectjj.com/apt/nightly/pool/main/h/hfst-ospell/).
There are three kinds of packages (examples given for version 0.4.5):

| *name* | *description* | *dependencies on other hfst packages* |
| ------ | ------------- | ------------------------------------- |
| hfst-ospell | hfst-ospell command line tools and their man pages | libhfstospell |
| hfst-ospell-dev | header files of hfstospell library | libhfstospell |
| libhfstospell | the hfst library | none |

The package naming convention is `{PACKAGE}_{RELEASE}~{REVISION}-{DEBIAN_VERSION}_{ARCHITECTURE}.deb`


For example, the package `hfst-ospell_0.4.5~r344-0ubuntu1~trusty1_amd64.deb`
is an hfst-ospell package, 0.4.5 which corresponds to revision 344 (revision numbers are based on git repository being accessed via svn), for Debian version 0ubuntu1~trusty1 for a 64-bit operating system.

The command `lsb_release -a` helps you to find the right package. It will e.g. print something like

    `No LSB modules are available.`
    `Distributor ID: Ubuntu`
    `Description:    Ubuntu 16.04.2 LTS`
    `Release:        16.04`
    `Codename:       xenial`

In the example case, the line Codename shows that the right package is of form `*~xenial*.deb`.

The command `file /usr/bin/file` is one way to check whether your system is 64-bit or 32-bit. It will print something like:

`/usr/bin/file: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked ...`

In the above case, a package ending in amd64 is the right choice.

Packages can be installed with dpkg:


    `dpkg --install libhfstospell***.deb`
    `dpkg --install hfst-ospell-dev***.deb`
    `dpkg --install hfst-ospell***.deb`

## Installing hfst-ospell from source

The easiest way to get source files of HFST libraries and tools is to download them as tarballs from the [Github download page](https://github.com/hfst/hfst-ospell/releases).

If you want to use our [Github repository](https://github.com/hfst/hfst-ospell) instead, you can [clone](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository) it.

For information on installation, see hfst-ospell [README](https://github.com/hfst/hfst-ospell).

