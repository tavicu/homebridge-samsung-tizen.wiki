We are starting to implement new features from SmartThings API and migrate some functionalities to their API instead of using hacks.

What's new:
- Now you can select a specific input like `HDMI1`
- You can set a specific volume for TV
- Change the picture mode
- If the API is set it will use SmartThings to change channel instead of using hacks

But before starting to use these awesome features we will need to setup SmartThings API to work with our devices.
There are a few steps but if you follow the guide it's not that hard!

In order to connect with SmartThings API we will need two keys, `api_key` which is unique for your account and it's the same for all devices and `device_id` which is specific to every device.


# Setting up the device in SmartThings app
1. The first step is to install the SmartThings app on your Phone
2. Then you want to make sure you add your TV to SmartThings app and that you can control the TV. Make sure you can control the TV because if you didn't use the app for a long time, SmartThings will remove the device connection and you will have to add it again to the app.

# Getting the `api_key`
1. You must go to https://account.smartthings.com/tokens
2. Login with the same credentials you used in the SmartThings app
3. Click on `Generate new token`
4. On `Token Name` insert a name for your token so you will be able to identify it. For example `Homebridge Samsung-Tizen`
5. On `Authorized Scopes` you can select all checkboxes. I suggest selecting everything from the list because I don't know what features will be included in a future version or what SmartThings API want to access when you use one of the current feature. 
6. Click `Generate token` on the lower part of the screen
7. Copy the token key! Please make sure you copy it now because after refresh you will not be able to see the token key ever again and you will have to generate a new token.

_If you don't want to select everything from the `Authorized Scopes` the minimum you need is all from `Devices`, `Installed Applications`, `Applications`, `Channels`, `Custom Capabilites` and `Device Profiles`. But again, depending on the features you may get Unauthorized response from SmartThings API_

# Getting the `device_id`
1. You go https://account.smartthings.com/
2. Login with the seme credentials you used in the SmartThings app
3. On the top bar select `My Devices`
4. Now you should see a list with all your devices added to SmartThings App
5. From the list select your TV
6. A new page will open with informations regarding that TV and our `device_id` is part of the URL
7. Example of URL: `https://[...].api.smartthings.com/device/show/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXX`
8. The `device_id` will be `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXX`
9. If you have multiple TVs repet everything from the step `3` for each TV and copy the device_id for each one

# Adding the keys to our configuration
- If you are using Config UI X you can do this from the settings of the plugin
- If you like to be the master of your config and edit it then here are some examples:

```
{
    "platform": "SamsungTizen",
    "devices": [
        {
            "name": "Bedroom TV",
            "ip": "10.20.30.40",
            "mac": "A0:B1:C2:D3:E4:F5",
            "api_key": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXX",
            "device_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXX"
        }
    ]
}
```

If you have multiple devices you can set the `api_key` as general and it will apply to all devices like this:

```
{
    "platform": "SamsungTizen",
    "api_key": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXX",
    "devices": [
        {
            "name": "Bedroom TV",
            "ip": "10.20.30.40",
            "mac": "A0:B1:C2:D3:E4:F5",
            "device_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXX"
        },
        {
            "name": "Living ROom TV",
            "ip": "10.20.30.40",
            "mac": "A0:B1:C2:D3:E4:F5",
            "device_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXX"
        }
    ]
}
```

Now all you have to do is to restart the Homebridge server and you are set!

***

Ok Ok, the Smart Things API is set but how do I use all the new cool stuff????

- Inputs page: https://github.com/tavicu/homebridge-samsung-tizen/wiki/Inputs
- Swiches page: https://github.com/tavicu/homebridge-samsung-tizen/wiki/Switches