| Azure Log Attribute | Azure AppEvents Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp | TimeGenerated |  | yes | no | Date and time when customEvent was recorded |
| name | Name |  | yes | no | Human-readable name of the customEvent. |
| itemType | Type |  | avail | no | The name of the table (AppEvent) |
| customDimensions | Properties |  | no | no | Application-defined properties. |
| customMeasurements | Measurements |  | no | no | Application-defined measurements. |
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
| resourceId | ResourceGUID |  | yes | no | Azure resource ID |
| appName |  |  | no | no |  |
| iKey | IKey |  | yes | yes |  |
| sdkVersion | SDKVersion |  | yes | no |  |
| itemId |  |  | no | no |  |
| itemCount | ItemCount |  | yes | no | Number of telemetry items represented by a single sample item. |
|  | SourceSystem |  | no | yes |  |
|  | _SubscriptionId |  | no | yes | Contained in the resourceId |
|  | TenantId |  | no | yes |  |



Given this custom event:
```
{
	name: "my custom event",
	tagOverrides:operationIdOverride,
	properties: {
		myCustomProperty1: "This is my custom property",
		myCustomProperty2: "And here is another.",
		now: new Date().toISOString()
	}
}
``` 
via a client.trackEvent(customEventObject) call, this is the corresponding Event Hub Message payload:
```
{
  "records": [
    {
      "time": "2021-05-04T19:12:36.1850000Z",
      "resourceId": "/SUBSCRIPTIONS/{subscription Id}/RESOURCEGROUPS/{resource group in all caps}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{function app name in all caps}",
      "ResourceGUID": "{guid of resource}",
      "Type": "AppEvents",
      "AppRoleInstance": "{role instance value}",
      "AppRoleName": "Web",
      "ClientCity": "San Jose",
      "ClientCountryOrRegion": "United States",
      "ClientIP": "0.0.0.0",
      "ClientOS": "Windows_NT 10.0.14393",
      "ClientStateOrProvince": "California",
      "ClientType": "PC",
      "IKey": "{iKey}",
      "_BilledSize": 742,
      "OperationId": "{long operation id}",
      "ParentId": "{long operation id}",
      "SDKVersion": "node:1.8.10",
      "Properties": {
        "myCustomProperty1": "This is my custom property",
        "myCustomProperty2": "And here is another.",
        "now": "2021-05-04T19:12:36.185Z"
      },
      "Name": "my custom event",
      "ItemCount": 1
    }
  ]
}

```
...based on this log payload: 
```
{
	"timestamp [UTC]": "2021-05-04T15:59:38.12Z",
	"name": "my custom event",
	"itemType": "customEvent",
	"customDimensions": {"myCustomProperty1":"This is my custom property","myCustomProperty2":"And here is another.","now":"2021-05-04T15:59:38.1190000Z"},
	"client_Type": "PC",
	"client_OS": "Darwin 20.4.0",
	"client_IP": "0.0.0.0",
	"client_City": "city of server",
	"client_StateOrProvince": "state of server",
	"client_CountryOrRegion": "United States",
	"cloud_RoleName": "Web",
	"cloud_RoleInstance": "{uuid of server}",
	"appId": "{uuid of app}",{
	"appName": "/subscriptions/{server id}/resourcegroups/{name of resource group}/providers/microsoft.insights/components/{function app name}",
	"iKey": "{iKey}",
	"sdkVersion": "node:1.8.10",
	"itemId": "{item id}",
	"itemCount": 1
	"_ResourceId": "/subscriptions/{subscription id}/resourcegroups/{name of resource group}/providers/microsoft.insights/components/{function app name}"
}

```
