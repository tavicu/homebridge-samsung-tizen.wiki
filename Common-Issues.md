Here are listed the most common issues that users had using the plugin.


## How to open a new Issue

**Before opening an Issue make sure you checked the documentation for a solution to your problem and that you [searched on closed issues](https://github.com/tavicu/homebridge-samsung-tizen/issues?q=is%3Aissue+).**

Make sure your TV is compatible with the plugin! Check [Installation page](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Installation) to see how to do it!

Try to describe your problem in a few words and how i can replicate it!

Start Homebridge in debug mode with `DEBUG=* homebridge -D` command and add the logs that are related to this plugin.

### Opening an Issue without **reading this documentation** or without **debug logs** will be closed!


***

### - Delay when turning TV OFF from remote

When the TV is turning OFF there is a delay of ~15 seconds where it stills respond like it's ON.
That's why you have a delay of a few seconds when you turn your TV off from your remote.

***

### - TV is turning ON but no other command works

Turning ON the TV is working because is using a general protocol (Wake on LAN) which is compatible with most of the devices.
The rest of the commands are sent through Samsung API and if your TV is not compatible they will not work!

If your TV is compatible make sure you didn't click `Deny` when the popup to pair appeared.
On TV go to `Settings` - `General` - `External Device Manager` - `Device Connection Manager` - `Device List` and make sure you didn't select `Deny`.

***

### - HomeBridge is crashing

The server is crashing at load with the folowing error `SyntaxError: Unexpected token ...`
Update your **Node** to a newer version.

***

### - TV is not showing the pair popup.

On TV go to `Settings` - `General` - `External Device Manager` - `Device Connection Manager` - `Device List` and make sure you didn't select `Deny`.

Try to hard reset your TV. To do this turn ON the TV then press on power key from the remote for 3 seconds until TV restarts and show Samsung logo.

***

### - TV is always asking for permissions

On TV go to `Settings` - `General` - `External Device Manager` - `Device Connection Manager` and set `Access Notification` to `Off`.

***

### - Inputs are appearing like separate accessories

Sometimes when you add Inputs it takes some time for HomeKit to make the link between inputs and TV.
You can try restarting the Home app. If it's still not working just wait a few minutes.

***

### - Can't add TV after removing or making changes

The TV has a unique UUID created based on TV Mac address. Sometimes after removing the TV from Home App you will not be able to repair it because HomeKit sees as it's already paired. In this case you can force to change the UUID of device on Homebridge so HomeKit will see it as a new device. You can do this by setting a `uuid` parameter with any value (as text) you want.

```
{
    "name": "Bedroom TV",
    "ip": "10.20.30.40",
    "mac": "A0:B1:C2:D3:E4:F5",
    "uuid": "A1"
}
```