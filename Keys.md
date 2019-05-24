Since iOS 12.2 TVs can be controled from Remote Control.

There is a default mapping of the buttons but you can change it if you want.

![](https://octavian.work/ezgif-4-d5c45aa5f049.gif)

### Default mapping

| Button | Command |
| :------------ | :------------ |
| REWIND | KEY_REWIND |
| FAST_FORWARD | KEY_FF |
| NEXT_TRACK | - |
| PREVIOUS_TRACK | - |
| ARROW_UP | KEY_UP |
| ARROW_DOWN | KEY_DOWN |
| ARROW_LEFT | KEY_LEFT |
| ARROW_RIGHT | KEY_RIGHT |
| SELECT | KEY_ENTER |
| BACK | KEY_RETURN |
| EXIT | KEY_HOME |
| PLAY_PAUSE | KEY_PLAY_BACK |
| INFORMATION | KEY_INFO |

### How to change it

Change buttons to new keys
```
"platforms": [
    {
        "platform": "SamsungTizen",
        "devices": [
            {
                "name": "Bedroom TV",
                "ip": "10.20.30.40",
                "mac": "A0:B1:C2:D3:E4:F5",
                "keys": {
                    "REWIND": "KEY_REWIND",
                    "SELECT": "KEY_ENTER"
                }
            }
        ]
    }
]
```

You can also send a list of commands to run
```
"platforms": [
    {
        "platform": "SamsungTizen",
        "devices": [
            {
                "name": "Bedroom TV",
                "ip": "10.20.30.40",
                "mac": "A0:B1:C2:D3:E4:F5",
                "keys": {
                    "REWIND": ["KEY_REWIND", "KEY_REWIND"],
                    "SELECT": "KEY_ENTER"
                }
            }
        ]
    }
]
```

In the examples above the keys will affect only the device where you add them.
You can also set the keys so they apply to every device like this
```
"platforms": [
    {
        "platform": "SamsungTizen",
        "keys": {
            "REWIND": ["KEY_REWIND", "KEY_REWIND"],
            "SELECT": "KEY_ENTER"
        },
        "devices": [
            {
                "name": "Bedroom TV",
                "ip": "10.20.30.40",
                "mac": "A0:B1:C2:D3:E4:F5"
            },
            {
                "name": "Living Room TV",
                "ip": "10.20.30.50",
                "mac": "A0:B1:C2:D3:E4:F6"
            }
        ]
    }
]
```