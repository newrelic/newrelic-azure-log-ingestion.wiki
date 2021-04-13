## Exception Attribute to Span Attribute Mapping

| Azure Log Attribute | Azure Exception Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp |  time |  timestamp | yes | no | Need to convert to epoch |
| problemId |   |  id | yes  | no | Identifier of a dependency call instance. Used for correlation with the request telemetry item corresponding to this dependency call. |
| type |  |  | yes | no  |  Exception type name. (Microsoft.Azure.WebJobs.Script.Workers.Rpc.RpcException) |
| assembly |   |   | yes  | no | app insights log type origin |
| method |  |  | yes | no | Command initiated by this dependency call. Examples are SQL statement and HTTP URL with all query parameters. |
| outerType |  |  | yes | no | Target site of a dependency call. Examples are server name, host address.|
| outerMessage |  | | yes |  no |  Request duration in format: DD.HH:MM:SS.MMMMMM. Must be less than 1000 days.|
| outerAssembly |  |   | yes  | no |  Indication of successful or unsuccessful call. |
| outerMethod |  |   |  yes | no | Result code of a dependency call. Examples are SQL error code and HTTP status code.|
| innermostType |  |  | yes |  yes |  Looks to be the same as type ("Microsoft.Azure.WebJobs.Script.Workers.Rpc.RpcException") |
| innermostMessage  |   |    | yes | no |  Stack trace |
| severityLevel |  |   | yes  | no | Unique identifier shared by all spans within a single trace. |
| itemType | Type  | *log.type | yes  | no | App insights log type origin: "exception" |
| customDimensions  |   |    | yes | no |  Analytics describing function, invocation, status, processID, host instance... |
| operation_Name  |   |   | yes | no | (Based on logs, it's likely the name of the function or function app) |
| operation_Id  |   |   | yes | no | [ID of the distributed trace](https://docs.microsoft.com/en-us/azure/azure-monitor/app/correlation)  |
| operation_ParentId  |   |   | yes | no | ID of the parent span in a distributed trace|
| client_Type  |   |   | yes | no | (PC) |
| client_IP  |   |   | yes | no | (0.0.0.0) |
| client_City  |   |   | yes | no | Text string of GeoIP city |
| client_StateOrProvince  |   |   | yes | no | Text string of GeoIP state |
| client_CountryOrRegion  |   |   | yes | no | Text string of GeoIP country |
| cloud_RoleName  |   |   | yes |  | Azure execution role |
| cloud_RoleInstance  |   |   | yes | no | execution role ID |
| appId  |   |   | yes | no | Function application ID |
| appName  |   |   | yes | no | Function application name |
| iKey  | IKey  |   |  | yes | This maps to the app insights integration key. |
| sdkVersion  |   |   |  | yes | Azure SDK version |
| itemId  |   |   |  | yes | UUID4 of...maybe the function app? |
| itemCount  |   |   |  | yes | Not sure what's being counted here |


#### Reference
- [Azure exception data model](https://docs.microsoft.com/en-us/azure/azure-monitor/app/data-model-exception-telemetry)