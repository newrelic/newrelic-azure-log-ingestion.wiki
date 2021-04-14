```
{
	invocationId: 'd350b45d-cbdc-481a-b23d-cca037f3eb1c',
	traceContext: {
		traceparent: '00-cdb77c928d987443a61cf74aa78327de-ca4376abf2c99240-00',
		tracestate: '',
		attributes: {}
		},
	executionContext: {
		invocationId: 'd350b45d-cbdc-481a-b23d-cca037f3eb1c',
		functionName: 'HttpExample',
		functionDirectory: 'C:\\home\\site\\wwwroot\\HttpExample'},
		bindings: {
			req: {
				method: 'GET',
				url: 'https://throwerror.azurewebsites.net/api/httpexample?err=noError',
				originalUrl: 'https://throwerror.azurewebsites.net/api/httpexample?err=noError',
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
			invocationId: 'd350b45d-cbdc-481a-b23d-cca037f3eb1c',
			err: 'noError',
			query: { err: 'noError' },
			headers: {
				accept: 'text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9',
				'accept-Encoding': 'gzip, deflate, br',
				'accept-Language': 'en-US,en;q=0.9',
				connection: 'Keep-Alive',
				host: 'throwerror.azurewebsites.net',
				'max-Forwards': '9',
				'user-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 11_2_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/89.0.4389.114 Safari/537.36',
				'sec-ch-ua': '"Google Chrome";v="89", "Chromium";v="89", ";Not A Brand";v="99"',
				'sec-ch-ua-mobile': '?0',
				'upgrade-insecure-requests': '1',
				'sec-fetch-site': 'none',
				'sec-fetch-mode': 'navigate',
				'sec-fetch-user': '?1',
				'sec-fetch-dest': 'document',
				'x-WAWS-Unencoded-URL': '/api/httpexample?err=noError',
				'cLIENT-IP': '10.0.32.8:55677',
				'x-ARR-LOG-ID': '81278547-8710-4897-89bf-b41b65bc9d18',
				'x-SITE-DEPLOYMENT-ID': 'throwError',
				'wAS-DEFAULT-HOSTNAME': 'throwerror.azurewebsites.net',
				'x-Original-URL': '/api/httpexample?err=noError',
				'x-Forwarded-For': '173.75.47.113:56690',
				'x-ARR-SSL': '2048|256|C=US, O=Microsoft Corporation, CN=Microsoft RSA TLS CA 01|CN=*.azurewebsites.net',
				'x-Forwarded-Proto': 'https',
				'x-AppService-Proto': 'https',
				'x-Forwarded-TlsVersion': '1.2',
				'dISGUISED-HOST': 'throwerror.azurewebsites.net'
			},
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
		req: Request {
			method: 'GET',
			url: 'https://throwerror.azurewebsites.net/api/httpexample?err=noError',
			originalUrl: 'https://throwerror.azurewebsites.net/api/httpexample?err=noError',
			headers: {
				accept: 'text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9',
				'accept-encoding': 'gzip, deflate, br',
				'accept-language': 'en-US,en;q=0.9',
				connection: 'Keep-Alive',
				host: 'throwerror.azurewebsites.net',
				'max-forwards': '9',
				'user-agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 11_2_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/89.0.4389.114 Safari/537.36',
				'sec-ch-ua': '"Google Chrome";v="89", "Chromium";v="89", ";Not A Brand";v="99"',
				'sec-ch-ua-mobile': '?0',
				'upgrade-insecure-requests': '1',
				'sec-fetch-site': 'none',
				'sec-fetch-mode': 'navigate',
				'sec-fetch-user': '?1',
				'sec-fetch-dest': 'document',
				'x-waws-unencoded-url': '/api/httpexample?err=noError',
				'client-ip': '10.0.32.8:55677',
				'x-arr-log-id': '81278547-8710-4897-89bf-b41b65bc9d18',
				'x-site-deployment-id': 'throwError',
				'was-default-hostname': 'throwerror.azurewebsites.net',
				'x-original-url': '/api/httpexample?err=noError',
				'x-forwarded-for': '173.75.47.113:56690',
				'x-arr-ssl': '2048|256|C=US, O=Microsoft Corporation, CN=Microsoft RSA TLS CA 01|CN=*.azurewebsites.net',
				'x-forwarded-proto': 'https','x-appservice-proto': 'https',
				'x-forwarded-tlsversion': '1.2',
				'disguised-host': 'throwerror.azurewebsites.net'
			},
			query: { err: 'noError' },
			params: {},
			body: undefined,
			rawBody: undefined
		},
		res: Response {
			headers: {},
			cookies: [],
			send: [Function: end],
			header: [Function: setHeader],
			set: [Function: setHeader],
			get: [Function: getHeader],
			_done: [Function]
		}
	}
```