## Exception Attribute to Span Attribute Mapping

| Azure Log Attribute | Azure AppExceptions Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp | TimeGenerated |  timestamp | yes | no | Need to convert to epoch |
| problemId |  ProblemId |  id | yes  | no | Identifier of a dependency call instance. Used for correlation with the request telemetry item corresponding to this dependency call. |
| handledAt | (not present in example processed log) |  | no | yes  |   |
| type | ExceptionType |  | yes | no  |  Exception type name. (Microsoft.Azure.WebJobs.Script.Workers.Rpc.RpcException) |
| message |  |  | no | yes  |   |
| assembly |  Assembly |   | yes  | yes | |
| method | Method |  | yes | yes | Likely in the form of "Microsoft.Azure.WebJobs.Host.FunctionInvocationException" |
| outerType | OuterType |  | yes | no |  |
| outerMessage | OuterMessage | | yes |  no |  |
| outerAssembly | OuterAssembly |   | yes  | yes(?) | Likely the same as Assembly |
| outerMethod | OuterMethod |   |  yes | yes(?) |  |
| innermostType | InnermostType |  | yes |  yes |  Looks to be the same as type ("Microsoft.Azure.WebJobs.Script.Workers.Rpc.RpcException") |
| innermostMessage  |  InnermostMessage |    | yes | no |  Stack trace, should be kept. |
| (not in raw logs) | InnermostAssembly | | no | yes | (Same as Assembly and OuterAssembly in tests) |
| (not in raw logs) | InnermostMethod | | no | yes | (Same as Method and OuterMethod in tests) |
| severityLevel | SeverityLevel |   | yes  | no | integer |
| (not in raw log) | Details |   | yes  | no | Array of at least one object, possibly two, much of which which seems to be the same data as the entire log. |
| | Properties | | | no | yes | Contains Category, EventId, EventName, FormattedMessage, HostInstanceId, InvocationId, LogLevel, ProcessId, prop__executionDuration, prop__functionName, prop__invocationId, prop__status, prop__{OriginalFormat} |
| itemType | Type  | *log.type | yes  | no | App insights log type origin: "exception" |
| customDimensions  |   |    | yes | no |  Analytics describing function, invocation, status, processID, host instance... |
| operation_Name  | OperationName |   | yes | no | (Based on logs, it's likely the name of the function or function app) |
| operation_Id  | OperationId |   | yes | no | [ID of the distributed trace](https://docs.microsoft.com/en-us/azure/azure-monitor/app/correlation)  |
| operation_ParentId  | ParentId  |   | yes | no | ID of the parent span in a distributed trace|
| client_Type  | ClientType |   | yes | yes | (PC) |
| client_IP  |  ClientIP  |   | yes | yes | (0.0.0.0) |
| client_City  |  ClientCity |   | yes | no | Text string of GeoIP city |
| client_StateOrProvince  | ClientStateOrProvince |   | yes | no | Text string of GeoIP state |
| client_CountryOrRegion  |  ClientCountryOrRegion |   | yes | no | Text string of GeoIP country |
| cloud_RoleName  |  AppRoleName |   | yes |  | Azure execution role |
| cloud_RoleInstance  |  AppRoleInstance |   | yes | no | execution role ID |
| appId  | ResourceGUID  |   | yes | no | Function application ID |
| appName  |   |   | yes | no | Function application name |
| iKey  | IKey  |   |  | yes | This maps to the app insights integration key. |
| sdkVersion  | SDKVersion  |   |  | yes | Azure SDK version |
| itemId  |   |   |  | yes | UUID4 of...maybe the function app? Not present in App Insights log attribute. |
| itemCount  |   |   |  | yes | Not sure what's being counted here. Not present in App Insights log attribute. |


#### Reference
- [Azure exception data model](https://docs.microsoft.com/en-us/azure/azure-monitor/app/data-model-exception-telemetry)