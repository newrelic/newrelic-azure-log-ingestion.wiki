## Azure Attributes to Span Attribute Mapping

| Azure Log Attribute | Azure Request Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Description |
|--|---|---|---|---|--|
| timestamp | time |  timestamp |  yes | no | Need to convert to epoch |
| id |  Id |  id | yes  | no | Identifier of a request call instance. Used for correlation between request and other telemetry items |
| name  | Name  | name | yes | no | Name of individual span |
| url | Url | *http.url | yes | no | Request URL with all query string parameters |
| source | Source | *http.source | no | no | Source of the request. Examples are the instrumentation key of the caller or the ip address of the caller|
| httpMethod | HttpMethod | *http.method | no | no | Request URL with all query string parameters |
| httpPath | HttpPath | *http.path | no | no | Request URL with all query string parameters |
| performanceBucket | PerformanceBucket | | yes | ? | Amount of server response times that fall within a certain window (bucket) of time |
| itemType | Type  | *log.type | yes  | no | App insights log type origin |
| success | Success | success  | yes  | no |  Indication of successful or unsuccessful call. |
| resultCode |  ResultCode |  *http.resultCode |  yes | no | Result code of a dependency call. Examples are SQL error code and HTTP status code. |
| duration |  DurationMs | duration.ms | yes | no | Duration of this span in milliseconds. |
| operation_Name  |  OperationName |  *service.name  | yes | no | The name of the entity that created this span. |
| operation_Id | OperationId | traceId  | yes  | no | Unique identifier shared by all spans within a single trace. |
| operation_ParentId | OperationParentId | parentId  | yes  | no | The id of the caller of this span. This value is `null` if this is the root span. |
| appName | _ResourceId |  |  yes | ? | This may be a duplicate attribute. |
| iKey  | IKey  |   |  | yes | This maps to the app insights integration key. |

### Reference

* [Azure request data model](https://docs.microsoft.com/en-us/azure/azure-monitor/app/data-model-request-telemetry)

* example request: 
```
{
  "records": [
    {
      "time": "2021-04-29T22:41:14.1238381Z",
      "resourceId": "/SUBSCRIPTIONS/subscriptionID goes here/RESOURCEGROUPS/resource group goes here/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{function app name}",
      "ResourceGUID": "resourceGuid",
      "Type": "AppRequests",
      "AppRoleInstance": "very long id string",
      "AppRoleName": "functionAppName goes here",
      "ClientCity": "Portland",
      "ClientCountryOrRegion": "United States",
      "ClientIP": "0.0.0.0",
      "ClientStateOrProvince": "Oregon",
      "ClientType": "PC",
      "IKey": "iKeyValue",
      "_BilledSize": 1082,
      "OperationName": "{function name}",
      "OperationId": "operationIdValue",
      "ParentId": "operationIdValue",
      "SDKVersion": "azurefunctions: 3.0.15571.0",
      "Properties": {
        "LogLevel": "Information",
        "HttpPath": "/api/{function name goes here}",
        "FunctionExecutionTimeMs": "4.7239",
        "TriggerReason": "This function was programmatically called via the host APIs.",
        "InvocationId": "invocationIdValue",
        "ProcessId": "8912",
        "Category": "Host.Results",
        "HttpMethod": "GET",
        "FullName": "Functions.{function name}",
        "HostInstanceId": "hostInstanceIdValue"
      },
      "Id": "09d760d34d75e847",
      "Name": "{function name}",
      "Url": "https://{function app name}.azurewebsites.net/api/{function name}",
      "Success": true,
      "ResultCode": "200",
      "DurationMs": 9.1593,
      "PerformanceBucket": "<250ms",
      "ItemCount": 1
    }
  ]
}
```