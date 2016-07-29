

**Source code**
```json
[
	{
		"id": "3804f4a0.9422ac",
		"type": "mqtt in",
		"z": "baf3e999.835398",
		"name": "willmessage",
		"topic": "/cagent/admin/0000000E4CABCDEF/willmessage",
		"qos": "0",
		"broker": "3e2648b7.8dc378",
		"x": 166,
		"y": 369,
		"wires": [
			[
				"e998d119.41163"
			]
		]
	},
	{
		"id": "81de9b7f.1fe898",
		"type": "mqtt in",
		"z": "baf3e999.835398",
		"name": "deviceinfo",
		"topic": "/cagent/admin/0000000E4CABCDEF/deviceinfo",
		"qos": "0",
		"broker": "3e2648b7.8dc378",
		"x": 157,
		"y": 298,
		"wires": [
			[
				"e998d119.41163"
			]
		]
	},
	{
		"id": "1a6e025a.c5f1be",
		"type": "mqtt in",
		"z": "baf3e999.835398",
		"name": "agentactionreq",
		"topic": "/cagent/admin/0000000E4CABCDEF/agentactionreq",
		"qos": "0",
		"broker": "3e2648b7.8dc378",
		"x": 173,
		"y": 230,
		"wires": [
			[
				"e998d119.41163"
			]
		]
	},
	{
		"id": "8c665f8a.557e9",
		"type": "mqtt in",
		"z": "baf3e999.835398",
		"name": "agentcallbackreq",
		"topic": "/cagent/admin/0000000E4CABCDEF/agentcallbackreq",
		"qos": "0",
		"broker": "3e2648b7.8dc378",
		"x": 169,
		"y": 161,
		"wires": [
			[
				"e998d119.41163"
			]
		]
	},
	{
		"id": "f1b5dae8.711e88",
		"type": "mqtt in",
		"z": "baf3e999.835398",
		"name": "agentinfoack",
		"topic": "/cagent/admin/0000000E4CABCDEF/agentinfoack",
		"qos": "0",
		"broker": "3e2648b7.8dc378",
		"x": 158,
		"y": 102,
		"wires": [
			[
				"e998d119.41163"
			]
		]
	},
	{
		"id": "e1f4ef7b.e9fff",
		"type": "mqtt in",
		"z": "baf3e999.835398",
		"name": "notify",
		"topic": "/cagent/admin/0000000E4CABCDEF/notify",
		"qos": "0",
		"broker": "3e2648b7.8dc378",
		"x": 141,
		"y": 51,
		"wires": [
			[
				"e998d119.41163"
			]
		]
	},
	{
		"id": "e998d119.41163",
		"type": "debug",
		"z": "baf3e999.835398",
		"name": "",
		"active": true,
		"console": "false",
		"complete": "false",
		"x": 492,
		"y": 156,
		"wires": []
	},
	{
		"id": "3e2648b7.8dc378",
		"type": "mqtt-broker",
		"z": "baf3e999.835398",
		"broker": "172.22.12.199",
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