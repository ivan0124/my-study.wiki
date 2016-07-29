**Source code**
```json
[
	{
		"id": "d0e537ef.f3b6f",
		"type": "mqtt out",
		"z": "690fbd2a.fe180c",
		"name": "AgentInfoAck",
		"topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
		"qos": "",
		"retain": "",
		"broker": "d244b6aa.fa584",
		"x": 467,
		"y": 68,
		"wires": []
	},
	{
		"id": "420c8bfe.c5c4a4",
		"type": "inject",
		"z": "690fbd2a.fe180c",
		"name": "Off Line",
		"topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
		"payload": "{\"susiCommData\":{\"devID\":\"0000000BAB4231C8\",\"hostname\":\"imx6qwise3310\",\"sn\":\"02049F0144E2\",\"mac\":\"02049F0144E2\",\"version\":\"3.2.5.5972\",\"type\":\"IPC\",\"product\":\"\",\"manufacture\":\"\",\"account\":\"anonymous\",\"passwd\":\"\",\"status\":0,\"commCmd\":1,\"requestID\":21,\"agentID\":\"0000000BAB4231C8\",\"handlerName\":\"general\",\"sendTS\":1468827579}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 116,
		"y": 72,
		"wires": [
			[
				"d0e537ef.f3b6f"
			]
		]
	},
	{
		"id": "d244b6aa.fa584",
		"type": "mqtt-broker",
		"z": "690fbd2a.fe180c",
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