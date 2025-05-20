This article describes how a Python package works in a very high level. This only goes as deep as required for the project.

# What Is A package

A package is a self contained archive (zip or tar.gz) providing the code an meta data to install a Python package. These packages provide extra functionality within Python and are written by the community.

These packages come in 2 different formats:

## tar.gz

A package distributed as a tar.gz contains all of the source code for the package, The tar.gz is platform independent and can theoretically run on any platform.

As well as the source code the package contains a PKG-INFO file, this is the main metadata file used to describe the package.

As the tar.gz contains the source code there is no need to have more than one, therefore, each version of a package will only have one tar.gz file. A package maintainer may choose not to distribute a tar.gz

## wheel

A wheel file contains artefacts that are required to install the Python Package. This differs from a tar.gz file as the contents could be pre-compiled distributable files, although it can also be source code. Due to this a wheel file may be installable on a specific platform, if this is the case different wheel files maybe provided for each platform that the package supports.

Like the tar.gz the package contains a file containing metadata, in this case however, it is called `METADATA`, and located in the `{package}-{version}.dist-info` directory

## egg

Egg is a legacy format that has been replaced by the wheel format. Pypi does not allow the upload of egg files any more but there is likely to be some still in existence.

Like the wheel the package contains a file containing metadata, in this case however, it is located in the `{package}-{version}.egg-info` directory

## What Are Extras

When installing any software you are generally given the option as to what features you would like to install. You can either install the base application alone or you can choose to install optional extra features.

The extras functionality of PIP is how choosing to install such optional features works in Python. For example, the requests application has a feature set called `socks`. To install the socks feature set you could run the following command:

```pip install requests[socks]```

This would then install any pre-requisites for this feature.

# MetaData

As mentioned both types of formats contain a file with metadata. In both instances the format is similar.

## Requirements

The following example is taken from the requests package and demonstrates how requirements are specified.

```Requires-Dist: charset-normalizer <4,>=2
Requires-Dist: idna <4,>=2.5
Requires-Dist: urllib3 <3,>=1.21.1
Requires-Dist: certifi >=2017.4.17
Provides-Extra: security
Provides-Extra: socks
Requires-Dist: PySocks !=1.5.7,>=1.5.6 ; extra == 'socks'
Provides-Extra: use_chardet_on_py3
Requires-Dist: chardet <6,>=3.0.2 ; extra == 'use_chardet_on_py3
```

In the event that a package does not have any requirements this section would not exist.

In this output we have 3 that provide extras:

* Provides-Extra: security
* Provides-Extra: socks
* Provides-Extra: use_chardet_on_py3

Therefore we know that we can install 3 different sets of additional features for requests.

To identify which requirements would be installed we can parse the Requires-Dist lines. Each of these has a requirement on a separate line. These contain the required package name, the versions of the package required and if relevant the extra that it installs as part of.

Therefore we have:

### security
No requirements listed

### socks

PySocks - !=1.5.7,>=1.5.6

This specifies that any version of PySocks above 1.5.6 can be installed apart from 1.5.7

### use_chardet_on_py3

chardet - <6,>=3.0.2

This specifies that any version of chardet above (and including) 3.0.2 but below version 6 can be installed.

### Base Packages

This leaves us with 3 requirements that do not have extras specified, these are installed as part of the base package:

**idna - <4,>=2.5**

This specifies that any version of idea above (and including) 2.5 but below version 5 can be installed.

**urllib3 - <3,>=1.21.1**

This specifies that any version of urllib3 above (and including) 1.21.1 but below version 3 can be installed.

**certifi - >=2017.4.17**

This specifies that any version of certifi above (and including) 2017.4.17 can be installed.

### Other Formats

The following examples have been taken from the documentation:

```Requires-Dist: zope.interface (>3.5.0)
Requires-Dist: pywin32 >1.0; sys_platform == 'win32'
Requires-Dist: beaglevote[pdf]
libexample[test, doc]
```

in these cases:

**zope.interface (>3.5.0)**

This specifies that any version of certifi above 3.5.0 can be installed.

**pywin32 >1.0; sys_platform == 'win32'**

This specifies that any version of pywin32 above 1.0 can be installed IF the condition is met, in this case if the system platform is win32.

**beaglevote[pdf]**

This specifies that any version of beaglevote can be installed with the pdf extra for the beaglevote package.

**libexample[doc, test]**

This specifies that any version of libexample can be installed with the doc and test extras for the libexample package.

## External Requirements

As well as specifying the requirements a package should install, the metadata can also specify system requirements in the form:

```Requires-External: C
Requires-External: libpng (>=1.5)
Requires-External: make; sys_platform != "win32"
```

This follows the same format as the standards requirements.

## Other Sources Of Requirments

The Requirements that are listed in this document can also be found outwith a package archive, albeit, in a slightly different format. PyPi.python.org provides a JSON document for each package and version. As an example the requests JSOn file can be located at '[https://pypi.python.org/pypi/{self.name}/{self.version}/json](https://pypi.python.org/pypi/requests/2.32.3/json)'.

The advantage of using these JSON files is that the package archive does not need to be downloaded, as in my use case I only need this metadata, therefore, there is no need to download the archive to obtain further information. This saves my own bandwidth and more importantly the bandwidth for PyPi.org.

The following shows how the requirements are stored in this file (file truncated for brevity):

```{
  "info": {
    "name": "requests",
    "provides_extra": [
      "security",
      "socks",
      "use-chardet-on-py3"
    ],
    "requires_dist": [
      "charset-normalizer<4,>=2",
      "idna<4,>=2.5",
      "urllib3<3,>=1.21.1",
      "certifi>=2017.4.17",
      "PySocks!=1.5.7,>=1.5.6; extra == \"socks\"",
      "chardet<6,>=3.0.2; extra == \"use-chardet-on-py3\""
    ],
    "version": "2.32.3",
  }
}
```

## Sources

* Holth, D (2012) 'PEP 427 – The Wheel Binary Package Format 1.0' Available at https://peps.python.org/pep-0427/ (accessed 27th March 2025)
* The Python Foundation(2013a) 'Python Packaging User Guide' Available at https://packaging.python.org/en/latest/discussions/package-formats/ (accessed 27th March 2025)
* The Python Foundation(2013b) 'Python Packaging User Guide - Core metadata specification' Available at https://packaging.python.org/en/latest/specifications/core-metadata/#core-metadata (accessed 27th March 2025)