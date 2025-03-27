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

## MetaData

As mentioned both types of formats contain a file with metadata. In both instances the format is similar. 

`Requires-Dist: charset-normalizer <4,>=2`
`Requires-Dist: idna <4,>=2.5`
`Requires-Dist: urllib3 <3,>=1.21.1`
`Requires-Dist: certifi >=2017.4.17`
`Provides-Extra: security`
`Provides-Extra: socks`
`Requires-Dist: PySocks !=1.5.7,>=1.5.6 ; extra == 'socks'`
`Provides-Extra: use_chardet_on_py3`
`Requires-Dist: chardet <6,>=3.0.2 ; extra == 'use_chardet_on_py3'`