The following is the documentation for the graph nodes:

# Package

The package node is a version agnostic node, this is the overarching package node.

## Attributes

### name

The name of the package. This name will match the pypi.org name of the package.

### history_analyzed

A marker to identify if the package has had all of its old versions analysed.

Default = 0

Possible values = (0, 1)

## Links

* package_affected_by -> Advisory

# PackageVersion

The package version node is for a specific version of the package.

## Attributes

### name

The name of the package. This name will match the pypi.org name of the package.

### version

The package version.

## Links

* version_of_package -> Package
* affected_by_advisory -> Advisory
* package_requires -> PackageVersion

# Advisory

The advisory node houses information about a specific advisory.

## Attributes

### name

The name of the package affected by the advisory.

### advisory_id

The unique ID for the advisory.

### description

A description of the advisor.

### published

The date the advisory was published.

### url

URL for the advisory.

### raw

The complete advisory data in a raw format,

### security_type

A classification for the advisory.

### severity_score

The score given to the advisory based on the security type.

### references

A dump of the references for the advisory.

### versions

Package versions affected by the advisory.

## Links

* advisory_affects_package -> Package
* affects_package_version -> PackageVersion