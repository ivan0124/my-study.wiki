**Source code**
```json
[
	{
		"id": "3516cc4d.0d6734",
		"type": "debug",
		"z": "839ac079.67dd1",
		"name": "",
		"active": true,
		"console": "false",
		"complete": "payload",
		"x": 618,
		"y": 311,
		"wires": []
	},
	{
		"id": "1df2660c.93dfc2",
		"type": "mqtt in",
		"z": "839ac079.67dd1",
		"name": "receive_agentinfoack",
		"topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
		"qos": "0",
		"broker": "855a77c4.e9516",
		"x": 154,
		"y": 311,
		"wires": [
			[
				"3516cc4d.0d6734"
			]
		]
	},
	{
		"id": "e5c57683.a10d7",
		"type": "mqtt in",
		"z": "839ac079.67dd1",
		"name": "receive_agentactionreq",
		"topic": "/cagent/admin/0000000BAB4231C8/agentactionreq",
		"qos": "0",
		"broker": "855a77c4.e9516",
		"x": 152,
		"y": 249.11114501953125,
		"wires": [
			[
				"3516cc4d.0d6734"
			]
		]
	},
	{
		"id": "5df3a948.6c2ac8",
		"type": "inject",
		"z": "839ac079.67dd1",
		"name": "Get Capability",
		"topic": "/cagent/admin/0000000BAB4231C8/agentcallbackreq",
		"payload": "{\"susiCommData\":{\"requestID\":1001,\"catalogID\": 4,\"commCmd\":2051,\"handlerName\":\"general\"}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 145,
		"y": 197,
		"wires": [
			[
				"737d6300.9e91bc"
			]
		]
	},
	{
		"id": "f8c6c540.f8a92",
		"type": "inject",
		"z": "839ac079.67dd1",
		"name": "Re-Connect",
		"topic": "/cagent/admin/0000000BAB4231C8/agentcallbackreq",
		"payload": "{\"susiCommData\":{\"commCmd\":125,\"handlerName\":\"general\",\"response\":{\"statuscode\":4,\"msg\":\"Reconnect\"}}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 148,
		"y": 151,
		"wires": [
			[
				"737d6300.9e91bc"
			]
		]
	},
	{
		"id": "f9cb529f.aeff18",
		"type": "inject",
		"z": "839ac079.67dd1",
		"name": "Set HeartBeat",
		"topic": "/cagent/admin/0000000BAB4231C8/agentcallbackreq",
		"payload": "{\"susiCommData\": {\"commCmd\":129,\"handlerName\":\"general\",\"heartbeatrate\":20,\"sessionID\":\"123465\"}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 148,
		"y": 94,
		"wires": [
			[
				"737d6300.9e91bc"
			]
		]
	},
	{
		"id": "8be2f675.d267c8",
		"type": "inject",
		"z": "839ac079.67dd1",
		"name": "Get HeartBeat",
		"topic": "/cagent/admin/0000000BAB4231C8/agentcallbackreq",
		"payload": "{\"susiCommData\":{\"commCmd\":127,\"handlerName\":\"general\",\"sessionID\":\"123465\"}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 156,
		"y": 42,
		"wires": [
			[
				"737d6300.9e91bc"
			]
		]
	},
	{
		"id": "737d6300.9e91bc",
		"type": "mqtt out",
		"z": "839ac079.67dd1",
		"name": "publish_agentcallbackreq",
		"topic": "",
		"qos": "",
		"retain": "",
		"broker": "855a77c4.e9516",
		"x": 439,
		"y": 42,
		"wires": []
	},
	{
		"id": "855a77c4.e9516",
		"type": "mqtt-broker",
		"z": "839ac079.67dd1",
		"broker": "172.22.12.227",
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