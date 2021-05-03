| Azure Log Attribute | Azure AppTraces Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp | TimeGenerated [UTC] |  | yes | no | UTC; convert to epoch |
| message | Message |  | yes | no | short text |
| severityLevel | SeverityLevel |  | yes | no | integer |
| itemType | Type |  | yes | no |  |
| customDimensions |  |  | yes | no |  |
| customMeasurements |  |  | yes | no |  |
| operation_Name | OperationName |  | yes | no |  |
| operation_Id | OperationId |  | yes | no |  |
| operation_ParentId | ParentId |  | yes | no |  |
| operation_SyntheticSource | SourceSystem? |  | no | yes |  |
| session_Id |  |  | no | yes |  |
| user_Id |  |  | no | yes |  |
| user_AuthenticatedId |  |  | no | no |  |
| user_AccountId |  |  | no | no |  |
| application_Version |  |  | no | no |  |
| client_Type | ClientType |  | yes | ? |  |
| client_Model |  |  | no | ? |  |
| client_OS | ClientOS |  | yes | ? | Not accurate, from what I can see |
| client_IP | ClientIP |  | yes | yes | 0.0.0.0 |
| client_City | ClientCity |  | yes | yes | Not accurate |
| client_StateOrProvince | ClientStateOrProvince |  | yes | yes | not accurate |
| client_CountryOrRegion | ClientCountryOrRegion |  | yes | yes | This one was right, probably by default |
| client_Browser |  |  | no | yes |  |
| cloud_RoleName |  |  | no | yes |  |
| cloud_RoleInstance |  |  | no | no |  |
| appId | ResourceGUID? |  | yes | no |  |
| appName | AppRoleName |  | yes | no |  |
| iKey | IKey |  | yes | yes |  |
| sdkVersion | SDKVersion |  | yes | yes |  |
| itemId | ResourceGUID |  | yes | no |  |
| itemCount | ItemCount |  | yes | yes |  |

App Insights message structure: 

```

```
