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

Currently, ASP.NET web applications report these Performance Counters: 

* % Process\Processor Time
* % Process\Processor Time Normalized
* Memory\Available Bytes
* ASP.NET Requests/Sec
* .NET CLR Exceptions Thrown / sec
* ASP.NET ApplicationsRequest Execution Time
* Process\Private Bytes
* Process\IO Data Bytes/sec
* ASP.NET Applications\Requests In Application Queue
* Processor(_Total)\% Processor Time

...while ASP.NET Core web applications collect these: 

* % Process\Processor Time
* % Process\Processor Time Normalized
* Memory\Available Bytes
* Process\Private Bytes
* Process\IO Data Bytes/sec
* Processor(_Total)\% Processor Time

Custom counters can be created by editing the performance collector directive in Application Insights.

Typical set of PerformanceCounters: 
```
{
    "records": [
      {
        "time": "2021-05-10T18:10:20.4630000Z",
        "resourceId": "/SUBSCRIPTIONS/{subscriptionId}/RESOURCEGROUPS/{resourceGroupName}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{functionAppName}",
        "ResourceGUID": "{resourceGuid}",
        "Type": "AppPerformanceCounters",
        "AppRoleInstance": "{roleInstance}",
        "AppRoleName": "Web",
        "ClientCity": "San Jose",
        "ClientCountryOrRegion": "United States",
        "ClientIP": "0.0.0.0",
        "ClientOS": "Windows_NT 10.0.14393",
        "ClientStateOrProvince": "California",
        "ClientType": "PC",
        "IKey": "{iKeyUuid}",
        "_BilledSize": 688,
        "SDKVersion": "node:1.8.10",
        "Name": "% Processor Time",
        "Category": "Processor",
        "Counter": "% Processor Time",
        "Value": 0.768134898484558
      },
      {
        "time": "2021-05-10T18:10:20.4630000Z",
        "resourceId": "/SUBSCRIPTIONS/{subscriptionId}/RESOURCEGROUPS/{resourceGroupName}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{functionAppName}",
        "ResourceGUID": "{resourceGuid}",
        "Type": "AppPerformanceCounters",
        "AppRoleInstance": "{roleInstance}",
        "AppRoleName": "Web",
        "ClientCity": "San Jose",
        "ClientCountryOrRegion": "United States",
        "ClientIP": "0.0.0.0",
        "ClientOS": "Windows_NT 10.0.14393",
        "ClientStateOrProvince": "California",
        "ClientType": "PC",
        "IKey": "{iKeyUuid}",
        "_BilledSize": 701,
        "SDKVersion": "node:1.8.10",
        "Name": "% Processor Time",
        "Category": "Process",
        "Counter": "% Processor Time",
        "Value": 0.013332147794311
      },
      {
        "time": "2021-05-10T18:10:20.4630000Z",
        "resourceId": "/SUBSCRIPTIONS/{subscriptionId}/RESOURCEGROUPS/{resourceGroupName}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{functionAppName}",
        "ResourceGUID": "{resourceGuid}",
        "Type": "AppPerformanceCounters",
        "AppRoleInstance": "{roleInstance}",
        "AppRoleName": "Web",
        "ClientCity": "San Jose",
        "ClientCountryOrRegion": "United States",
        "ClientIP": "0.0.0.0",
        "ClientOS": "Windows_NT 10.0.14393",
        "ClientStateOrProvince": "California",
        "ClientType": "PC",
        "IKey": "{iKeyUuid}",
        "_BilledSize": 662,
        "SDKVersion": "node:1.8.10",
        "Name": "Private Bytes",
        "Category": "Process",
        "Counter": "Private Bytes",
        "Value": 3739648
      },
      {
        "time": "2021-05-10T18:10:20.4630000Z",
        "resourceId": "/SUBSCRIPTIONS/{subscriptionId}/RESOURCEGROUPS/{resourceGroupName}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{functionAppName}",
        "ResourceGUID": "{resourceGuid}",
        "Type": "AppPerformanceCounters",
        "AppRoleInstance": "{roleInstance}",
        "AppRoleName": "Web",
        "ClientCity": "San Jose",
        "ClientCountryOrRegion": "United States",
        "ClientIP": "0.0.0.0",
        "ClientOS": "Windows_NT 10.0.14393",
        "ClientStateOrProvince": "California",
        "ClientType": "PC",
        "IKey": "{iKeyUuid}",
        "_BilledSize": 652,
        "SDKVersion": "node:1.8.10",
        "Name": "Available Bytes",
        "Category": "Memory",
        "Counter": "Available Bytes",
        "Value": 1997389824
      },
      {
        "time": "2021-05-10T18:10:20.4630000Z",
        "resourceId": "/SUBSCRIPTIONS/{subscriptionId}/RESOURCEGROUPS/{resourceGroupName}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{functionAppName}",
        "ResourceGUID": "{resourceGuid}",
        "Type": "AppPerformanceCounters",
        "AppRoleInstance": "{roleInstance}",
        "AppRoleName": "Web",
        "ClientCity": "San Jose",
        "ClientCountryOrRegion": "United States",
        "ClientIP": "0.0.0.0",
        "ClientOS": "Windows_NT 10.0.14393",
        "ClientStateOrProvince": "California",
        "ClientType": "PC",
        "IKey": "{iKeyUuid}",
        "_BilledSize": 656,
        "SDKVersion": "node:1.8.10",
        "Name": "Requests/Sec",
        "Category": "ASP.NET Applications",
        "Counter": "Requests/Sec",
        "Value": 0
      },
      {
        "time": "2021-05-10T18:10:20.4630000Z",
        "resourceId": "/SUBSCRIPTIONS/{subscriptionId}/RESOURCEGROUPS/{resourceGroupName}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{functionAppName}",
        "ResourceGUID": "{resourceGuid}",
        "Type": "AppPerformanceCounters",
        "AppRoleInstance": "{roleInstance}",
        "AppRoleName": "Web",
        "ClientCity": "San Jose",
        "ClientCountryOrRegion": "United States",
        "ClientIP": "0.0.0.0",
        "ClientOS": "Windows_NT 10.0.14393",
        "ClientStateOrProvince": "California",
        "ClientType": "PC",
        "IKey": "{iKeyUuid}",
        "_BilledSize": 666,
        "SDKVersion": "node:1.8.10",
        "Name": "Request Execution Time",
        "Category": "ASP.NET Applications",
        "Counter": "Request Execution Time",
        "Value": 0
      }
    ]
  }
]
```
