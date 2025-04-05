Requirements
•	Package needs to store its own version number
•	Package needs to store dependencies including versions (as it may have an open-ended version range)
•	Package needs to specify the dependency extras
Nodes Required:
•	Package Node
•	Requirement Node
Package Node contains the labels:
•	Name
•	Version
Requirements Node contains the labels:
•	Name
•	Version (will contain semver range)
•	Extra name (or default)
Package node links to other package nodes using label
•	Extra name (or default if not an extra)
Package node links to requirements nodes using the label:
•	Requires
Package node is used to store package information. A package node will link to each node that it requires, this includes all of the versions that it can use (so for example if it could use 1.1, 1.2 or 1.3 there would be 3 links)
Requirements node is used to store a single required package for a package, this node is so that when we add new packages we can identify any packages that require this package and can link them.
When analysing packages we will need to analyse a package, upload the information to the database then analyse the requirements, for this reason a FIFO queue will be required.
Potential choices:
•	Database: Neo4j (on local network for analysis)
•	Queue: Kafka (on local network for analysis)
•	Database: Neo4j (on webserver but read only)
Neo4j On local network
Used to populate during analysis, every night a backup is made and sent to the webserver
Kafka on local network
Used as a FIFO queue, when a package is analysed the requirements are iterated, if the requirement is not already present in neo4j the package is added to the kafka queue.
Neo4j on webserver
Should be installed via docker, to update the database have a nightly job to update the data folder, switch between data and data2 when transfer finishes, this ensures minimal downtime.
Neo4j should be set to read only mode to stop any updates directly on the data.
