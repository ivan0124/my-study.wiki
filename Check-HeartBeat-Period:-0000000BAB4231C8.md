**Source code**
```json
[
	{
		"id": "3841c4c5.d959ac",
		"type": "mqtt out",
		"z": "59b5d500.f5189c",
		"name": "publish_notify",
		"topic": "/cagent/admin/0000000BAB4231C8/notify",
		"qos": "0",
		"retain": "false",
		"broker": "b1e98b41.6b4c48",
		"x": 283,
		"y": 69,
		"wires": []
	},
	{
		"id": "bca518eb.c9cdd8",
		"type": "inject",
		"z": "59b5d500.f5189c",
		"name": "HeartBeat",
		"topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
		"payload": "{\"hb\":{\"devID\":\"0000000BAB4231C8\"}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": true,
		"x": 100,
		"y": 69,
		"wires": [
			[
				"3841c4c5.d959ac"
			]
		]
	},
	{
		"id": "f16e0e60.091998",
		"type": "mqtt in",
		"z": "59b5d500.f5189c",
		"name": "receive_notify",
		"topic": "/cagent/admin/0000000BAB4231C8/notify",
		"qos": "0",
		"broker": "b1e98b41.6b4c48",
		"x": 84,
		"y": 139.11114501953125,
		"wires": [
			[
				"d412890a.12d1c"
			]
		]
	},
	{
		"id": "d412890a.12d1c",
		"type": "json",
		"z": "59b5d500.f5189c",
		"name": "JSON Parser",
		"x": 268,
		"y": 140,
		"wires": [
			[
				"1e33efa2.f23f3"
			]
		]
	},
	{
		"id": "1cd2ca93.d30ffd",
		"type": "function",
		"z": "59b5d500.f5189c",
		"name": "Check HeartBeat Period",
		"func": "\nvar specTime=62000\n\nif (msg.payload == \"check_timer\"){\n    \n    if (context.global.check_hb_flag == 1){\n        return;\n    }\n    \n    var curTime=new Date();\n    var time_elapsed= curTime - context.global.last_HB_time;\n    \n    if(time_elapsed > specTime){ \n        return \"[FAIL]: time_elapsed: \"+time_elapsed/1000+\" seconds\";\n    }\n    else{ \n        //return \"[OK]: time_elapsed: \"+time_elapsed/1000+\" seconds\";\n    }\n}\nelse{\n    var d = new Date();\n    context.global.last_HB_time = d.getTime();\n    \n    var payload = \"[HeartBeat] devID:\" + msg.payload.hb.devID;\n    return payload;\n}\n",
		"outputs": 1,
		"noerr": 0,
		"x": 555,
		"y": 146.11114501953125,
		"wires": [
			[
				"75116d52.adc5e4"
			]
		]
	},
	{
		"id": "7b1f2dbb.4a6ffc",
		"type": "inject",
		"z": "59b5d500.f5189c",
		"name": "",
		"topic": "",
		"payload": "check_timer",
		"payloadType": "str",
		"repeat": "1",
		"crontab": "",
		"once": false,
		"x": 524,
		"y": 73,
		"wires": [
			[
				"1cd2ca93.d30ffd"
			]
		]
	},
	{
		"id": "1e33efa2.f23f3",
		"type": "function",
		"z": "59b5d500.f5189c",
		"name": "set check_hb_flag",
		"func": "\nif ( msg.payload == \"reset_hb_flag\" ){\n    context.global.check_hb_flag=1; \n}\nelse{\n    context.global.check_hb_flag=999;\n    return msg\n}\n\n//return msg;",
		"outputs": 1,
		"noerr": 0,
		"x": 387,
		"y": 221,
		"wires": [
			[
				"1cd2ca93.d30ffd"
			]
		]
	},
	{
		"id": "b4278f8c.c2da18",
		"type": "inject",
		"z": "59b5d500.f5189c",
		"name": "",
		"topic": "",
		"payload": "reset_hb_flag",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 106,
		"y": 222,
		"wires": [
			[
				"1e33efa2.f23f3"
			]
		]
	},
	{
		"id": "75116d52.adc5e4",
		"type": "debug",
		"z": "59b5d500.f5189c",
		"name": "",
		"active": true,
		"console": "false",
		"complete": "true",
		"x": 696,
		"y": 220,
		"wires": []
	},
	{
		"id": "b1e98b41.6b4c48",
		"type": "mqtt-broker",
		"z": "59b5d500.f5189c",
		"broker": "172.22.12.2",
		"port": "1883",
		"clientid": "",
		"usetls": false,
		"verifyservercert": true,
		"compatmode": true,
		"keepalive": "15",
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