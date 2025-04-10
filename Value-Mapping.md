## Package Node

## Requirements Node

## Security Node

|Name           |Type      |Source            |Source Path              |
|---------------|----------|------------------|-------------------------|
|Name           |string    |advisory-database |item.package[x].name     |
|URL            |string    |advisory-database |item.package[x].url      |
|Versions       |json_list |advisory-database |item.package[x].versions |
|Severity_type  |string    |advisory-database |item.severity.type       |
|Severity_score |string    |advisory-database |item.severity.score      |
|Description    |string    |advisory-database |item.severity.details    |
|Published      |datetime  |advisory-database |item.published           |
|Reference      |string    |advisory-database |item.id                  |
|Raw            |string    |advisory-database |item                     |