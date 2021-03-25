## Azure Attributes to Span Attribute Mapping

| Azure Log Attribute | Azure Request Attribute | NR Span Attribute |  Always Available | Discard |  Notes |
|--|---|---|---|---|--|
| timestamp | time |  timestamp |  yes | no | Need to convert to epoch |
| id |  Id |  id | yes  | yes |  |
| name  | Name  |   |   | | |
| performanceBucket | | |  |   |   |
| itemType | Type  |   |   | | |
| success  | Success  |   |   | | |
| resultCode |   |   |   |  | |
| duration |  DurationMs |   |   | | |
| operation_Name  |   |   | | |   |
| operation_Id | OperationId  | traceId  | yes  | no | |
| operation_ParentId | ParentId |   | | |   |
| client_Type  |   |   |   | | |
| client_IP | ClientIP  |   |   | | |
| cloud_RoleName |   |   |  | |  |
| cloud_RoleInstance  |   |   |   |
| appId |   |   |   |
| appName |   |   |   |
| iKey  |   |   |  | yes | This maps to the app insights integration key |
| sdkVersion | SDKVersion  |   |   |
| itemId |   |   |   |
| itemCount  |   |   |   |
| _ResourceId |   |   |   |
| customDimensions.Category |   |   |   |
| customDimensions.FullName |   |   |   |
| customDimensions.FunctionExecutionTimeMs |   |   |   |
| customDimensions.HostInstanceId |   |   |   |
| customDimensions.InvocationId |   |   |   |
| customDimensions.LogLevel |   |   |   |
| customDimensions.OperationName |   |   |   |
| customDimensions.ProcessId |   |   |   |
| customDimensions.TriggerReason |   |   |   |
| variable custom attributes |   |   |   |