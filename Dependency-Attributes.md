## Dependency Attribute to Span Attribute Mapping

| Azure Log Attribute | Azure Request Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp |   |   |  |  |  |
| id |  Id |  id | yes  | no | Identifier of a dependency call instance. Used for correlation with the request telemetry item corresponding to this dependency call. |
| name  | Name  | name | yes | no | Name of the command initiated with this dependency call. Low cardinality value. Examples are stored procedure name and URL path template. |
| type | | | yes |   |  Dependency type name. Low cardinality value for logical grouping of dependencies and interpretation of other fields like commandName and resultCode. Examples are SQL, Azure table, and HTTP. |
| data |  |   | yes | | Command initiated by this dependency call. Examples are SQL statement and HTTP URL with all query parameters.|
| target |  |   | yes | | Target site of a dependency call. Examples are server name, host address.|
| duration | | | yes |   |  Request duration in format: DD.HH:MM:SS.MMMMMM. Must be less than 1000 days.|
| success |  |   | yes  | |  Indication of successful or unsuccessful call. |
| resultCode |  |   |  yes | | Result code of a dependency call. Examples are SQL error code and HTTP status code.|
| itemType | | | |   |   |
| operation_Name |  |   |   | | |
| operation_Id |  |   |   | | |
| operation_ParentId |  |   |   | | |
| |  |   |   | | |
| |  |   |   | | |