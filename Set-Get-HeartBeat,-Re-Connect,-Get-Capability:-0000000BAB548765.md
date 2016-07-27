**Source code**
```json
[
	{
		"id": "2032e547.3c64fa",
		"type": "inject",
		"z": "3389c077.c4bdd",
		"name": "Get HeartBeat",
		"topic": "/cagent/admin/0000000BAB548765/agentcallbackreq",
		"payload": "{\"susiCommData\":{\"commCmd\":127,\"handlerName\":\"general\",\"sessionID\":\"123465\"}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 144,
		"y": 36,
		"wires": [
			[
				"c4e8b54b.207be"
			]
		]
	},
	{
		"id": "b4ec1939.f2161",
		"type": "inject",
		"z": "3389c077.c4bdd",
		"name": "Set HeartBeat",
		"topic": "/cagent/admin/0000000BAB548765/agentcallbackreqc",
		"payload": "{\"susiCommData\": {\"commCmd\":129,\"handlerName\":\"general\",\"heartbeatrate\":20,\"sessionID\":\"123465\"}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 136,
		"y": 88,
		"wires": [
			[
				"c4e8b54b.207be"
			]
		]
	},
	{
		"id": "881f4f98.a86ad8",
		"type": "inject",
		"z": "3389c077.c4bdd",
		"name": "Get Capability",
		"topic": "/cagent/admin/0000000BAB548765/agentcallbackreq",
		"payload": "{\"susiCommData\":{\"requestID\":1001,\"catalogID\": 4,\"commCmd\":2051,\"handlerName\":\"general\"}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 133,
		"y": 191,
		"wires": [
			[
				"c4e8b54b.207be"
			]
		]
	},
	{
		"id": "83c2513f.fd7968",
		"type": "inject",
		"z": "3389c077.c4bdd",
		"name": "Re-Connect",
		"topic": "/cagent/admin/0000000BAB548765/agentcallbackreq",
		"payload": "{\"susiCommData\":{\"commCmd\":125,\"handlerName\":\"general\",\"response\":{\"statuscode\":4,\"msg\":\"Reconnect\"}}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 136,
		"y": 145,
		"wires": [
			[
				"c4e8b54b.207be"
			]
		]
	},
	{
		"id": "cdceac77.d9c47",
		"type": "mqtt in",
		"z": "3389c077.c4bdd",
		"name": "receive_agentactionreq",
		"topic": "/cagent/admin/0000000BAB548765/agentactionreq",
		"qos": "0",
		"broker": "fe6d24c9.b879b8",
		"x": 138,
		"y": 266.11114501953125,
		"wires": [
			[
				"5e6e0913.85b118"
			]
		]
	},
	{
		"id": "299c96c2.3c8c82",
		"type": "mqtt in",
		"z": "3389c077.c4bdd",
		"name": "receive_agentinfoack",
		"topic": "/cagent/admin/0000000BAB548765/agentinfoack",
		"qos": "0",
		"broker": "fe6d24c9.b879b8",
		"x": 140,
		"y": 328,
		"wires": [
			[
				"5e6e0913.85b118"
			]
		]
	},
	{
		"id": "5e6e0913.85b118",
		"type": "debug",
		"z": "3389c077.c4bdd",
		"name": "",
		"active": true,
		"console": "false",
		"complete": "payload",
		"x": 604,
		"y": 328,
		"wires": []
	},
	{
		"id": "c4e8b54b.207be",
		"type": "mqtt out",
		"z": "3389c077.c4bdd",
		"name": "publish_agentcallbackreq",
		"topic": "",
		"qos": "",
		"retain": "",
		"broker": "fe6d24c9.b879b8",
		"x": 427,
		"y": 36,
		"wires": []
	},
	{
		"id": "fe6d24c9.b879b8",
		"type": "mqtt-broker",
		"z": "3389c077.c4bdd",
		"broker": "172.22.12.2",
		"port": "1883",
		"tls": null,
		"clientid": "",
		"usetls": false,
		"compatmode": true,
		"keepalive": "60",
		"cleansession": true,
		"willTopic": "",
		"willQos": "0",
		"willRetain": null,
		"willPayload": "",
		"birthTopic": "",
		"birthQos": "0",
		"birthRetain": null,
		"birthPayload": ""
	}
]
```