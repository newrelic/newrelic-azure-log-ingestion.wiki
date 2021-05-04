EventHub payload, given this custom event:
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
via a client.trackEvent(customEventObject) call:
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