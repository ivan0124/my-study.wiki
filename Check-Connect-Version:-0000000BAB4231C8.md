**Source code**
```json
[
    {
        "id": "5850a314.20747c",
        "type": "debug",
        "z": "eb39d1bf.c58408",
        "name": "",
        "active": true,
        "console": "false",
        "complete": "true",
        "x": 661,
        "y": 125,
        "wires": []
    },
    {
        "id": "94dd700.5836a1",
        "type": "function",
        "z": "eb39d1bf.c58408",
        "name": "check version",
        "func": "function versionCompare(a, b) {\n\n  var A = a.split('.'), B = b.split('.'), ret = 0, base, sig, x, y;\n\n  for(var i = 0, n = Math.max(A.length, B.length); i < n; i++) {\n\n    x = 'undefined' == typeof A[i] ? 0 : parseInt(A[i]);\n    y = 'undefined' == typeof B[i] ? 0 : parseInt(B[i]);\n\n    base = Math.pow(10, n - i - 1);\n\n    sig = 0;\n\n    if( x < y ) { sig = -1; }\n    else if( x > y ) { sig = 1; }\n\n    ret += sig * base;\n\n  }\n\n  return ret == 0 ? 0 : ret / Math.abs(ret);\n\n};\n\nvar specVer=\"3.2.6\"\nvar ver=msg.payload.susiCommData.version;\nvar devID=msg.payload.susiCommData.devID;\n\nres=versionCompare(ver,specVer)\n\nif (res == 1){\n    payload=\"[OK] \"+devID+ \" version(\"+ver+\") is greater than \"+specVer;\n}\nelse{\n     payload=\"[FAIL] \"+devID +\" version(\"+ver+\") is equal or smaller than \"+specVer;\n}\n\n\nreturn payload;",
        "outputs": 1,
        "noerr": 0,
        "x": 503,
        "y": 124.88885498046875,
        "wires": [
            [
                "5850a314.20747c"
            ]
        ]
    },
    {
        "id": "fa0b2e53.6e7d",
        "type": "json",
        "z": "eb39d1bf.c58408",
        "name": "JSON Parser",
        "x": 320,
        "y": 124.88885498046875,
        "wires": [
            [
                "94dd700.5836a1"
            ]
        ]
    },
    {
        "id": "b0acdee4.9e8028",
        "type": "mqtt in",
        "z": "eb39d1bf.c58408",
        "name": "receive_agentinfoack",
        "topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
        "qos": "0",
        "broker": "cc243141.3f7cf",
        "x": 122,
        "y": 125,
        "wires": [
            [
                "fa0b2e53.6e7d"
            ]
        ]
    },
    {
        "id": "3a0b3eef.f5d44a",
        "type": "inject",
        "z": "eb39d1bf.c58408",
        "name": "agentinfoack",
        "topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
        "payload": "{\"susiCommData\":{\"devID\":\"0000000E4CABCDEF\",\"parentID\":\"\",\"hostname\":\"IotGW(CDEF)\",\"sn\":\"000E4CABCDEF\",\"mac\":\"000E4CABCDEF\",\"version\":\"3.1.23\",\"type\":\"IoTGW\",\"product\":\"\",\"manufacture\":\"\",\"account\":\"\",\"passwd\":\"\",\"status\":1,\"commCmd\":1,\"requestID\":21,\"agentID\":\"0000000E4CABCDEF\",\"handlerName\":\"general\",\"sendTS\":{\"$date\":1469512074}}}",
        "payloadType": "str",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 116,
        "y": 60.88885498046875,
        "wires": [
            [
                "4e0872a4.00745c"
            ]
        ]
    },
    {
        "id": "4e0872a4.00745c",
        "type": "mqtt out",
        "z": "eb39d1bf.c58408",
        "name": "publish_agentinfoack",
        "topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
        "qos": "0",
        "retain": "false",
        "broker": "cc243141.3f7cf",
        "x": 335,
        "y": 59.88885498046875,
        "wires": []
    },
    {
        "id": "cc243141.3f7cf",
        "type": "mqtt-broker",
        "z": "eb39d1bf.c58408",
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