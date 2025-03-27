This article describes how a Python package works in a very high level. This only goes as deep as required for the project.

## What Is A package

A package is a self contained archive (zip or tar.gz) providing the code an meta data to install a Python package. These packages provide extra functionality within Python and are written by the community.

These packages come in 2 different formats:

### tar.gz

Az package distributed as a tar.gz contains all of the source code for the package, The tar.gz is platform independent and can theoretically run on any platform.

As well as the source code the package contains a PKG-INFO file, this is the main metadata file used to describe the package.

### wheel

A wheel file contains artefacts that are required to install the Python Package. This differs from a tar.gz file as the contents could be pre-compiled distributable files, although it can also be source code. Due to this a wheel file may be installable on a specific platform, if this is the case different wheel files maybe provided if the package contains pre-compiled binaries and multiple platforms are supported.

Like the tar.gz the package contains a file containing metadata, in this case however, it is called METADATA.

## What Are Extras

When installing any software you are generally given the option as to what features you would like to install. You can either install the base application alone or you can choose to install optional extra features.

The extras functionality of PIP is how choosing to install such optional features works in Python. For example, the requests application has a feature set called `socks`. To install the socks feature set you could run the following command:

```pip install requests[socks]```

This would then install any pre-requisites for this feature.

## MetaData

As mentioned both types of formats contain a file with metadata. In both instances the format is similar. The following example is taken from the requests package and demonstrates how requirements are specified.

```Requires-Dist: charset-normalizer <4,>=2
Requires-Dist: idna <4,>=2.5
Requires-Dist: urllib3 <3,>=1.21.1
Requires-Dist: certifi >=2017.4.17
Provides-Extra: security
Provides-Extra: socks
Requires-Dist: PySocks !=1.5.7,>=1.5.6 ; extra == 'socks'
Provides-Extra: use_chardet_on_py3
Requires-Dist: chardet <6,>=3.0.2 ; extra == 'use_chardet_on_py3'``

In this output we have 3 that provide extras:

* Provides-Extra: security
* Provides-Extra: socks
* Provides-Extra: use_chardet_on_py3

Therefore we know that we can install 3 different sets of additional features for requests.

To identify which requirements would be installed we can parse the Requires-Dist lines. Each of these has a requirement on a separate line. These contain the required package name, the versions of the package required and if relevant the extra that it installs as part of.

Therefore we have:

* security
1. No requirements listed
* socks
1. PySocks !=1.5.7,>=1.5.6
* use_chardet_on_py3
1. chardet <6,>=3.0.2

This leaves us with 3 requirements that do not have extras specified, these are installed as part of the base package:

* idna <4,>=2.5
* urllib3 <3,>=1.21.1
* certifi >=2017.4.17
