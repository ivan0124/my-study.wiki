**Source code**
```json
[
    {
        "id": "4bafe62e.38ac28",
        "type": "mqtt-broker",
        "z": "cda249a4.f6f428",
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
    },
    {
        "id": "3bc4eda3.b25be2",
        "type": "mqtt-broker",
        "z": "cda249a4.f6f428",
        "broker": "172.22.12.193",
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
    },
    {
        "id": "d71d68b5.443a58",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0000 WillMessage Sub",
        "topic": "/cagent/admin/0000000BAB548765/willmessage",
        "broker": "3bc4eda3.b25be2",
        "x": 204,
        "y": 712,
        "wires": [
            [
                "f421958a.c11e48"
            ]
        ]
    },
    {
        "id": "89670aa0.199698",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0000 AgentInfoAck Sub",
        "topic": "/cagent/admin/0000000BAB548765/agentinfoack",
        "broker": "3bc4eda3.b25be2",
        "x": 196,
        "y": 866,
        "wires": [
            [
                "1e490d8e.3b0632"
            ]
        ]
    },
    {
        "id": "8923b178.9579",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0000 AgentAcctionReq Sub",
        "topic": "/cagent/admin/0000000BAB548765/agentactionreq",
        "broker": "3bc4eda3.b25be2",
        "x": 210,
        "y": 988,
        "wires": [
            [
                "b33caaef.f5df78"
            ]
        ]
    },
    {
        "id": "6d575d54.776404",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0000 DeviceInfo Sub",
        "topic": "/cagent/admin/0000000BAB548765/deviceinfo",
        "broker": "3bc4eda3.b25be2",
        "x": 189,
        "y": 1044,
        "wires": [
            [
                "b8aea3e6.678b9"
            ]
        ]
    },
    {
        "id": "9544c161.3b795",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0000 EventNotify Sub",
        "topic": "/cagent/admin/0000000BAB548765/eventnotify",
        "broker": "3bc4eda3.b25be2",
        "x": 189,
        "y": 1098,
        "wires": [
            [
                "90629f16.94547"
            ]
        ]
    },
    {
        "id": "8d82437.ed26bc",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0000 Notify Sub",
        "topic": "/cagent/admin/0000000BAB548765/notify",
        "broker": "3bc4eda3.b25be2",
        "x": 172,
        "y": 1160,
        "wires": [
            [
                "e2dac7b0.5c31a8"
            ]
        ]
    },
    {
        "id": "1bb33ab5.059d05",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0000 AgentCallbackReq Sub",
        "topic": "/cagent/admin/0000000BAB548765/agentcallbackreq",
        "broker": "4bafe62e.38ac28",
        "x": 212,
        "y": 1322,
        "wires": [
            [
                "7fe830d2.77d44"
            ]
        ]
    },
    {
        "id": "26585bf6.d815f4",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0000 AgentActionAck Sub",
        "topic": "/cagent/admin/0000000BAB548765/agentactionack",
        "broker": "4bafe62e.38ac28",
        "x": 201,
        "y": 1371,
        "wires": [
            [
                "60f96b38.ca2014"
            ]
        ]
    },
    {
        "id": "6d233e63.690d5",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0000 AgentCtrl Sub",
        "topic": "/server/admin/0000000BAB548765/agentctrl",
        "broker": "4bafe62e.38ac28",
        "x": 179,
        "y": 1417,
        "wires": [
            [
                "63b3e8f7.97e248"
            ]
        ]
    },
    {
        "id": "bbaa876a.41ada8",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0000 WillMessage Pub",
        "topic": "/cagent/admin/0000000BAB548765/willmessage",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 940,
        "y": 724,
        "wires": []
    },
    {
        "id": "297eabdd.03ce14",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0000 AgentInfoAck Pub",
        "topic": "/cagent/admin/0000000BAB548765/agentinfoack",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 946,
        "y": 857,
        "wires": []
    },
    {
        "id": "b33caaef.f5df78",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0000 AgentActionReq Pub",
        "topic": "/cagent/admin/0000000BAB548765/agentactionreq",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 961,
        "y": 987,
        "wires": []
    },
    {
        "id": "b8aea3e6.678b9",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0000 DeviceInfo Pub",
        "topic": "/cagent/admin/0000000BAB548765/deviceinfo",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 948,
        "y": 1044,
        "wires": []
    },
    {
        "id": "90629f16.94547",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0000 EventNotify Pub",
        "topic": "/cagent/admin/0000000BAB548765/eventnotify",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 950,
        "y": 1099,
        "wires": []
    },
    {
        "id": "86fd9c60.ad68a",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0000 Notify Pub",
        "topic": "/cagent/admin/0000000BAB548765/notify",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 930,
        "y": 1227,
        "wires": []
    },
    {
        "id": "7fe830d2.77d44",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0000 AgentCallbackReq Pub",
        "topic": "/cagent/admin/0000000BAB548765/agentcallbackreq",
        "qos": "",
        "retain": "",
        "broker": "3bc4eda3.b25be2",
        "x": 970,
        "y": 1323,
        "wires": []
    },
    {
        "id": "60f96b38.ca2014",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0000 AgentActionAck Pub",
        "topic": "/cagent/admin/0000000BAB548765/agentactionack",
        "qos": "",
        "retain": "",
        "broker": "3bc4eda3.b25be2",
        "x": 973,
        "y": 1370,
        "wires": []
    },
    {
        "id": "63b3e8f7.97e248",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0000 AgentCtrl Pub",
        "topic": "/server/admin/0000000BAB548765/agentctrl",
        "qos": "",
        "retain": "",
        "broker": "3bc4eda3.b25be2",
        "x": 949,
        "y": 1417,
        "wires": []
    },
    {
        "id": "ae3db956.e163c8",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0017 WillMessage Sub",
        "topic": "/cagent/admin/0017000BAB548765/willmessage",
        "broker": "3bc4eda3.b25be2",
        "x": 182,
        "y": 1503,
        "wires": [
            [
                "6385db69.41de74"
            ]
        ]
    },
    {
        "id": "5746b6e1.f733b8",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0017 AgentInfoAck Sub",
        "topic": "/cagent/admin/0017000BAB548765/agentinfoack",
        "broker": "3bc4eda3.b25be2",
        "x": 181,
        "y": 1555,
        "wires": [
            [
                "117f4474.c4890c"
            ]
        ]
    },
    {
        "id": "d17f18a5.e21f68",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0017 AgentAcctionReq Sub",
        "topic": "/cagent/admin/0017000BAB548765/agentactionreq",
        "broker": "3bc4eda3.b25be2",
        "x": 198,
        "y": 1611,
        "wires": [
            [
                "83fc90b0.0ebad"
            ]
        ]
    },
    {
        "id": "e8003d24.a3a38",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "00017 DeviceInfo Sub",
        "topic": "/cagent/admin/0017000BAB548765/deviceinfo",
        "broker": "3bc4eda3.b25be2",
        "x": 177,
        "y": 1667,
        "wires": [
            [
                "6bc1b5f9.712a1c"
            ]
        ]
    },
    {
        "id": "fa7b1aba.e7cdc8",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0017 EventNotify Sub",
        "topic": "/cagent/admin/0017000BAB548765/eventnotify",
        "broker": "3bc4eda3.b25be2",
        "x": 177,
        "y": 1721,
        "wires": [
            [
                "391c2352.da4a7c"
            ]
        ]
    },
    {
        "id": "838ca6f.a53cb58",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0017 Notify Sub",
        "topic": "/cagent/admin/0017000BAB548765/notify",
        "broker": "3bc4eda3.b25be2",
        "x": 154,
        "y": 1778,
        "wires": [
            [
                "db8dd5e0.a037e8"
            ]
        ]
    },
    {
        "id": "dd4b2663.be8f88",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0017 AgentCallbackReq Sub",
        "topic": "/cagent/admin/0017000BAB548765/agentcallbackreq",
        "broker": "4bafe62e.38ac28",
        "x": 196,
        "y": 1877,
        "wires": [
            [
                "f86dacc8.e7c6b"
            ]
        ]
    },
    {
        "id": "51aa8500.eede1c",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0017 AgentActionAck Sub",
        "topic": "/cagent/admin/0017000BAB548765/agentactionack",
        "broker": "4bafe62e.38ac28",
        "x": 185,
        "y": 1926,
        "wires": [
            [
                "6c410b9e.2010e4"
            ]
        ]
    },
    {
        "id": "8309ddd3.c869a",
        "type": "mqtt in",
        "z": "cda249a4.f6f428",
        "name": "0017 AgentCtrl Sub",
        "topic": "/server/admin/0017000BAB548765/agentctrl",
        "broker": "4bafe62e.38ac28",
        "x": 163,
        "y": 1972,
        "wires": [
            [
                "72f465f9.804a5c"
            ]
        ]
    },
    {
        "id": "6385db69.41de74",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0017 WillMessage Pub",
        "topic": "/cagent/admin/0017000BAB548765/willmessage",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 949,
        "y": 1503,
        "wires": []
    },
    {
        "id": "117f4474.c4890c",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0017 AgentInfoAck Pub",
        "topic": "/cagent/admin/0017000BAB548765/agentinfoack",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 947,
        "y": 1554,
        "wires": []
    },
    {
        "id": "83fc90b0.0ebad",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0017 AgentActionReq Pub",
        "topic": "/cagent/admin/0017000BAB548765/agentactionreq",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 957,
        "y": 1606,
        "wires": []
    },
    {
        "id": "6bc1b5f9.712a1c",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0017 DeviceInfo Pub",
        "topic": "/cagent/admin/0017000BAB548765/deviceinfo",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 937,
        "y": 1664,
        "wires": []
    },
    {
        "id": "391c2352.da4a7c",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0017 EventNotify Pub",
        "topic": "/cagent/admin/0017000BAB548765/eventnotify",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 936,
        "y": 1721,
        "wires": []
    },
    {
        "id": "db8dd5e0.a037e8",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0017 Notify Pub",
        "topic": "/cagent/admin/0017000BAB548765/notify",
        "qos": "",
        "retain": "",
        "broker": "4bafe62e.38ac28",
        "x": 917,
        "y": 1769,
        "wires": []
    },
    {
        "id": "f86dacc8.e7c6b",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0017 AgentCallbackReq Pub",
        "topic": "/cagent/admin/0017000BAB548765/agentcallbackreq",
        "qos": "",
        "retain": "",
        "broker": "3bc4eda3.b25be2",
        "x": 939,
        "y": 1871,
        "wires": []
    },
    {
        "id": "6c410b9e.2010e4",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0017 AgentActionAck Pub",
        "topic": "/cagent/admin/0017000BAB548765/agentactionack",
        "qos": "",
        "retain": "",
        "broker": "3bc4eda3.b25be2",
        "x": 937,
        "y": 1919,
        "wires": []
    },
    {
        "id": "72f465f9.804a5c",
        "type": "mqtt out",
        "z": "cda249a4.f6f428",
        "name": "0017 AgentCtrl Pub",
        "topic": "/server/admin/0017000BAB548765/agentctrl",
        "qos": "",
        "retain": "",
        "broker": "3bc4eda3.b25be2",
        "x": 916,
        "y": 1968,
        "wires": []
    },
    {
        "id": "c726406e.8b6ba",
        "type": "function",
        "z": "cda249a4.f6f428",
        "name": "Skip Connect and Disconnect Message",
        "func": "var skipconnectinfo = global.get('skipconnectinfo')||0;\nvar skipdisconnectinfo = global.get('skipdisconnectinfo')||0;\nvar status = msg.payload[\"susiCommData\"][\"status\"];\nif((skipconnectinfo == 1 && status == 1) || (skipdisconnectinfo == 1 && status == 0)) {\n    global.set('skipconnectinfo',0);\n} else {\n    msg.payload = msg.data;\n    return msg;\n}",
        "outputs": 1,
        "noerr": 0,
        "x": 698,
        "y": 931,
        "wires": [
            [
                "297eabdd.03ce14"
            ]
        ]
    },
    {
        "id": "32ce1966.077426",
        "type": "debug",
        "z": "cda249a4.f6f428",
        "name": "",
        "active": false,
        "console": "false",
        "complete": "payload",
        "x": 955,
        "y": 669,
        "wires": []
    },
    {
        "id": "d398715f.f7132",
        "type": "inject",
        "z": "cda249a4.f6f428",
        "name": "Skip Connect Message",
        "topic": "",
        "payload": "1",
        "payloadType": "num",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 177,
        "y": 58,
        "wires": [
            [
                "3df9da3e.298fb6"
            ]
        ]
    },
    {
        "id": "3df9da3e.298fb6",
        "type": "function",
        "z": "cda249a4.f6f428",
        "name": "Set Skip Connect Message",
        "func": "global.set('skipconnectinfo',1);\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 459,
        "y": 58,
        "wires": [
            []
        ]
    },
    {
        "id": "1e490d8e.3b0632",
        "type": "function",
        "z": "cda249a4.f6f428",
        "name": "Copy and Convert",
        "func": "//var a = msg.payload;\n//msg.payload = a[\"susiCommData\"][\"status\"];\n//var status = msg.payload[\"susiCommData\"][\"status\"];\nmsg.data = msg.payload;\n\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 365,
        "y": 932,
        "wires": [
            [
                "76acdb22.edac24"
            ]
        ]
    },
    {
        "id": "76acdb22.edac24",
        "type": "json",
        "z": "cda249a4.f6f428",
        "name": "",
        "x": 494,
        "y": 864,
        "wires": [
            [
                "c726406e.8b6ba"
            ]
        ]
    },
    {
        "id": "c51edeb7.cb94a",
        "type": "function",
        "z": "cda249a4.f6f428",
        "name": "Skip Disconnect Message",
        "func": "var skipconnectinfo = global.get('skipdisconnectinfo')||0;\nvar status = msg.payload[\"susiCommData\"][\"status\"];\nif(skipconnectinfo == 1 && status == 0) {\n    global.set('skipdisconnectinfo',0);\n} else {\n    msg.payload = msg.data;\n    return msg;\n}",
        "outputs": 1,
        "noerr": 0,
        "x": 642,
        "y": 786,
        "wires": [
            [
                "bbaa876a.41ada8"
            ]
        ]
    },
    {
        "id": "f421958a.c11e48",
        "type": "function",
        "z": "cda249a4.f6f428",
        "name": "Copy and Convert",
        "func": "//var a = msg.payload;\n//msg.payload = a[\"susiCommData\"][\"status\"];\n//var status = msg.payload[\"susiCommData\"][\"status\"];\nmsg.data = msg.payload;\n\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 369,
        "y": 782,
        "wires": [
            [
                "812d892a.0ffef8"
            ]
        ]
    },
    {
        "id": "812d892a.0ffef8",
        "type": "json",
        "z": "cda249a4.f6f428",
        "name": "",
        "x": 494,
        "y": 719,
        "wires": [
            [
                "c51edeb7.cb94a"
            ]
        ]
    },
    {
        "id": "dbd94a9a.dd2668",
        "type": "inject",
        "z": "cda249a4.f6f428",
        "name": "Skip Disconnect Message",
        "topic": "",
        "payload": "1",
        "payloadType": "num",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 182,
        "y": 127,
        "wires": [
            [
                "cad21ba4.93cda8"
            ]
        ]
    },
    {
        "id": "cad21ba4.93cda8",
        "type": "function",
        "z": "cda249a4.f6f428",
        "name": "Set Skip Disconnect Message",
        "func": "global.set('skipdisconnectinfo',1);\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 465,
        "y": 127,
        "wires": [
            []
        ]
    },
    {
        "id": "15800332.eb3d7d",
        "type": "inject",
        "z": "cda249a4.f6f428",
        "name": "Skip 5 HeartBeat",
        "topic": "",
        "payload": "5",
        "payloadType": "num",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 153,
        "y": 201,
        "wires": [
            [
                "8b707199.a60af"
            ]
        ]
    },
    {
        "id": "8b707199.a60af",
        "type": "function",
        "z": "cda249a4.f6f428",
        "name": "Set Skip HeartBeat",
        "func": "global.set('skipheartbeat',msg.payload);\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 425,
        "y": 201,
        "wires": [
            []
        ]
    },
    {
        "id": "e2dac7b0.5c31a8",
        "type": "function",
        "z": "cda249a4.f6f428",
        "name": "Copy and Convert",
        "func": "//var a = msg.payload;\n//msg.payload = a[\"susiCommData\"][\"status\"];\n//var status = msg.payload[\"susiCommData\"][\"status\"];\nmsg.data = msg.payload;\n\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 352,
        "y": 1227,
        "wires": [
            [
                "8ea961a8.a2fb7"
            ]
        ]
    },
    {
        "id": "8ea961a8.a2fb7",
        "type": "json",
        "z": "cda249a4.f6f428",
        "name": "",
        "x": 493,
        "y": 1158,
        "wires": [
            [
                "1f2f718a.c6322e"
            ]
        ]
    },
    {
        "id": "1f2f718a.c6322e",
        "type": "function",
        "z": "cda249a4.f6f428",
        "name": "Skip HeartBeat",
        "func": "var skipheartbeat = global.get('skipheartbeat')||0;\nif(skipheartbeat != 0) {\n    skipheartbeat--;\n    global.set('skipheartbeat',skipheartbeat);\n} else {\n    msg.payload = msg.data;\n    return msg;\n}",
        "outputs": 1,
        "noerr": 0,
        "x": 620,
        "y": 1226,
        "wires": [
            [
                "86fd9c60.ad68a"
            ]
        ]
    },
    {
        "id": "273f9bcd.dc2fa4",
        "type": "inject",
        "z": "cda249a4.f6f428",
        "name": "Skip 4 HeartBeat",
        "topic": "",
        "payload": "4",
        "payloadType": "num",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 152,
        "y": 271,
        "wires": [
            [
                "8b707199.a60af"
            ]
        ]
    },
    {
        "id": "31920f25.559b",
        "type": "inject",
        "z": "cda249a4.f6f428",
        "name": "Skip 3 HeartBeat",
        "topic": "",
        "payload": "3",
        "payloadType": "num",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 154,
        "y": 338,
        "wires": [
            [
                "8b707199.a60af"
            ]
        ]
    },
    {
        "id": "aa505147.e2583",
        "type": "inject",
        "z": "cda249a4.f6f428",
        "name": "Skip 2 HeartBeat",
        "topic": "",
        "payload": "2",
        "payloadType": "num",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 155,
        "y": 401,
        "wires": [
            [
                "8b707199.a60af"
            ]
        ]
    },
    {
        "id": "ccd99f67.80b3d",
        "type": "inject",
        "z": "cda249a4.f6f428",
        "name": "Skip 1 HeartBeat",
        "topic": "",
        "payload": "1",
        "payloadType": "num",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 156,
        "y": 466,
        "wires": [
            [
                "8b707199.a60af"
            ]
        ]
    }
]
```