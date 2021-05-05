| Azure Log Attribute | Azure AppExceptions Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp | TimeGenerated |  | yes | no | Date and time when metric was recorded |
| name | Name |  | yes | no | App-generated name of the metric. |
| value | Value |  | no | no |  |
| valueCount | valueCount |  | no | no |  |
| valueSum | Sum |  | yes | no | This is the sum of the measurements. To get the mean value, divide by valueCount. |
| valueMin | Min |  | yes | no | The minimum value in the measurements that were aggregated into trackMetric(..) call. |
| valueMax | Max |  | yes | no | The maximum value in the measurements that were aggregated into trackMetric(..) call. |
| valueStdDev | StdDev |  | no | no |  |
| customDimensions | Properties |  | yes | no |  |
| operation_Name | OperationName |  | yes | no | Application-defined name of the overall operation. The OperationName values typically match the Name values for AppRequests. |
| operation_Id | OperationId | | yes | no |  Application-defined operation ID |
| operation_ParentId | ParentId |  | yes | no | ID of the parent operation. |
| operation_SyntheticSource | SyntheticSource |  | no | no | Synthetic source of the operation. |
| session_Id | SessionId |  | no | yes | Application-defined session ID. |
| user_Id | UserId |  | no | yes | Anonymous ID of a user accessing the application. |
| user_AuthenticatedId | UserAuthenticatedId |  | no | yes | Persistent string that uniquely represents each authenticated user in the application. |
| user_AccountId | UserAccountId  |  | no | yes | Application-defined account associated with the user. |
| application_Version | UserAccountId |  | no | yes |  |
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
| itemId |  |  | yes | no |  |
| itemType | Type |  | yes | no | The name of the table |
| itemCount | ItemCount |  | yes | no | Number of telemetry items represented by a single sample item. |
| resourceId | _ResourceId |  | no | no |  |
|  | SourceSystem |  | no | yes |  |
|  | _SubscriptionId |  | no | no | Contained in the resourceId |
|  | TenantId |  | no | no |  |


customMetrics structure in logs: 
```
{
	"timestamp": "2021-05-04T23:48:25.138Z",
	"name": "metric1",
	"valueCount": "1",
	"valueSum": "827",
	"valueMin": "827",
	"valueMax": "827",
	"client_Type": "PC",
	"client_OS": "Windows_NT 10.0.14393",
	"client_IP": "0.0.0.0",
	"client_City": "San Jose",
	"client_StateOrProvince": "California",
	"client_CountryOrRegion": "United States",
	"cloud_RoleName": "Web",
	"cloud_RoleInstance": "{cloud role instance}",
	"appId": "{app id}",
	"appName": "/subscriptions/{subscription id}/resourcegroups/{name of resource group}/providers/microsoft.insights/components/{function app name}",
	"iKey": "{iKey}",
	"sdkVersion": "node:1.8.10",
	"itemId": "{item id}",
	"itemType": "customMetric",
	_ResourceId: "/subscriptions/{subscription id}/resourcegroups/{name of resource group}/providers/microsoft.insights/components/{function app name}"

}
```

AppMetrics Event Hub Message structure: 

```
{
  "records": [
    {
      "time": "2021-05-04T23:44:11.0890000Z",
      "resourceId": "/SUBSCRIPTIONS/{subscription id}/RESOURCEGROUPS/{name of resource group}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{function app name}",
      "ResourceGUID": "{resource uuid4}",
      "Type": "AppMetrics",
      "AppRoleInstance": "{app role instance}",
      "AppRoleName": "Web",
      "ClientCity": "San Jose",
      "ClientCountryOrRegion": "United States",
      "ClientIP": "0.0.0.0",
      "ClientOS": "Windows_NT 10.0.14393",
      "ClientStateOrProvince": "California",
      "ClientType": "PC",
      "IKey": "{iKey}",
      "_BilledSize": 612,
      "SDKVersion": "node:1.8.10",
      "Name": "metric1",
      "Sum": 551,
      "Min": 551,
      "Max": 551,
      "ItemCount": 1
    }
  ]
}
```
