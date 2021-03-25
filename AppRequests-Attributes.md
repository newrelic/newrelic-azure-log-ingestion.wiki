## Azure Attributes to Span Attribute Mapping

| Azure Log Attribute | Azure Request Attribute | NR Span Attribute |  Always Available | Discard |  Notes |
|--|---|---|---|---|--|
| timestamp | time |   |   | | |
| id |  Id |   |   | | |
| name  | Name  |   |   | | |
| performanceBucket | | |  |   |   |
| itemType | Type  |   |   | | |
| success  | Success  |   |   | | |
| resultCode |   |   |   |  | |
| duration |  DurationMs |   |   | | |
| operation_Name  |   |   | | |   |
| operation_Id | OperationId  |   |   | | |
| operation_ParentId | ParentId |   | | |   |
| client_Type  |   |   |   | | |
| client_IP |   |   |   | | |
| cloud_RoleName |   |   |  | |  |
| cloud_RoleInstance  |   |   |   |
| appId |   |   |   |
| appName |   |   |   |
| iKey  |   |   |   |
| sdkVersion |   |   |   |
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