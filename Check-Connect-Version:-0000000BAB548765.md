**Source code**
```json
[
    {
        "id": "e4572e47.be25f8",
        "type": "inject",
        "z": "e322c239.54166",
        "name": "HeartBeat",
        "topic": "/cagent/admin/0000000BAB548765/agentinfoack",
        "payload": "{\"susiCommData\":{\"devID\":\"0000000E4CABCDEF\",\"parentID\":\"\",\"hostname\":\"IotGW(CDEF)\",\"sn\":\"000E4CABCDEF\",\"mac\":\"000E4CABCDEF\",\"version\":\"3.1.23\",\"type\":\"IoTGW\",\"product\":\"\",\"manufacture\":\"\",\"account\":\"\",\"passwd\":\"\",\"status\":1,\"commCmd\":1,\"requestID\":21,\"agentID\":\"0000000E4CABCDEF\",\"handlerName\":\"general\",\"sendTS\":{\"$date\":1469512074}}}",
        "payloadType": "str",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 132,
        "y": 59,
        "wires": [
            [
                "484d418a.8ce1d"
            ]
        ]
    },
    {
        "id": "484d418a.8ce1d",
        "type": "mqtt out",
        "z": "e322c239.54166",
        "name": "publish_agentinfoack",
        "topic": "/cagent/admin/0000000BAB548765/agentinfoack",
        "qos": "0",
        "retain": "false",
        "broker": "4837ec2a.b3ac2c",
        "x": 361,
        "y": 58,
        "wires": []
    },
    {
        "id": "4c679774.b2e2",
        "type": "mqtt in",
        "z": "e322c239.54166",
        "name": "receive Connect",
        "topic": "/cagent/admin/0000000BAB548765/agentinfoack",
        "qos": "0",
        "broker": "4837ec2a.b3ac2c",
        "x": 128,
        "y": 123.11114501953125,
        "wires": [
            [
                "3a7fa78d.7bbef8"
            ]
        ]
    },
    {
        "id": "3a7fa78d.7bbef8",
        "type": "json",
        "z": "e322c239.54166",
        "name": "JSON Parser",
        "x": 313,
        "y": 124,
        "wires": [
            [
                "e1918c49.27182"
            ]
        ]
    },
    {
        "id": "e1918c49.27182",
        "type": "function",
        "z": "e322c239.54166",
        "name": "check version",
        "func": "function versionCompare(a, b) {\n\n  var A = a.split('.'), B = b.split('.'), ret = 0, base, sig, x, y;\n\n  for(var i = 0, n = Math.max(A.length, B.length); i < n; i++) {\n\n    x = 'undefined' == typeof A[i] ? 0 : parseInt(A[i]);\n    y = 'undefined' == typeof B[i] ? 0 : parseInt(B[i]);\n\n    base = Math.pow(10, n - i - 1);\n\n    sig = 0;\n\n    if( x < y ) { sig = -1; }\n    else if( x > y ) { sig = 1; }\n\n    ret += sig * base;\n\n  }\n\n  return ret == 0 ? 0 : ret / Math.abs(ret);\n\n};\n\nvar specVer=\"3.2.5\"\nvar ver=msg.payload.susiCommData.version;\n\nres=versionCompare(ver,specVer)\n\nif (res == 1){\n    payload=\"[OK] version(\"+ver+\") is greater than \"+specVer;\n}\nelse{\n     payload=\"[FAIL] version(\"+ver+\") is equal or smaller than \"+specVer;\n}\n\n\nreturn payload;",
        "outputs": 1,
        "noerr": 0,
        "x": 504,
        "y": 123,
        "wires": [
            [
                "cf890265.c599c"
            ]
        ]
    },
    {
        "id": "cf890265.c599c",
        "type": "debug",
        "z": "e322c239.54166",
        "name": "",
        "active": true,
        "console": "false",
        "complete": "true",
        "x": 687,
        "y": 123.11114501953125,
        "wires": []
    },
    {
        "id": "4837ec2a.b3ac2c",
        "type": "mqtt-broker",
        "z": "e322c239.54166",
        "broker": "172.22.12.193",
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