**Source code**
```json
[
	{
		"id": "8cde795c.a30e58",
		"type": "debug",
		"z": "7ea5b80.90790c8",
		"name": "",
		"active": true,
		"console": "false",
		"complete": "true",
		"x": 686,
		"y": 124.11114501953125,
		"wires": []
	},
	{
		"id": "794dcad9.3fe284",
		"type": "function",
		"z": "7ea5b80.90790c8",
		"name": "check version",
		"func": "function versionCompare(a, b) {\n\n  var A = a.split('.'), B = b.split('.'), ret = 0, base, sig, x, y;\n\n  for(var i = 0, n = Math.max(A.length, B.length); i < n; i++) {\n\n    x = 'undefined' == typeof A[i] ? 0 : parseInt(A[i]);\n    y = 'undefined' == typeof B[i] ? 0 : parseInt(B[i]);\n\n    base = Math.pow(10, n - i - 1);\n\n    sig = 0;\n\n    if( x < y ) { sig = -1; }\n    else if( x > y ) { sig = 1; }\n\n    ret += sig * base;\n\n  }\n\n  return ret == 0 ? 0 : ret / Math.abs(ret);\n\n};\n\nvar specVer=\"3.2.5\"\nvar ver=msg.payload.susiCommData.version;\n\nres=versionCompare(ver,specVer)\n\nif (res == 1){\n    payload=\"[OK] version(\"+ver+\") is greater than \"+specVer;\n}\nelse{\n     payload=\"[FAIL] version(\"+ver+\") is equal or smaller than \"+specVer;\n}\n\n\nreturn payload;",
		"outputs": 1,
		"noerr": 0,
		"x": 528,
		"y": 124,
		"wires": [
			[
				"8cde795c.a30e58"
			]
		]
	},
	{
		"id": "3760e6b7.a3b5ea",
		"type": "json",
		"z": "7ea5b80.90790c8",
		"name": "JSON Parser",
		"x": 345,
		"y": 124,
		"wires": [
			[
				"794dcad9.3fe284"
			]
		]
	},
	{
		"id": "a4848705.01808",
		"type": "mqtt in",
		"z": "7ea5b80.90790c8",
		"name": "receive_agentinfoack",
		"topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
		"qos": "0",
		"broker": "dca38ac8.d333a",
		"x": 147,
		"y": 124.11114501953125,
		"wires": [
			[
				"3760e6b7.a3b5ea"
			]
		]
	},
	{
		"id": "dc8b6bf.dc66418",
		"type": "inject",
		"z": "7ea5b80.90790c8",
		"name": "agentinfoack",
		"topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
		"payload": "{\"susiCommData\":{\"devID\":\"0000000E4CABCDEF\",\"parentID\":\"\",\"hostname\":\"IotGW(CDEF)\",\"sn\":\"000E4CABCDEF\",\"mac\":\"000E4CABCDEF\",\"version\":\"3.1.23\",\"type\":\"IoTGW\",\"product\":\"\",\"manufacture\":\"\",\"account\":\"\",\"passwd\":\"\",\"status\":1,\"commCmd\":1,\"requestID\":21,\"agentID\":\"0000000E4CABCDEF\",\"handlerName\":\"general\",\"sendTS\":{\"$date\":1469512074}}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 141,
		"y": 60,
		"wires": [
			[
				"d58124de.e528c"
			]
		]
	},
	{
		"id": "d58124de.e528c",
		"type": "mqtt out",
		"z": "7ea5b80.90790c8",
		"name": "publish_agentinfoack",
		"topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
		"qos": "0",
		"retain": "false",
		"broker": "dca38ac8.d333a",
		"x": 360,
		"y": 59,
		"wires": []
	},
	{
		"id": "dca38ac8.d333a",
		"type": "mqtt-broker",
		"z": "7ea5b80.90790c8",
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