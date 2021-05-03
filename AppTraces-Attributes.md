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
{
  "records": [
    {
      "time": "2021-04-30T16:20:32.5893469Z",
      "resourceId": "/SUBSCRIPTIONS/{uuid4}/RESOURCEGROUPS/{resource group name in all caps}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{function app name in all caps}",
      "ResourceGUID": "{resource guid}",
      "Type": "AppMetrics",
      "AppRoleInstance": "{long role instance id}",
      "AppRoleName": "{name of function resource}",
      "ClientIP": "0.0.0.0",
      "ClientType": "PC",
      "IKey": "{ikey}",
      "_BilledSize": 1030,
      "SDKVersion": "hbnetc:2.16.0-18277",
      "SyntheticSource": "HeartbeatState",
      "Properties": {
        "appSrv_ResourceGroup": "{all-lowercase name of resource group}",
        "appSrv_wsStamp": "waws-prod-bay-153",
        "ProcessId": "2600",
        "appSrv_SlotName": "Production",
        "runtimeFramework": ".NET Core 3.1.13",
        "appSrv_wsOwner": "{uuid4}+{resource group}-{region}webspace",
        "baseSdkTargetFramework": "netstandard2.0",
        "appSrv_wsHost": "{endpoint}.azurewebsites.net",
        "osType": "WINDOWS",
        "appSrv_SiteName": "{function app name}",
        "processSessionId": "{session id}"
      },
      "Name": "HeartbeatState",
      "Sum": 0,
      "Min": 0,
      "Max": 0,
      "ItemCount": 1
    }
  ]
}

```
