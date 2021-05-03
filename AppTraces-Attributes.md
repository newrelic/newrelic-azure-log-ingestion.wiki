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
      "time": "2021-04-30T16:11:14.9011503Z",
      "resourceId": "/SUBSCRIPTIONS/{subscription uuid4}/RESOURCEGROUPS/{upper-case name of resource group}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{upper-case name of function app}",
      "ResourceGUID": "{uuid4 of resource}",
      "Type": "AppTraces",
      "AppRoleInstance": "{id of role instance}",
      "AppRoleName": "throwerror",
      "ClientIP": "0.0.0.0",
      "ClientType": "PC",
      "IKey": "{iKey}",
      "_BilledSize": 803,
      "SDKVersion": "azurefunctions: 3.0.15571.0",
      "Properties": {
        "HostInstanceId": "{host instance uuid4}",
        "ProcessId": "2600",
        "LogLevel": "Information",
        "Category": "Host.LanguageWorkerConfig",
        "prop__{OriginalFormat}": "FUNCTIONS_WORKER_RUNTIME set to node. Skipping WorkerConfig for language:java"
      },
      "Message": "FUNCTIONS_WORKER_RUNTIME set to node. Skipping WorkerConfig for language:java",
      "SeverityLevel": 1,
      "ItemCount": 1
    },
    {
      "time": "2021-04-30T16:11:14.9021116Z",
      "resourceId": "/SUBSCRIPTIONS/{subscription uuid4}/RESOURCEGROUPS/{upper-case name of resource group}/PROVIDERS/MICROSOFT.INSIGHTS/COMPONENTS/{upper-case name of function app}",
      "ResourceGUID": "{uuid4 of resource}",
      "Type": "AppTraces",
      "AppRoleInstance": "{id of role instance}",
      "AppRoleName": "throwerror",
      "ClientIP": "0.0.0.0",
      "ClientType": "PC",
      "IKey": "{iKey}",
      "_BilledSize": 815,
      "SDKVersion": "azurefunctions: 3.0.15571.0",
      "Properties": {
        "HostInstanceId": "{host instance uuid4}",
        "ProcessId": "2600",
        "LogLevel": "Information",
        "Category": "Host.LanguageWorkerConfig",
        "prop__{OriginalFormat}": "FUNCTIONS_WORKER_RUNTIME set to node. Skipping WorkerConfig for language:powershell"
      },
      "Message": "FUNCTIONS_WORKER_RUNTIME set to node. Skipping WorkerConfig for language:powershell",
      "SeverityLevel": 1,
      "ItemCount": 1
    }
]
```
That's two traces out of a sample set of 34. These are all mostly similar except for process id, size, message, and Properties `props__` properties. A sample of Message properties in different traces from one invocation: 

```

"FUNCTIONS_WORKER_RUNTIME set to node. Skipping WorkerConfig for language:java",
"FUNCTIONS_WORKER_RUNTIME set to node. Skipping WorkerConfig for language:powershell",
"Initializing Warmup Extension.",
"Initializing Host. OperationId: '{operation uuid}'.",
"Host initialization: ConsecutiveErrors=0, StartupCount=3, OperationId=f5195940-c4d4-443d-b790-e558051ee5f6",
"ApplicationInsightsLoggerOptions\r\n{\r\n  \"SamplingSettings\": {\r\n    \"EvaluationInterval\": \"00:00:15\",\r\n    \"InitialSamplingPercentage\": 100.0,\r\n    \"MaxSamplingPercentage\": 100.0,\r\n    \"MaxTelemetryItemsPerSecond\": 20.0,\r\n    \"MinSamplingPercentage\": 0.1,\r\n    \"MovingAverageRatio\": 0.25,\r\n    \"SamplingPercentageDecreaseTimeout\": \"00:02:00\",\r\n    \"SamplingPercentageIncreaseTimeout\": \"00:15:00\"\r\n  },\r\n  \"SamplingExcludedTypes\": null,\r\n  \"SamplingIncludedTypes\": null,\r\n  \"SnapshotConfiguration\": null,\r\n  \"EnablePerformanceCountersCollection\": true,\r\n  \"HttpAutoCollectionOptions\": {\r\n    \"EnableHttpTriggerExtendedInfoCollection\": true,\r\n    \"EnableW3CDistributedTracing\": true,\r\n    \"EnableResponseHeaderInjection\": true\r\n  },\r\n  \"LiveMetricsInitializationDelay\": \"00:00:15\",\r\n  \"EnableLiveMetrics\": true,\r\n  \"EnableDependencyTracking\": true,\r\n  \"DependencyTrackingOptions\": null\r\n}",
"LoggerFilterOptions\r\n{\r\n  \"MinLevel\": \"None\",\r\n  \"Rules\": [\r\n    {\r\n      \"ProviderName\": null,\r\n      \"CategoryName\": null,\r\n      \"LogLevel\": null,\r\n      \"Filter\": \"<AddFilter>b__0\"\r\n    },\r\n    {\r\n      \"ProviderName\": \"Microsoft.Azure.WebJobs.Script.WebHost.Diagnostics.SystemLoggerProvider\",\r\n      \"CategoryName\": null,\r\n      \"LogLevel\": \"None\",\r\n      \"Filter\": null\r\n    },\r\n    {\r\n      \"ProviderName\": \"Microsoft.Azure.WebJobs.Script.WebHost.Diagnostics.SystemLoggerProvider\",\r\n      \"CategoryName\": null,\r\n      \"LogLevel\": null,\r\n      \"Filter\": \"<AddFilter>b__0\"\r\n    },\r\n    {\r\n      \"ProviderName\": \"Microsoft.Azure.WebJobs.Logging.ApplicationInsights.ApplicationInsightsLoggerProvider\",\r\n      \"CategoryName\": null,\r\n      \"LogLevel\": \"Trace\",\r\n      \"Filter\": null\r\n    }\r\n  ]\r\n}",
"LoggerFilterOptions\r\n{\r\n  \"MinLevel\": \"None\",\r\n  \"Rules\": [\r\n    {\r\n      \"ProviderName\": null,\r\n      \"CategoryName\": null,\r\n      \"LogLevel\": null,\r\n      \"Filter\": \"<AddFilter>b__0\"\r\n    },\r\n    {\r\n      \"ProviderName\": \"Microsoft.Azure.WebJobs.Script.WebHost.Diagnostics.SystemLoggerProvider\",\r\n      \"CategoryName\": null,\r\n      \"LogLevel\": \"None\",\r\n      \"Filter\": null\r\n    },\r\n    {\r\n      \"ProviderName\": \"Microsoft.Azure.WebJobs.Script.WebHost.Diagnostics.SystemLoggerProvider\",\r\n      \"CategoryName\": null,\r\n      \"LogLevel\": null,\r\n      \"Filter\": \"<AddFilter>b__0\"\r\n    },\r\n    {\r\n      \"ProviderName\": \"Microsoft.Azure.WebJobs.Logging.ApplicationInsights.ApplicationInsightsLoggerProvider\",\r\n      \"CategoryName\": null,\r\n      \"LogLevel\": \"Trace\",\r\n      \"Filter\": null\r\n    }\r\n  ]\r\n}",
"FunctionResultAggregatorOptions\r\n{\r\n  \"BatchSize\": 1000,\r\n  \"FlushTimeout\": \"00:00:30\",\r\n  \"IsEnabled\": true\r\n}",
"SingletonOptions\r\n{\r\n  \"LockPeriod\": \"00:00:15\",\r\n  \"ListenerLockPeriod\": \"00:01:00\",\r\n  \"LockAcquisitionTimeout\": \"10675199.02:48:05.4775807\",\r\n  \"LockAcquisitionPollingInterval\": \"00:00:05\",\r\n  \"ListenerLockRecoveryPollingInterval\": \"00:01:00\"\r\n}",
"HttpOptions\r\n{\r\n  \"DynamicThrottlesEnabled\": true,\r\n  \"MaxConcurrentRequests\": 100,\r\n  \"MaxOutstandingRequests\": 200,\r\n  \"RoutePrefix\": \"api\"\r\n}",
"Starting JobHost",
"Starting Host (HostId=throwerror, InstanceId={host instance uuid4}, Version=3.0.15571.0, ProcessId=2600, AppDomainId=1, InDebugMode=False, InDiagnosticMode=False, FunctionsExtensionVersion=~3)",
"Loading functions metadata",
"FUNCTIONS_WORKER_RUNTIME set to node. Skipping WorkerConfig for language:java",
"FUNCTIONS_WORKER_RUNTIME set to node. Skipping WorkerConfig for language:powershell",
"1 functions loaded",
"Worker process started and initialized.",
"Generating 1 job function(s)",
"Found the following functions:\r\nHost.Functions.HttpExample",
"Initializing function HTTP routes\r\nMapped function route 'api/HttpExample' [get,post] to 'HttpExample'",
"Host initialized (11ms)",
"Host started (11ms)",
"Job host started",
"Host Status: {\r\n  \"id\": \"throwerror\",\r\n  \"state\": \"Running\",\r\n  \"version\": \"3.0.15571.0\",\r\n  \"versionDetails\": \"3.0.15571 Commit hash: 3ed43864b7512c9138e589fc5b7724a9724e9b65\",\r\n  \"platformVersion\": \"93.0.7.61\",\r\n  \"instanceId\": \"{id of role instance}\",\r\n  \"computerName\": \"DW0-HR0-1026-10\",\r\n  \"processUptime\": 345228,\r\n  \"extensionBundle\": {\r\n    \"id\": \"Microsoft.Azure.Functions.ExtensionBundle\",\r\n    \"version\": \"1.8.1\"\r\n  }\r\n}",
"ApplicationInsights:Sender [",
"'Could not find ICACLS in expected location! This is necessary to use disk retry mode on Windows.'",
"]",
"ApplicationInsights:Sender [",
"'Ignoring request to enable disk retry mode. Sufficient file protection capabilities were not detected.'",
"]",
"Host Status: {\r\n  \"id\": \"throwerror\",\r\n  \"state\": \"Running\",\r\n  \"version\": \"3.0.15571.0\",\r\n  \"versionDetails\": \"3.0.15571 Commit hash: 3ed43864b7512c9138e589fc5b7724a9724e9b65\",\r\n  \"platformVersion\": \"93.0.7.61\",\r\n  \"instanceId\": \"{id of role instance}\",\r\n  \"computerName\": \"DW0-HR0-1026-10\",\r\n  \"processUptime\": 345466,\r\n  \"extensionBundle\": {\r\n    \"id\": \"Microsoft.Azure.Functions.ExtensionBundle\",\r\n    \"version\": \"1.8.1\"\r\n  }\r\n}",
"Host Status: {\r\n  \"id\": \"throwerror\",\r\n  \"state\": \"Running\",\r\n  \"version\": \"3.0.15571.0\",\r\n  \"versionDetails\": \"3.0.15571 Commit hash: 3ed43864b7512c9138e589fc5b7724a9724e9b65\",\r\n  \"platformVersion\": \"93.0.7.61\",\r\n  \"instanceId\": \"{id of role instance}\",\r\n  \"computerName\": \"DW0-HR0-1026-10\",\r\n  \"processUptime\": 346217,\r\n  \"extensionBundle\": {\r\n    \"id\": \"Microsoft.Azure.Functions.ExtensionBundle\",\r\n    \"version\": \"1.8.1\"\r\n  }\r\n}",
"Host lock lease acquired by instance ID 'fa25d5bbace53ebdf6e9a454d7ba6639'.",

```