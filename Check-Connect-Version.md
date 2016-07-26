**Source code**
```json
[
	{
		"id": "77139200.cebb44",
		"type": "inject",
		"z": "13e70a0b.b3094e",
		"name": "HeartBeat",
		"topic": "/cagent/admin/0017000E40099999/agentinfoack",
		"payload": "{\"susiCommData\":{\"devID\":\"0000000E4CABCDEF\",\"parentID\":\"\",\"hostname\":\"IotGW(CDEF)\",\"sn\":\"000E4CABCDEF\",\"mac\":\"000E4CABCDEF\",\"version\":\"3.1.23\",\"type\":\"IoTGW\",\"product\":\"\",\"manufacture\":\"\",\"account\":\"\",\"passwd\":\"\",\"status\":1,\"commCmd\":1,\"requestID\":21,\"agentID\":\"0000000E4CABCDEF\",\"handlerName\":\"general\",\"sendTS\":{\"$date\":1469512074}}}",
		"payloadType": "str",
		"repeat": "",
		"crontab": "",
		"once": false,
		"x": 123,
		"y": 84,
		"wires": [
			[
				"78bad039.65eb08"
			]
		]
	},
	{
		"id": "78bad039.65eb08",
		"type": "mqtt out",
		"z": "13e70a0b.b3094e",
		"name": "publish_notify",
		"topic": "/cagent/admin/0017000E40099999/agentinfoack",
		"qos": "0",
		"retain": "false",
		"broker": "e1dabfe2.cdfe6",
		"x": 332,
		"y": 83,
		"wires": []
	},
	{
		"id": "7d8949fd.a0e04",
		"type": "mqtt in",
		"z": "13e70a0b.b3094e",
		"name": "receive Connect",
		"topic": "/cagent/admin/0017000E40099999/agentinfoack",
		"qos": "0",
		"broker": "e1dabfe2.cdfe6",
		"x": 119,
		"y": 148.11114501953125,
		"wires": [
			[
				"a97a9b8.91c1968"
			]
		]
	},
	{
		"id": "a97a9b8.91c1968",
		"type": "json",
		"z": "13e70a0b.b3094e",
		"name": "JSON Parser",
		"x": 304,
		"y": 149,
		"wires": [
			[
				"fbaf1e80.93f5e8"
			]
		]
	},
	{
		"id": "fbaf1e80.93f5e8",
		"type": "function",
		"z": "13e70a0b.b3094e",
		"name": "check version",
		"func": "function versionCompare(a, b) {\n\n  var A = a.split('.'), B = b.split('.'), ret = 0, base, sig, x, y;\n\n  for(var i = 0, n = Math.max(A.length, B.length); i < n; i++) {\n\n    x = 'undefined' == typeof A[i] ? 0 : parseInt(A[i]);\n    y = 'undefined' == typeof B[i] ? 0 : parseInt(B[i]);\n\n    base = Math.pow(10, n - i - 1);\n\n    sig = 0;\n\n    if( x < y ) { sig = -1; }\n    else if( x > y ) { sig = 1; }\n\n    ret += sig * base;\n\n  }\n\n  return ret == 0 ? 0 : ret / Math.abs(ret);\n\n};\n\nvar specVer=\"3.2.5\"\nvar ver=msg.payload.susiCommData.version;\n\nres=versionCompare(ver,specVer)\n\nif (res == 1){\n    payload=\"[OK] version(\"+ver+\") is greater than \"+specVer;\n}\nelse{\n     payload=\"[FAIL] version(\"+ver+\") is equal or smaller than \"+specVer;\n}\n\n\nreturn payload;",
		"outputs": 1,
		"noerr": 0,
		"x": 495,
		"y": 148,
		"wires": [
			[
				"b4cefabe.5b97d"
			]
		]
	},
	{
		"id": "b4cefabe.5b97d",
		"type": "debug",
		"z": "13e70a0b.b3094e",
		"name": "",
		"active": true,
		"console": "false",
		"complete": "true",
		"x": 678,
		"y": 148.11114501953125,
		"wires": []
	},
	{
		"id": "e1dabfe2.cdfe6",
		"type": "mqtt-broker",
		"z": "13e70a0b.b3094e",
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