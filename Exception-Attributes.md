## Exception Attribute to Span Attribute Mapping

| Azure Log Attribute | Azure AppExceptions Attribute | NR Span Attribute |  Always Available | Discard |  Notes/Definition |
|--|---|---|---|---|--|
| timestamp | TimeGenerated |  timestamp | yes | no | Need to convert to epoch |
| problemId |  ProblemId |  id | yes  | no | Exception message |
| handledAt | HandledAt |  | no | yes  | Where the exception was seen (string) |
| type | Type |  | yes | no  | Name of the Azure Monitor table (AppException)  |
| message | Message | error.message | no | yes  | Exception message |
| assembly |  Assembly |   | yes  | no | Can be a pointer to a file and line number of where the exception is thrown. If an uncaught error, it manifests as Azure-specific data: "System.Private.CoreLib, Version=4.0.0.0, Culture=neutral, PublicKeyToken={tokenValue}" |
| method | Method |  | yes | yes | Exception method, likely in the form of `Microsoft.Azure.WebJobs.Host.FunctionInvocationException` for unhandled errors |
| | ExceptionType |  | yes | no  |  Type of exception. "Error" for caught exceptions, and something like  `Microsoft.Azure.WebJobs.Host.FunctionInvocationException` for uncaught. |
| outerType | OuterType |  | yes | yes | Type of the outer exception. "Error" for caught exceptions, and something like  `Microsoft.Azure.WebJobs.Host.FunctionInvocationException` for uncaught. |
| outerMessage | OuterMessage | error.class(?) | yes |  no | Message of the outer exception. Short string description of error, not as useful as stack trace. |
| outerAssembly | OuterAssembly |   | yes  | yes(?) | Assembly of the outer exception. Likely the same as Assembly |
| outerMethod | OuterMethod |   |  yes | yes(?) | Method of the outer exception. (`System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw`) |
| innermostType | InnermostType |  | yes |  yes |  Type of the innermost exception. Looks to be the same as type ("Microsoft.Azure.WebJobs.Script.Workers.Rpc.RpcException") |
| innermostMessage  |  InnermostMessage |  error.message | yes | no |  Stack trace, should be kept. |
| innermostAssembly | InnermostAssembly | | no | yes | (Same as Assembly and OuterAssembly in tests) |
| innermostMethod | InnermostMethod | | no | yes | (Same as Method and OuterMethod in tests) |
| severityLevel | SeverityLevel | (DT doesn't seem to have an equivalent)  | yes  | ? | integer |
| details | Details |   | yes  | no | Array of at least one object, including a parsed stack trace. |
| properties | Properties | | no | yes | Application-defined  properties. Part of the AppExceptions definition...though not always present in payloads. |
| itemType | ItemType  | *log.type | yes  | no | In practice, "exception" or "Error" if caught. |
| customDimensions  |   |    | no | ? |  Application-defined properties |
| customMeasurements |  |  | no  | ? | Application-defined measurements |
| operation_Name  | OperationName | name | yes | no | Application-defined name of the overall operation. The OperationName values typically match the Name values for AppRequests. |
| operation_Id  | OperationId |  trace.id | yes | no | Application-defined operation ID. Effectively, [ID of the distributed trace](https://docs.microsoft.com/en-us/azure/azure-monitor/app/correlation)  |
| operation_ParentId  | ParentId  | parent.id | yes | no | ID of the parent span in a distributed trace |
| client_Type  | ClientType |   | yes | yes | Machine type of the server where the function was invoked. |
| client_IP  |  ClientIP  |   | yes | yes | IP of the machine where the function was invoked. Typically, 0.0.0.0 |
| client_City  |  ClientCity |   | yes | yes | Text string of GeoIP city (of data center) |
| client_StateOrProvince  | ClientStateOrProvince |   | yes | no | Text string of GeoIP state (of data center?) |
| client_CountryOrRegion  |  ClientCountryOrRegion |   | yes | no | Text string of GeoIP country (of data center?) |
| cloud_RoleName  |  AppRoleName | appName  | yes | no | Azure execution role |
| cloud_RoleInstance  |  AppRoleInstance |   | yes | yes | execution role ID |
| appId  | ResourceGUID  |  entityGuid | yes | no | Function application ID |
| appName  |   | (see operation_Name and cloud_RoleName) | yes | yes | Function application name (transformed as AppRoleName) |
| iKey  | IKey  |   | yes | yes | This maps to the app insights integration key. |
| sdkVersion  | SDKVersion  |   | yes | yes | Azure SDK version |
| itemId  |   |   | yes | yes | UUID4 of...maybe the function app? Not present in App Insights log attribute. |
| itemCount  |   |   | yes  | yes | Not sure what's being counted here. Not present in App Insights log attribute. |


Example AppException payload from Event Hub: 
```
{
  "records": [
    {
      "time": "2021-05-05T16:44:56.8020000Z",
      "resourceId": "/SUBSCRIPTIONS/{subscription ID}/RESOURCEGROUPS/{resource group name}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{function app name}",
      "ResourceGUID": "{resource GUID}",
      "Type": "AppExceptions",
      "AppRoleInstance": "{role instance ID}",
      "AppRoleName": "Web",
      "ClientCity": "San Jose",
      "ClientCountryOrRegion": "United States",
      "ClientIP": "0.0.0.0",
      "ClientOS": "Windows_NT 10.0.14393",
      "ClientStateOrProvince": "California",
      "ClientType": "PC",
      "IKey": "{iKey}",
      "_BilledSize": 3379,
      "OperationId": "{long operation id}",
      "ParentId": "{long operation id}",
      "SDKVersion": "node:1.8.10",
      "Details": [
        {
          "severityLevel": "Error",
          "outerId": "0",
          "message": "Error: Throwing an uncaught error on purpose.",
          "type": "Error",
          "id": "0",
          "parsedStack": [
            {
              "assembly": "at module.exports (C:\\home\\site\\wwwroot\\HttpExample\\index.js:266:43)",
              "method": "module.exports",
              "level": 0,
              "line": 266,
              "fileName": "C:\\home\\site\\wwwroot\\HttpExample\\index.js"
            },
            {
              "assembly": "at WorkerChannel.invocationRequest (C:\\Program Files (x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\node\\worker-bundle.js:18579:26)",
              "method": "WorkerChannel.invocationRequest (C:\\Program Files",
              "level": 1,
              "line": 18579,
              "fileName": "x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\node\\worker-bundle.js"
            },
            {
              "assembly": "at ClientDuplexStream.<anonymous> (C:\\Program Files (x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\node\\worker-bundle.js:18359:30)",
              "method": "ClientDuplexStream.<anonymous> (C:\\Program Files",
              "level": 2,
              "line": 18359,
              "fileName": "x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\node\\worker-bundle.js"
            },
            {
              "assembly": "at ClientDuplexStream.emit (events.js:314:20)",
              "method": "ClientDuplexStream.emit",
              "level": 3,
              "line": 314,
              "fileName": "events.js"
            },
            {
              "assembly": "at addChunk (_stream_readable.js:297:12)",
              "method": "addChunk",
              "level": 4,
              "line": 297,
              "fileName": "_stream_readable.js"
            },
            {
              "assembly": "at readableAddChunk (_stream_readable.js:272:9)",
              "method": "readableAddChunk",
              "level": 5,
              "line": 272,
              "fileName": "_stream_readable.js"
            },
            {
              "assembly": "at ClientDuplexStream.Readable.push (_stream_readable.js:213:10)",
              "method": "ClientDuplexStream.Readable.push",
              "level": 6,
              "line": 213,
              "fileName": "_stream_readable.js"
            },
            {
              "assembly": "at Object.onReceiveMessage (C:\\Program Files (x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\node\\worker-bundle.js:22913:19)",
              "method": "Object.onReceiveMessage (C:\\Program Files",
              "level": 7,
              "line": 22913,
              "fileName": "x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\node\\worker-bundle.js"
            },
            {
              "assembly": "at InterceptingListener.module.exports.InterceptingListener.recvMessageWithContext (C:\\Program Files (x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\node\\worker-bundle.js:22223:19)",
              "method": "InterceptingListener.module.exports.InterceptingListener.recvMessageWithContext (C:\\Program Files",
              "level": 8,
              "line": 22223,
              "fileName": "x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\node\\worker-bundle.js"
            },
            {
              "assembly": "at C:\\Program Files (x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\node\\worker-bundle.js:22323:14",
              "method": "C:\\Program Files",
              "level": 9,
              "line": 22323,
              "fileName": "x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\node\\worker-bundle.js"
            }
          ]
        }
      ],
      "ProblemId": "Error at module.exports",
      "ExceptionType": "Error",
      "Assembly": "at module.exports (C:\\home\\site\\wwwroot\\HttpExample\\index.js:266:43)",
      "Method": "module.exports",
      "OuterType": "Error",
      "OuterMessage": "Error: Throwing an uncaught error on purpose.",
      "OuterAssembly": "at module.exports (C:\\home\\site\\wwwroot\\HttpExample\\index.js:266:43)",
      "OuterMethod": "module.exports",
      "InnermostType": "Error",
      "InnermostMessage": "Error: Throwing an uncaught error on purpose.",
      "InnermostAssembly": "at module.exports (C:\\home\\site\\wwwroot\\HttpExample\\index.js:266:43)",
      "InnermostMethod": "module.exports",
      "SeverityLevel": 3,
      "ItemCount": 1
    }
  ]
}
```
Example log payload: 
```
{
	"timestamp [UTC]": "2021-05-05T19:55:18.155Z",
	"problemId": "Error at module.exports",
	"type": "Error",
	"assembly": "at module.exports (C:\home\site\wwwroot\HttpExample\index.js:266:43)",
	"method": "module.exports",
	"outerType": "Error",
	"outerMessage": "TypeError: Cannot read property 'does' of undefined",
	"outerAssembly": "at module.exports (C:\home\site\wwwroot\HttpExample\index.js:266:43)",
	"outerMethod": "module.exports",
	"innermostType": "Error",
	"innermostMessage": "TypeError: Cannot read property 'does' of undefined",
	"innermostAssembly": "at module.exports (C:\home\site\wwwroot\HttpExample\index.js:266:43)",
	"innermostMethod": "module.exports",
	"severityLevel": 3,
	"details": [{"severityLevel":"Error","outerId":"0","message":"TypeError: Cannot read property 'does' of undefined","type":"Error","id":"0","parsedStack":[{"assembly":"at module.exports (C:\\home\\site\\wwwroot\\HttpExample\\index.js:266:43)","method":"module.exports","level":0,"line":266,"fileName":"C:\\home\\site\\wwwroot\\HttpExample\\index.js"},{"assembly":"at WorkerChannel.invocationRequest (C:\\Program Files (x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\\node\\worker-bundle.js:18579:26)","method":"WorkerChannel.invocationRequest (C:\\Program Files","level":1,"line":18579,"fileName":"x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\\node\\worker-bundle.js"},{"assembly":"at ClientDuplexStream.<anonymous> (C:\\Program Files (x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\\node\\worker-bundle.js:18359:30)","method":"ClientDuplexStream.<anonymous> (C:\\Program Files","level":2,"line":18359,"fileName":"x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\\node\\worker-bundle.js"},{"assembly":"at ClientDuplexStream.emit (events.js:314:20)","method":"ClientDuplexStream.emit","level":3,"line":314,"fileName":"events.js"},{"assembly":"at addChunk (_stream_readable.js:297:12)","method":"addChunk","level":4,"line":297,"fileName":"_stream_readable.js"},{"assembly":"at readableAddChunk (_stream_readable.js:272:9)","method":"readableAddChunk","level":5,"line":272,"fileName":"_stream_readable.js"},{"assembly":"at ClientDuplexStream.Readable.push (_stream_readable.js:213:10)","method":"ClientDuplexStream.Readable.push","level":6,"line":213,"fileName":"_stream_readable.js"},{"assembly":"at Object.onReceiveMessage (C:\\Program Files (x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\\node\\worker-bundle.js:22913:19)","method":"Object.onReceiveMessage (C:\\Program Files","level":7,"line":22913,"fileName":"x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\\node\\worker-bundle.js"},{"assembly":"at InterceptingListener.module.exports.InterceptingListener.recvMessageWithContext (C:\\Program Files (x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\\node\\worker-bundle.js:22223:19)","method":"InterceptingListener.module.exports.InterceptingListener.recvMessageWithContext (C:\\Program Files","level":8,"line":22223,"fileName":"x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\\node\\worker-bundle.js"},{"assembly":"at C:\\Program Files (x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\\node\\worker-bundle.js:22323:14","method":"C:\\Program Files","level":9,"line":22323,"fileName":"x86)\\SiteExtensions\\Functions\\3.0.15571\\workers\\node\\worker-bundle.js"}]}],
	"itemType": "exception",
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
	"appId": "{app id}",
	"appName": "/subscriptions/{subscription id}/resourcegroups/{resource group name}/providers/microsoft.insights/components/{function app name}",
	"iKey": "d7d28b26-50fa-411d-8ce9-81218ecafba6",
	"sdkVersion": "node:1.8.10",
	"itemId": "{item id}",
	"itemCount": "1",
	"_ResourceId": "/subscriptions/{subscription id}/resourcegroups/{resource group name}/providers/microsoft.insights/components/{function app name}"
}
```

#### Reference
- [Azure exception data model](https://docs.microsoft.com/en-us/azure/azure-monitor/app/data-model-exception-telemetry)