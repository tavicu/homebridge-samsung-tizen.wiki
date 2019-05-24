Switches allows you to create custom accessories with actions that can't be done with the main accessory.

```
{
    "name": "Bedroom TV",
    "ip": "10.20.30.40",
    "mac": "A0:B1:C2:D3:E4:F5",
    "switches": [
        {"name": "Mute",  "mute": true},
        {"name": "Sleep", "sleep": 60}
    ]
}
```

### A switch can take all commands
This for example will: Set a sleep time for 60 minutes, mute the TV, change the aspect ratio to 16:9 and switch the TV to channel 13
```
{"name": "All", "sleep": 60, "mute": true, "command": "KEY_16_9", "channel": 13}
```

## Switch settings

| Name | Description |
| :------------ | :------------ |
| name | **Required** Name of the switch for HomeKit. The device name will be appended |
| [power](#power) | Power on TV before running actions |
| [app](#application) | Open a selected application. You can get the application id from [Applications page](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Applications) |
| [sleep](#sleep) | This will turn OFF the TV after a specific time |
| [mute](#mute) | Send the mute command |
| [channel](#channel) | Switch TV to a channel |
| [command](#command) | Send command(s) to TV. You can find [examples below]() |

### Power

By default a switch will throw an error if the TV is OFF.
Setting the `power` parameter to `true` will first turn ON the TV then run other commands.

Example of sending the `KEY_VOLUP` command after the TV will be turned ON:
```
{"name": "Command 1", "power": true, "command": "KEY_VOLUP"}
```


### Application

You have the option to open an application that is installed on the TV.

Check the [Applications page](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Applications) where you can find more informations on how to get the ids of applications.

Example of opening the Netflix app:
```
{"name": "Netflix", "app": "11101200001"}
```


### Sleep

This will set the sleep command and turn OFF the TV after a specific time.
The value is in **minutes**.

Example of sleep in 10 minutes:
```
{"name": "Sleep", "sleep": 10}
```

### Mute

Send the `KEY_MUTE` to TV.

Unfortunately there is no method to get the state of volume from the TV.
This results in a **toggle** command. This means that if your TV is already on mute and you switch this accessory, it will unmute it.

Example of command:
```
{"name": "Mute", "mute": true}
```

### Channel

Change the TV to a specific channel.

Example of changing to channel 13:
```
{"name": "Ch 13", "channel": 13}
```

### Command

Send commands to TV. You can find a list with the options you can send on [Commands page]()

Example of sending a command:
```
{"name": "Vol Up", "command": "KEY_VOLUP"}
```

Example of sending multiple commands:
```
{"name": "Multiple commands", "command": ["KEY_LEFT", "KEY_RIGHT", "KEY_UP"]}
```

Example of sending a command multiple times:
```
{"name": "Vol Up", "command": "KEY_VOLUP*5"}
```

Example of holding a key for 5 seconds (the time must be in seconds):
```
{"name": "Vol Up", "command": "KEY_VOLUP*5s"}
```