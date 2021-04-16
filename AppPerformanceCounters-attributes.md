| Azure Log Attribute | Azure AppPerformanceCounters Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp | TimeGenerated |  | yes | no |  |
| name |  Name |  | yes | no |  |
| category | Category |  | yes | no |  |
| counter | Counter |  | yes | no |  |
| instance | TenantId? |  | yes | no |  |
| value | Value |  | yes | no | value of this particular performance metric |
| customDimensions |  |  | no | ? | Not entirely sure how this gets transformed. In raw logs, it's an object encapsulating HostInstanceId and ProcessId  |
| operation_Name |  |  | no | yes |  |
| operation_Id |  |  | no | yes |  |
| operation_ParentId |  |  | no | yes |  |
| operation_SyntheticSource |  |  | no | yes |  |
| session_Id |  |  | no | yes |  |
| user_Id |  |  | no | yes |  |
| user_AuthenticatedId |  |  | no | yes |  |
| user_AccountId |  |  | no | yes |  |
| application_Version | AppVersion |  | yes | ? |  |
| client_Type | ClientType |  | yes | ? |  |
| client_Model |  |  | no | ? |  |
| client_OS | ClientOS |  | yes | ? | Not accurate, from what I can see |
| client_IP | ClientIP |  | yes | yes | 0.0.0.0 |
| client_City | ClientCity |  | yes | yes | Not accurate |
| client_StateOrProvince | ClientStateOrProvince |  | yes | yes | not accurate |
| client_CountryOrRegion | ClientCountryOrRegion |  | yes | yes | This one was right, probably by default |
| client_Browser |  |  | no | no |  |
| cloud_RoleName |  |  | no | no |  |
| cloud_RoleInstance |  |  | no | no |  |
| appId | ResourceGUID |  | yes | no |  |
| appName |  |  | no | no |  |
| iKey | IKey |  | yes | yes |  |
| sdkVersion | SDKVersion |  | yes | no |  |
| itemId |  |  | no | yes |  |
| itemType |  |  | yes | yes |  |
