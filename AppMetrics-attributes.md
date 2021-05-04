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
	"itemId": "4e133935-ad33-11eb-a7ab-00155dd07527",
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
