On this page you can find more details on how to customize the settings for your TVs.

Platform should always be **SamsungTizen** then on the devices you can add your Samsung TV's

The **IP address** and **MAC address** are required in order to send the commands and wake the TV with **WoL** (Wake on LAN) protocol.

### Example of basic configuration:
```
"platforms": [
    {
        "platform": "SamsungTizen",
        "devices": [
            {
                "name": "Bedroom TV",
                "ip": "10.20.30.40",
                "mac": "A0:B1:C2:D3:E4:F5"
            }
        ]
    }
]
```

### Example of configuration with multiple TVs:
```
"platforms": [
    {
        "platform": "SamsungTizen",
        "devices": [
            {
                "name": "Bedroom TV",
                "ip": "10.20.30.40",
                "mac": "A0:B1:C2:D3:E4:F5"
            },
            {
                "name": "Living Room TV",
                "ip": "10.20.30.41",
                "mac": "A0:B1:C2:D3:E4:F6"
            }
        ]
    }
]
```

## Device settings

| Name | Default | Description |
| :------------ | :------------ | :------------ |
| name | - | **Required** Name of the device for HomeKit |
| ip | - | **Required** The IP address of the device. I recommend setting a static IP for the device on your router settings |
| mac | - | **Required** The MAC address of the device. This is required to turn the TV ON |
| keys | - | Changing the default keys for buttons from Remote Control. Read more **[here](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Keys)** |
| inputs | - | Custom inputs. Read more **[here](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Inputs)** |
| switches | - | Custom switches. Read more **[here](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Switches)** |
| [delay](#delay) | `400` | The delay between commands in miliseconds |
| [refresh](#refresh) | `{main: 10000, switch: 30000}` | Intervals for refreshing accessories in the background |

## Options

### Delay

When you have a list of commands they have a delay between them.
By default this is set to **400ms**. Lowering this value may result in not sending some of the commands.

Example how to set it:
```
{
    "name": "Bedroom TV",
    "ip": "10.20.30.40",
    "mac": "A0:B1:C2:D3:E4:F5",
    "delay": 500
}
```

### Refresh

By default the plugin will refresh the status of accessories in the background.

There are two types of accessories.
- **main** for the main accessory that toggle the TV on and off
- **switch** for the custom accessories

The value are in miliseconds. So `10000` represents **10 seconds**.
The options have a default and minimum value.

Setting a value lower than the minimum one will just use the minimum.
I don't recommend lowering the values if you don't use automations based on TV status!

- **main** - default: **10 seconds**, minimum: **500 miliseconds**
- **switch** - default: **30 seconds**, minimum: **1 second**

Example of how to set it:
```
{
    "name": "Bedroom TV",
    "ip": "10.20.30.40",
    "mac": "A0:B1:C2:D3:E4:F5",
    "refresh": 5000
}
```

The plugin supports multiple settings for this option. Here are some examples:

- **5 seconds** for **both** types: `"refresh": 5000`
- **disable** refresh for **both** types: `"refresh": false`
- **5 seconds** for **main** and default for **switch**: `"refresh": {"main": 5000}`
- **5 seconds** for **main** and disable for **switch**: `"refresh": {"main": 5000, "switch": false}`