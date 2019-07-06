Follow this page to find out how to install and configure the plugin!

## Requirements to run the plugin
- Homebridge >= 0.4.48
- Node.js >= 8.0.0
- iOS >= 12.2

***

## 1. Check if TV is compatible
In order to check access the folowing url `http://TV_IP:8001/api/v2/` (replace TV_IP with your TV IP).
The page should return informations regarding your TV.
If the endpoint is not working then your TV is not compatible with the plugin.

Please understand that some TV's are not compatible even if the endpoint is working. Some use a different type of pairing (with PIN) that it's not supported.

You can read more on [Samsung Developers page](https://developer.samsung.com/tv/develop/extension-libraries/smart-view-sdk/receiver-apps/debugging).

## 2. Homebridge Server

Make sure you have a working Homebridge server.
You can check the plugin [README](https://github.com/nfarina/homebridge/blob/master/README.md) where is described how to install it.

## 3. Installing the plugin

Install the plugin with npm globally with this command: `sudo npm install -g --unsafe-perm homebridge-samsung-tizen`

## 4. Config

Once you install the plugin you will have to update your configuration file.

The path for config file should be `~/.homebridge/config.json`. If you don't know where your config file is please refer to [Homebridge README](https://github.com/nfarina/homebridge/blob/master/README.md)

You can find a detalied example of how the config file should look [over here](https://github.com/tavicu/homebridge-samsung-tizen/blob/master/config-sample.json).

The **IP address** and **MAC address** are required in order to send the commands and wake the TV with **WoL** (Wake on LAN) protocol!

Check [Configuration page](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Configuration) for more config options!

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

## 5. Pairing

First time when you run the plugin with a new TV it will need to pair.

In order to do that the TV must be ON. Then start the Homebridge server and after everything loaded on the TV you should see a popup asking your permission to pair. You need to click `Allow`!

## 6. Adding the TV to Home App

Since HomeKit expects only one TV per bridge they will be declared as external accessories and acts as a bridge.

This means that TV will not appear in your Home App until you add them!

In order to do this follow this steps:
- Open the Home App
- Go to **Add Accessory**
- On the bottom click **Don't Have a Code or Can't scan?**
- TV should appear on **Nearby Accessories** section
- Click on it and follow the steps in order to add it
- The `PIN` is the code you set in **config.json** file on `bridge` - `pin`

![](https://octavian.work/ezgif-4-89be70ac1218.gif)