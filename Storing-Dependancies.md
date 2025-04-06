# Storing Requirements

There are a number of considerations that have to be met to store the requirements. Firstly we need to account for future requirements e.g. if a package has a requirement of >2.0 this is an open ended requirement and any future releases of the requirement will satisfy this.

To store the requirements the current plan is to use Neo4j.

## Requirements

* Package needs to store its own version number
* Package needs to store dependencies including versions (as it may have an open-ended version range)
* Package needs to specify the dependency extras

## Nodes Required

* Package Node
* Requirement Node
* Security Node

### Package Node

The package node describes the package in question and has the labels

* Name
* Version
* Readme
* Support URL
* Source URL

### Security Node

The security node contains information about the security issue and has the labels:

* Details
* Source

### Requirements Node

The requirements node stores information about the requirements as listed in the metadata and has the labels:

* Name
* Version (will contain semver range)
* Extra name (or default)
* Platform (can be blank)

### Package node

The package node links to other package nodes using label

* Extra name (or default if not an extra)

It also links to the security node if such a security risk exists for the package.

### Package node links to requirements nodes using the label

* Requires

Package node is used to store package information. A package node will link to each node that it requires, this includes all of the versions that it can use (so for example if it could use 1.1, 1.2 or 1.3 there would be 3 links)

Requirements node is used to store a single required package for a package, this node is so that when we add new packages we can identify any packages that require this package and can link them.

When analysing packages we will need to analyse a package, upload the information to the database then analyse the requirements, for this reason a FIFO queue will be required.

## Local Analysis Network

The following will be required for the local analysis.

### Neo4j

Used to populate during analysis, every night a backup is made and sent to the webserver

### Kafka

Used as a FIFO queue, when a package is analysed the requirements are iterated, if the requirement is not already present in neo4j the package is added to the kafka queue.

## Webserver

The following will be required on the webserver.

### Neo4j

Should be installed via docker, to update the database have a nightly job to update the data folder, switch between data and data2 when transfer finishes, this ensures minimal downtime.

Neo4j should be set to read only mode to stop any updates directly on the data.
