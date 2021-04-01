## Azure Attributes to Span Attribute Mapping

| Azure Log Attribute | Azure Request Attribute | NR Span Attribute |  Always Available | Discard |  Notes |
|--|---|---|---|---|--|
| timestamp | time |  timestamp |  yes | no | Need to convert to epoch |
| id |  Id |  id | yes  | no |  |
| name  | Name  | name | yes | no | Name of individual span |
| performanceBucket | | |  |   |   |
| itemType | Type  |   |   | | |
| success  | Success  |   |   | | |
| resultCode |   |   |   |  | |
| duration |  DurationMs | duration.ms | yes | no | |
| operation_Name  |  OperationName | service.name  | yes | no | Overall service name |
| operation_Id | OperationId  | traceId  | yes  | no | |
| operation_ParentId | ParentId |   | | |   |
| client_Type  |   |   |   | | |
| client_IP | ClientIP  |   |   | | |
| cloud_RoleName | AppRoleName  |   |  | |  |
| cloud_RoleInstance  |   |   |   |
| appId | _ResourceGUID |   |   |
| application_Version | ApplicationVersion | | no | ? | |
| appName | _ResourceId |  |   | |
| iKey  | IKey  |   |  | yes | This maps to the app insights integration key |
| sdkVersion | SDKVersion  | attributes.SDKVersion  | yes | ? | |
| itemId |   |   |   |
| itemCount  |   |   |   |
| _ResourceId | _ResourceId  |   |   |
| customDimensions.Category |  Properties.Category |   | no | ? | |
| customDimensions.FullName | Properties.FullName  |   | no | ? | |
| customDimensions.FunctionExecutionTimeMs | Properties.FunctionExecutionTimeMs  |   |   |
| customDimensions.HostInstanceId |   |   |   |
| customDimensions.InvocationId | Properties.InvocationId  |   | no | ? | |
| customDimensions.LogLevel |   |   |   |
| customDimensions.OperationName |   |   |   |
| customDimensions.ProcessId |   |   |   |
| customDimensions.TriggerReason |   |   |   |
| variable custom attributes |   |   |   |

### Reference

* [App Insights Data Model](https://docs.microsoft.com/en-us/azure/azure-monitor/app/data-model-request-telemetry)