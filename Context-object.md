Logged from Azure function during typical invocation. There doesn't seem to be an equivalent Azure log type, but we could capture these with custom events: 

| Azure Log Attribute | NR Span Attribute | Always Available | Discard |  Notes/Definition |
|--|---|---|---|--|
| invocationId | | yes | no | uuid4 of invocation |
| traceContext | | yes | no | Object: {traceparent, tracestate, attributes} |
| executionContext | | yes | no | Object: {invocationId, functionName, functionDirectory} |
| bindings | | yes | yes | Object: {req: request object} |
| bindingData | | yes | yes | Object: {invocationId, query params by name, headers, sys object: {methodName, utcNow, randGuid}} |
| bindingDefinitions | | yes | yes | Array of objects describing name, type, and direction of bindings |
| req | | yes | yes | typical request object: method, url, originalUrl, headers, query, params, body, rawBody |
| res | | yes | yes | typical response object  |

```
{
	invocationId: '',
	traceContext: {
		traceparent: '',
		tracestate: '',
		attributes: {}
		},
	executionContext: {
		invocationId: '',
		functionName: 'HttpExample',
		functionDirectory: 'C:\\home\\site\\wwwroot\\HttpExample'
	},
	bindings: {
		req: {
			method: 'GET',
			url: '{url of function}',
			originalUrl: '{url of function}',
			headers: [Object],
			query: [Object],
			params: {},
			body: undefined,
			rawBody: undefined
		}
	},
	log: [Function] {
		error: [Function: error],
		warn: [Function: warn],
		info: [Function: info],
		verbose: [Function: verbose]
	},
	bindingData: {
		invocationId: '',
		err: 'noError',
		query: { err: 'noError' },
		headers: {},
		sys: {
			methodName: 'HttpExample',
			utcNow: '2021-04-14T20:43:23.125Z',
			randGuid: '7b3bdec2-32f1-4ecb-b995-dbe4458dcd03'
		}
	},
	bindingDefinitions: [
		{
			name: 'req',
			type: 'httpTrigger',
			direction: 'in'
		},
		{
			name: 'res',
			type: 'http',
			direction: 'out'
		}
	],
	done: [Function],
	req: Request {},
	res: Response {}
}
```