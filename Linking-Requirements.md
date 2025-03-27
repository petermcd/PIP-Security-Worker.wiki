There are a number of considerations that have to be made when identifying and linking requirements:

* The version of the package being installed
* The extra specified for the package being installed
* The platform the package is being installed on

For each of the packages that are being installed for our original package we have to take the same consideration.

Taking Requests as an example we have the following requirements:

```Requires-Dist: idna <4,>=2.5
Requires-Dist: urllib3 <3,>=1.21.1
Requires-Dist: certifi >=2017.4.17
Provides-Extra: security
Provides-Extra: socks
Requires-Dist: PySocks !=1.5.7,>=1.5.6 ; extra == 'socks'
Provides-Extra: use_chardet_on_py3
Requires-Dist: chardet <6,>=3.0.2 ; extra == 'use_chardet_on_py3
```

So if we were to try to install `requests[socks]` this would mean the following would be required:

```idna <4,>=2.5
urllib3 <3,>=1.21.1
certifi >=2017.4.17
PySocks !=1.5.7,>=1.5.6
```

Looking at the most recent version that can be satisfied we have the following:

**idna 3.10**

idna specifies the following:

```Provides-Extra: all
Requires-Dist: ruff >= 0.6.2 ; extra == "all"
Requires-Dist: mypy >= 1.11.2 ; extra == "all"
Requires-Dist: pytest >= 8.3.2 ; extra == "all"
Requires-Dist: flake8 >= 7.1.1 ; extra == "all"
```

For the analysis for requests these are irrelevant and do not need to be linked, but they do need to be analysed for idna.

**urllib3 2.3.0**

urllib3 specifies the following:

```Provides-Extra: brotli
Requires-Dist: brotli>=1.0.9; (platform_python_implementation == 'CPython') and extra == 'brotli'
Requires-Dist: brotlicffi>=0.8.0; (platform_python_implementation != 'CPython') and extra == 'brotli'
Provides-Extra: h2
Requires-Dist: h2<5,>=4; extra == 'h2'
Provides-Extra: socks
Requires-Dist: pysocks!=1.5.7,<2.0,>=1.5.6; extra == 'socks'
Provides-Extra: zstd
Requires-Dist: zstandard>=0.18.0; extra == 'zstd'
```

For the analysis for requests these are irrelevant and do not need to be linked, but they do need to be analysed for urllib3.

**certifi 2025.1.31**

certifi has no further dependencies

**PySocks 1.7.1**

PySocks has no further dependencies

***


The above analysis would be required for each version that requests may install.