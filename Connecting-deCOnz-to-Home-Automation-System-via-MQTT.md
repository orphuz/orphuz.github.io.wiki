For now I will use MQTT as a middleware between deConz and the home automation.
I got the idea and an implementation example [here](https://community.home-assistant.io/t/conbee-zigbee-stick-and-ha-will-this-work-together/15535/17)

I changed only the IP adress of the websocket to the IP of the raspberry PI deconz is running on.
Keep in Mind that the **websocket port number is 443**.

The following codeblock can be imported in Node Red:
````[
    {
        "id": "79c5368b.a5f2a",
        "type": "tab",
        "label": "Deconz MQTT Bridge"
    },
    {
        "id": "cf06be9.1ed174",
        "type": "websocket in",
        "z": "79c5368b.a5f2a",
        "name": "Ok",
        "server": "",
        "client": "a12b3fad.eec4e8",
        "x": 133,
        "y": 155,
        "wires": [
            [
                "d2b14efa.c867d8"
            ]
        ]
    },
    {
        "id": "d2b14efa.c867d8",
        "type": "json",
        "z": "79c5368b.a5f2a",
        "name": "",
        "x": 288.00001335144043,
        "y": 155.00000095367432,
        "wires": [
            [
                "6fd77b8b.8877e4",
                "a95d9dc0.b1f1c8"
            ]
        ]
    },
    {
        "id": "6fd77b8b.8877e4",
        "type": "debug",
        "z": "79c5368b.a5f2a",
        "name": "",
        "active": true,
        "console": "false",
        "complete": "false",
        "x": 484.375,
        "y": 98.53125,
        "wires": []
    },
    {
        "id": "1fce39d9.0e3ca6",
        "type": "mqtt out",
        "z": "79c5368b.a5f2a",
        "name": "Publish sensor",
        "topic": "",
        "qos": "0",
        "retain": "true",
        "broker": "694cc3e6.5e5c04",
        "x": 1229.879150390625,
        "y": 308.015869140625,
        "wires": []
    },
    {
        "id": "a95d9dc0.b1f1c8",
        "type": "switch",
        "z": "79c5368b.a5f2a",
        "name": "Identify switch",
        "property": "payload.state.buttonevent",
        "propertyType": "msg",
        "rules": [
            {
                "t": "nnull"
            },
            {
                "t": "else"
            }
        ],
        "checkall": "true",
        "outputs": 2,
        "x": 490.38677978515625,
        "y": 154.56640625,
        "wires": [
            [
                "8be3f5ab.bfa7f8",
                "cfb045f2.82c69"
            ],
            [
                "4be67c1c.535dec"
            ]
        ]
    },
    {
        "id": "8be3f5ab.bfa7f8",
        "type": "debug",
        "z": "79c5368b.a5f2a",
        "name": "Pushbutton",
        "active": true,
        "console": "false",
        "complete": "payload.state.buttonevent",
        "x": 687.390625,
        "y": 100.28125,
        "wires": []
    },
    {
        "id": "4647c42.e21f03c",
        "type": "debug",
        "z": "79c5368b.a5f2a",
        "name": "Motion sensor",
        "active": true,
        "console": "false",
        "complete": "payload.state.presence",
        "x": 692.3828125,
        "y": 211.28912353515625,
        "wires": []
    },
    {
        "id": "cfb045f2.82c69",
        "type": "function",
        "z": "79c5368b.a5f2a",
        "name": "/Deconz/switch/{{id}}",
        "func": "var newmsg = {};\nnewmsg.payload = {};\nnewmsg.topic = {};\nnewmsg.topic = \"/Deconz/switch/\"+msg.payload.id;\nif(msg.payload.state.buttonevent == 1002){\n    newmsg.payload = \"OFF\";\n}else{\n    newmsg.payload = \"ON\";\n}\n//newmsg.payload.state = msg.payload.state.buttonevent;\nreturn newmsg;",
        "outputs": 1,
        "noerr": 0,
        "x": 910.0156860351562,
        "y": 148.25,
        "wires": [
            [
                "1fce39d9.0e3ca6"
            ]
        ]
    },
    {
        "id": "25423f79.bbe678",
        "type": "function",
        "z": "79c5368b.a5f2a",
        "name": "/Deconz/motion/{{id}}",
        "func": "var newmsg = {};\nnewmsg.payload = {};\nnewmsg.topic = {};\nnewmsg.topic = \"/Deconz/motion/\"+msg.payload.id;\nif(msg.payload.state.presence === false){\n    newmsg.payload = \"OFF\";\n}else{\n    newmsg.payload = \"ON\";\n}\nreturn newmsg;",
        "outputs": 1,
        "noerr": 0,
        "x": 912.5158081054688,
        "y": 260.25006103515625,
        "wires": [
            [
                "1fce39d9.0e3ca6"
            ]
        ]
    },
    {
        "id": "4be67c1c.535dec",
        "type": "switch",
        "z": "79c5368b.a5f2a",
        "name": "identify motion",
        "property": "payload.state.presence",
        "propertyType": "msg",
        "rules": [
            {
                "t": "nnull"
            },
            {
                "t": "else"
            }
        ],
        "checkall": "true",
        "outputs": 2,
        "x": 491,
        "y": 266,
        "wires": [
            [
                "4647c42.e21f03c",
                "25423f79.bbe678"
            ],
            [
                "4fb75f7d.4db19"
            ]
        ]
    },
    {
        "id": "f311c019.5a0f18",
        "type": "debug",
        "z": "79c5368b.a5f2a",
        "name": "Lightlevel sensor",
        "active": true,
        "console": "false",
        "complete": "payload.state.lightlevel",
        "x": 696,
        "y": 318,
        "wires": []
    },
    {
        "id": "7b7600a3.c2c158",
        "type": "function",
        "z": "79c5368b.a5f2a",
        "name": "/Deconz/lightlevel/{{id}}",
        "func": "// Needs to be adjusted\nvar newmsg = {};\nnewmsg.payload = {};\nnewmsg.topic = {};\nnewmsg.topic = \"/Deconz/lightlevel/\"+msg.payload.id;\nif(msg.payload.state.presence === false){\n    newmsg.payload = \"OFF\";\n}else{\n    newmsg.payload = \"ON\";\n}\nreturn newmsg;",
        "outputs": 1,
        "noerr": 0,
        "x": 915.1329956054688,
        "y": 369.9609375,
        "wires": [
            [
                "1fce39d9.0e3ca6"
            ]
        ]
    },
    {
        "id": "4fb75f7d.4db19",
        "type": "switch",
        "z": "79c5368b.a5f2a",
        "name": "identify lightlevel",
        "property": "payload.state.lightlevel",
        "propertyType": "msg",
        "rules": [
            {
                "t": "nnull"
            },
            {
                "t": "else"
            }
        ],
        "checkall": "true",
        "outputs": 2,
        "x": 493.6171875,
        "y": 375.71087646484375,
        "wires": [
            [
                "f311c019.5a0f18",
                "7b7600a3.c2c158"
            ],
            [
                "5656d567.cd4eec"
            ]
        ]
    },
    {
        "id": "25dcee0f.bb07da",
        "type": "debug",
        "z": "79c5368b.a5f2a",
        "name": "Contact sensor",
        "active": true,
        "console": "false",
        "complete": "payload.state.openclose",
        "x": 698,
        "y": 433,
        "wires": []
    },
    {
        "id": "9426c694.2894e8",
        "type": "function",
        "z": "79c5368b.a5f2a",
        "name": "/Deconz/contact/{{id}}",
        "func": "var newmsg = {};\nnewmsg.payload = {};\nnewmsg.topic = {};\nnewmsg.topic = \"/Deconz/contact/\"+msg.payload.id;\nif(msg.payload.state.contact === false){\n    newmsg.payload = \"OFF\";\n}else{\n    newmsg.payload = \"ON\";\n}\nreturn newmsg;",
        "outputs": 1,
        "noerr": 0,
        "x": 918.1329956054688,
        "y": 479.9609375,
        "wires": [
            [
                "1fce39d9.0e3ca6"
            ]
        ]
    },
    {
        "id": "5656d567.cd4eec",
        "type": "switch",
        "z": "79c5368b.a5f2a",
        "name": "identify contact",
        "property": "payload.state.openclose",
        "propertyType": "msg",
        "rules": [
            {
                "t": "nnull"
            },
            {
                "t": "else"
            }
        ],
        "checkall": "true",
        "outputs": 2,
        "x": 496.6171875,
        "y": 485.71087646484375,
        "wires": [
            [
                "25dcee0f.bb07da",
                "9426c694.2894e8"
            ],
            []
        ]
    },
    {
        "id": "a12b3fad.eec4e8",
        "type": "websocket-client",
        "z": "",
        "path": "ws://192.168.1.26:443/",
        "wholemsg": "false"
    },
    {
        "id": "694cc3e6.5e5c04",
        "type": "mqtt-broker",
        "z": "",
        "broker": "localhost",
        "port": "1883",
        "clientid": "",
        "usetls": false,
        "compatmode": true,
        "keepalive": "15",
        "cleansession": true,
        "willTopic": "",
        "willQos": "0",
        "willPayload": "",
        "birthTopic": "",
        "birthQos": "0",
        "birthPayload": ""
    }
]````