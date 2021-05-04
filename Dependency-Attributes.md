## Dependency Attribute to Span Attribute Mapping

| Azure Log Attribute | Azure Dependency Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp |  time |  timestamp | yes | no | Need to convert to epoch |
| id |  Id |  id | yes  | no | Identifier of a dependency call instance. Used for correlation with the request telemetry item corresponding to this dependency call. |
| name  | Name  | name | yes | no | Name of the command initiated with this dependency call. Low cardinality value. Examples are stored procedure name and URL path template. |
| type | DependencyType | dependency.type | yes | no  |  Dependency type name. Low cardinality value for logical grouping of dependencies and interpretation of other fields like commandName and resultCode. Examples are SQL, Azure table, and HTTP. |
| itemType | Type  | log.type  | yes  | no | app insights log type origin |
| data | Data | db.statement or http.url  | yes | no | Command initiated by this dependency call. Examples are SQL statement and HTTP URL with all query parameters. |
| target | Target | db.target or http.target | yes | no | Target site of a dependency call. Examples are server name, host address.|
| duration | DurationMs | duration.ms| yes |  no |  Request duration in format: DD.HH:MM:SS.MMMMMM. Must be less than 1000 days.|
| success | Success | success  | yes  | no |  Indication of successful or unsuccessful call. |
| resultCode | ResultCode | db.responseCode or http.responseCode  |  yes | no | Result code of a dependency call. Examples are SQL error code and HTTP status code.|
| itemType | | | |   |   |
| operation_Name  |  OperationName |  *service.name  | yes | no |  The name of the entity that created this span. |
| operation_Id | OperationId | traceId  | yes  | no | Unique identifier shared by all spans within a single trace. |
| operation_ParentId | OperationParentId | parentId  | yes  | no | The id of the caller of this span. This value is `null` if this is the root span. |
| iKey  | IKey  |   |  | yes | This maps to the app insights integration key. |

dependencies payload in logs: 
```
{
	"timestamp": "2021-05-04T22:01:10.94Z",
	"id": "88e4eef6ee2742afa94540013160b78b",
	"target": "{target property of client.trackDependency}",
	"type": "{dependencyTypeName property of client.trackDependency}",
	"name": "{name property of client.trackDependency}",
	"success": "True",
	"duration": "231",
	"performanceBucket": "<250ms",
	"itemType": "dependency",
	"operation_Id": "{long operation id}",
	"operation_ParentId": "{long operation id}",
	"client_Type": "PC",
	"client_OS": "Windows_NT 10.0.14393",
	"client_IP": "0.0.0.0",
	"client_City": "San Jose",
	"client_StateOrProvince": "California",
	"client_CountryOrRegion": "United States",
	"cloud_RoleName": "Web",
	"cloud_RoleInstance": "{role instance id}",
	"appId": "{app uuid4}",
	"appName": "/subscriptions/{subscription id}/resourcegroups/{resource group name}/providers/microsoft.insights/components/{function app name}",
	"iKey": "{ikey uuid4}",
	"sdkVersion": "node:1.8.10",
	"itemId": "{item id}",
	"itemCount": "1",
	"_ResourceId": "/subscriptions/{subscription id}/resourcegroups/{resource group name}/providers/microsoft.insights/components/{function app name}",
}
``` 

Event Hub Message AppDependencies payload:
```
{
  "records": [
    {
      "time": "2021-05-04T22:01:10.9400000Z",
      "resourceId": "/SUBSCRIPTIONS/{subscription id}/RESOURCEGROUPS/{resource group in all caps}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{function app name in all caps}",
      "ResourceGUID": "{resource uuid4}",
      "Type": "AppDependencies",
      "AppRoleInstance": "{role instance id}",
      "AppRoleName": "Web",
      "ClientCity": "San Jose",
      "ClientCountryOrRegion": "United States",
      "ClientIP": "0.0.0.0",
      "ClientOS": "Windows_NT 10.0.14393",
      "ClientStateOrProvince": "California",
      "ClientType": "PC",
      "IKey": "{iKey value}",
      "_BilledSize": 786,
      "OperationId": "{long operation id}",
      "ParentId": "{long operation id}",
      "SDKVersion": "node:1.8.10",
      "Id": "{id value}",
      "Target": "{target property of client.trackDependency}",
      "DependencyType": "{dependencyTypeName property of client.trackDependency}",
      "Name": "{name property of client.trackDependency}",
      "Success": true,
      "DurationMs": 231,
      "PerformanceBucket": "<250ms",
      "ItemCount": 1
    }
  ]
}
```

#### Reference
- [Azure dependency data model](https://docs.microsoft.com/en-us/azure/azure-monitor/app/data-model-dependency-telemetry)