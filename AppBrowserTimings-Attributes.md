| Azure Log Attribute | Azure AppBrowserTimings Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp | TimeGenerated |  | yes  | no | UTC timestamp of when request was recorded.  |
| name | Name |  | yes | no | Name of page requested |
| url | Url |  | yes | no | URI of the page view. |
| networkDuration | NetworkDurationMs |  | yes | no | Page load network time in milliseconds. |
| sendDuration | SendDurationMs |  | yes | no | Send request time in milliseconds. |
| receiveDuration | ReceiveDurationMs |  | yes | no | Page load recieve response duration in milliseconds. |
| processingDuration | ProcessingDurationMs |  | yes | no | Page DOM processing time in milliseconds. |
| totalDuration | TotalDurationMs |  | yes | no | Page loading total time in milliseconds |
| performanceBucket |  |  | no | yes | no equivalent from event hub |
| customDimensions |  |  | no | no | No equivalent |
| customMeasurements |  |  | no | no | No equivalent |
| operation_Name | OperationName |  | yes | no | string, Application-defined name of the overall operation. The OperationName values typically match the Name values for AppRequests. |
| operation_Id | OperationId |  | yes | no | string, application-defined operation ID |
| operation_ParentId | ParentId |  | yes | no |  |
| operation_SyntheticSource | SyntheticSource |  | yes | no | string |
| session_Id | SessionId |  | yes | no | string, defined by application |
| user_Id | UserId |  | yes | no | Anonymous ID of a user accessing the application |
| user_AuthenticatedId | UserAuthenticatedId |  | yes | no | Persistent string that uniquely represents each authenticated user in the application. |
| user_AccountId | UserAccountId |  | yes | no | Application-defined account associated with the user |
| application_Version | AppVersion |  | yes | no |  |
| client_Type | ClientType |  | yes | no | Type of the client device. |
| client_Model | ClientModel |  | yes | no | Model of the client device. |
| client_OS | ClientOS |  | yes | no | Operating system of the client device. |
| client_IP | ClientIP |  | yes | no | IP address of the client device. |
| client_City | ClientCity |  | yes | no | City where the client device is located. |
| client_StateOrProvince | ClientStateOrProvince |  | yes | no |  |
| client_CountryOrRegion | ClientCountryOrRegion |  | yes | no |  |
| client_Browser | ClientBrowser |  | yes | no |  |
| cloud_RoleName | AppRoleName |  | yes | no |  |
| cloud_RoleInstance | AppRoleInstance |  | yes | no |  |
| appId | ResourceGUID |  | yes | no | Azure resource ID |
| appName |  |  | no | no |  |
| iKey | IKey |  | yes | yes |  |
| sdkVersion | SDKVersion |  | yes | no |  |
| itemId |  |  | no | no |  |
| itemCount | ItemCount |  | yes | no | Number of telemetry items represented by a single sample item. |
|  | AppVersion |  | yes | yes | Version of the application. |
|  | Measurements |  | yes | no | Application-defined measurements. |
|  | Properties |  | yes | no | Application-defined properties. |
|  | _ResourceId |  | yes | yes | A unique identifier for the resource that the record is associated with |
|  | SourceSystem |  | yes | yes |  |
|  | _SubscriptionId |  | yes | yes | A unique identifier for the subscription that the record is associated with |
|  | TenantId |  | yes | yes |  |
