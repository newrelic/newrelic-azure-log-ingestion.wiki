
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
