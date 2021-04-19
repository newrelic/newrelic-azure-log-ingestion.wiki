## Exception Attribute to Span Attribute Mapping

| Azure Log Attribute | Azure AppExceptions Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp | TimeGenerated |  timestamp | yes | no | Need to convert to epoch |
| problemId |  ProblemId |  id | yes  | no | Identifier of a dependency call instance. Used for correlation with the request telemetry item corresponding to this dependency call. |
| handledAt | (not present in example processed log) |  | no | yes  | Unsure whether this is a timestamp or a line number, but each of those are covered in other props. |
| type | ExceptionType | error.class (?) | yes | no  |  Exception type name. (Microsoft.Azure.WebJobs.Script.Workers.Rpc.RpcException) |
| message |  | error.message | no | yes  | (transformed to OuterMessage--a short string, rather than a stack trace) |
| assembly |  Assembly |   | yes  | yes | Azure-specific data: "System.Private.CoreLib, Version=4.0.0.0, Culture=neutral, PublicKeyToken={tokenValue}" |
| method | Method |  | yes | yes | Likely in the form of `Microsoft.Azure.WebJobs.Host.FunctionInvocationException` |
| outerType | OuterType |  | yes | yes | `Microsoft.Azure.WebJobs.Host.FunctionInvocationException` |
| outerMessage | OuterMessage | error.class(?) | yes |  no | Short string description of error, not as useful as stack trace. |
| outerAssembly | OuterAssembly |   | yes  | yes(?) | Likely the same as Assembly |
| outerMethod | OuterMethod |   |  yes | yes(?) | example: `System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw` |
| innermostType | InnermostType |  | yes |  yes |  Looks to be the same as type ("Microsoft.Azure.WebJobs.Script.Workers.Rpc.RpcException") |
| innermostMessage  |  InnermostMessage |  error.message | yes | no |  Stack trace, should be kept. |
| (not in raw logs) | InnermostAssembly | | no | yes | (Same as Assembly and OuterAssembly in tests) |
| (not in raw logs) | InnermostMethod | | no | yes | (Same as Method and OuterMethod in tests) |
| severityLevel | SeverityLevel | (DT doesn't seem to have an equivalent)  | yes  | ? | integer |
| (not in raw log) | Details |   | yes  | no | Array of at least one object, possibly two, much of which which seems to be the same data as the entire log. |
| | Properties | | no | yes | Contains Category, EventId, EventName, FormattedMessage, HostInstanceId, InvocationId, LogLevel, ProcessId, prop__executionDuration, prop__functionName, prop__invocationId, prop__status, prop__{OriginalFormat} |
| itemType | Type  | *log.type | yes  | no | App insights log type origin: "exception" |
| customDimensions  |   |  Could be used to populate host, appName, containerId...?  | yes | no |  Analytics describing function, invocation, status, processID, host instance... |
| operation_Name  | OperationName | name | yes | no | (Based on logs, it's likely the name of the function or function app) |
| operation_Id  | OperationId |  trace.id | yes | no | [ID of the distributed trace](https://docs.microsoft.com/en-us/azure/azure-monitor/app/correlation)  |
| operation_ParentId  | ParentId  | parent.id | yes | no | ID of the parent span in a distributed trace|
| client_Type  | ClientType |   | yes | yes | Defaulting to `PC` (of the data center, not the client) |
| client_IP  |  ClientIP  |   | yes | yes | Defaulting to `0.0.0.0` (of the data center) |
| client_City  |  ClientCity |   | yes | yes | Text string of GeoIP city (of data center) |
| client_StateOrProvince  | ClientStateOrProvince |   | yes | no | Text string of GeoIP state (of data center?) |
| client_CountryOrRegion  |  ClientCountryOrRegion |   | yes | no | Text string of GeoIP country (of data center?) |
| cloud_RoleName  |  AppRoleName | appName  | yes | no | Azure execution role |
| cloud_RoleInstance  |  AppRoleInstance |   | yes | yes | execution role ID |
| appId  | ResourceGUID  |  entityGuid | yes | no | Function application ID |
| appName  |   | (see operation_Name and cloud_RoleName) | yes | yes | Function application name (transformed as AppRoleName) |
| iKey  | IKey  |   | yes | yes | This maps to the app insights integration key. |
| sdkVersion  | SDKVersion  |   | yes | yes | Azure SDK version |
| itemId  |   |   | yes | yes | UUID4 of...maybe the function app? Not present in App Insights log attribute. |
| itemCount  |   |   | yes  | yes | Not sure what's being counted here. Not present in App Insights log attribute. |


#### Reference
- [Azure exception data model](https://docs.microsoft.com/en-us/azure/azure-monitor/app/data-model-exception-telemetry)