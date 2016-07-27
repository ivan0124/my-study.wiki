**Source code**
```json
[
    {
        "id": "9ab91d31.4767b",
        "type": "debug",
        "z": "13e70a0b.b3094e",
        "name": "",
        "active": true,
        "console": "false",
        "complete": "true",
        "x": 686,
        "y": 122,
        "wires": []
    },
    {
        "id": "319e630b.b0f7cc",
        "type": "function",
        "z": "13e70a0b.b3094e",
        "name": "Check HeartBeat Period",
        "func": "\nvar specTime=60000\n\nif (msg.payload == \"check_timer\"){\n    var curTime=new Date();\n    var time_elapsed= curTime - context.global.last_HB_time;\n    \n    if(time_elapsed > specTime){ \n        return \"[FAIL]: time_elapsed: \"+time_elapsed/1000+\" seconds\";\n    }\n    else{ \n        return \"[OK]: time_elapsed: \"+time_elapsed/1000+\" seconds\";\n    }\n}\nelse{\n    var d = new Date();\n    context.global.last_HB_time = d.getTime();\n    \n    var payload = \"[HeartBeat] devID:\" + msg.payload.hb.devID;\n    return payload;\n}\n",
        "outputs": 1,
        "noerr": 0,
        "x": 485,
        "y": 122.11114501953125,
        "wires": [
            [
                "9ab91d31.4767b"
            ]
        ]
    },
    {
        "id": "6d3abdde.2c796c",
        "type": "inject",
        "z": "13e70a0b.b3094e",
        "name": "",
        "topic": "",
        "payload": "check_timer",
        "payloadType": "str",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 261,
        "y": 224,
        "wires": [
            [
                "319e630b.b0f7cc"
            ]
        ]
    },
    {
        "id": "a7a4bef5.e3b32",
        "type": "json",
        "z": "13e70a0b.b3094e",
        "name": "JSON Parser",
        "x": 265,
        "y": 122,
        "wires": [
            [
                "319e630b.b0f7cc"
            ]
        ]
    },
    {
        "id": "a037ede5.4ffaa",
        "type": "mqtt in",
        "z": "13e70a0b.b3094e",
        "name": "receive_notify",
        "topic": "/cagent/admin/0000000BAB4231C8/notify",
        "qos": "0",
        "broker": "be6a8b89.f1f1",
        "x": 92,
        "y": 122.11114501953125,
        "wires": [
            [
                "a7a4bef5.e3b32"
            ]
        ]
    },
    {
        "id": "ba23a335.101ba",
        "type": "mqtt out",
        "z": "13e70a0b.b3094e",
        "name": "publish_notify",
        "topic": "/cagent/admin/0000000BAB4231C8/notify",
        "qos": "0",
        "retain": "false",
        "broker": "be6a8b89.f1f1",
        "x": 291,
        "y": 52,
        "wires": []
    },
    {
        "id": "2e5ddd73.6e2332",
        "type": "inject",
        "z": "13e70a0b.b3094e",
        "name": "HeartBeat",
        "topic": "/cagent/admin/0000000BAB4231C8/agentinfoack",
        "payload": "{\"hb\":{\"devID\":\"0000000BAB4231C8\"}}",
        "payloadType": "str",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 108,
        "y": 52,
        "wires": [
            [
                "ba23a335.101ba"
            ]
        ]
    },
    {
        "id": "be6a8b89.f1f1",
        "type": "mqtt-broker",
        "z": "13e70a0b.b3094e",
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