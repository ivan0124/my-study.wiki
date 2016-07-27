**Source code**
```json
[
    {
        "id": "78b7694d.a057f8",
        "type": "inject",
        "z": "d15263e6.e377a",
        "name": "Get HeartBeat",
        "topic": "/cagent/admin/0000000BAB548765/agentcallbackreq",
        "payload": "{\"susiCommData\":{\"commCmd\":127,\"handlerName\":\"general\",\"sessionID\":\"123465\"}}",
        "payloadType": "str",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 125,
        "y": 53,
        "wires": [
            [
                "8d6f1a7c.37514"
            ]
        ]
    },
    {
        "id": "86b17fb8.98786",
        "type": "inject",
        "z": "d15263e6.e377a",
        "name": "Set HeartBeat",
        "topic": "/cagent/admin/0000000BAB548765/agentcallbackreqc",
        "payload": "{\"susiCommData\": {\"commCmd\":129,\"handlerName\":\"general\",\"heartbeatrate\":20,\"sessionID\":\"123465\"}}",
        "payloadType": "str",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 117,
        "y": 105,
        "wires": [
            [
                "8d6f1a7c.37514"
            ]
        ]
    },
    {
        "id": "cc222ad0.210858",
        "type": "inject",
        "z": "d15263e6.e377a",
        "name": "Re-Connect",
        "topic": "/cagent/admin/0000000BAB548765/agentcallbackreq",
        "payload": "{\"susiCommData\":{\"commCmd\":125,\"handlerName\":\"general\",\"response\":{\"statuscode\":4,\"msg\":\"Reconnect\"}}}",
        "payloadType": "str",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 117,
        "y": 162,
        "wires": [
            [
                "8d6f1a7c.37514"
            ]
        ]
    },
    {
        "id": "b9d74179.d559f",
        "type": "inject",
        "z": "d15263e6.e377a",
        "name": "Get Capability",
        "topic": "/cagent/admin/0000000BAB548765/agentcallbackreq",
        "payload": "{\"susiCommData\":{\"requestID\":1001,\"catalogID\": 4,\"commCmd\":2051,\"handlerName\":\"general\"}}",
        "payloadType": "str",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 114,
        "y": 208,
        "wires": [
            [
                "8d6f1a7c.37514"
            ]
        ]
    },
    {
        "id": "8d6f1a7c.37514",
        "type": "mqtt out",
        "z": "d15263e6.e377a",
        "name": "publish_agentcallbackreq",
        "topic": "",
        "qos": "",
        "retain": "",
        "broker": "f5ac88d2.a4791",
        "x": 408,
        "y": 53,
        "wires": []
    },
    {
        "id": "3ac61c4c.23130c",
        "type": "mqtt in",
        "z": "d15263e6.e377a",
        "name": "receive_agentactionreq",
        "topic": "/cagent/admin/0000000BAB548765/agentactionreq",
        "qos": "0",
        "broker": "f5ac88d2.a4791",
        "x": 117,
        "y": 356.11114501953125,
        "wires": [
            [
                "91a60990.130a38"
            ]
        ]
    },
    {
        "id": "bed55a4b.fd8f6",
        "type": "mqtt in",
        "z": "d15263e6.e377a",
        "name": "receive_agentinfoack",
        "topic": "/cagent/admin/0000000BAB548765/agentinfoack",
        "qos": "0",
        "broker": "f5ac88d2.a4791",
        "x": 119,
        "y": 418,
        "wires": [
            [
                "91a60990.130a38"
            ]
        ]
    },
    {
        "id": "91a60990.130a38",
        "type": "debug",
        "z": "d15263e6.e377a",
        "name": "",
        "active": true,
        "console": "false",
        "complete": "payload",
        "x": 583,
        "y": 418,
        "wires": []
    },
    {
        "id": "f5ac88d2.a4791",
        "type": "mqtt-broker",
        "z": "d15263e6.e377a",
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