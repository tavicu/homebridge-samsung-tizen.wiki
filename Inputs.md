Since iOS 12.2 you can add custom inputs for every TV.

Inputs have two types. They can open an [Application](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Applications) or run a [Command](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Switches#command).

You can read more about how those types work in [Switches page](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Switches).

**Sometimes Inputs appear like separate accessories. Everything it's ok.**  
HomeKit needs some time to link them. You can read more in [Common Issues page](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Common-Issues#--inputs-are-appearing-like-separate-accessories).

![](https://octavian.work/ezgif-4-7bbb5c0838bd.gif)

```
{
    "name": "Bedroom TV",
    "ip": "10.20.30.40",
    "mac": "A0:B1:C2:D3:E4:F5",
    "inputs": [
        {"name": "Live TV", "type": "command", "value": ["KEY_SOURCE", "KEY_LEFT*3", "KEY_ENTER"]},
        {"name": "Netflix", "type": "app", "value": "11101200001"}
    ]
}
```

## Input settings

| Name | Description |
| :------------ | :------------ |
| name | **Required** Name of the input for HomeKit |
| type | **Required** Type of the input |
| value | **Required** Value of the input |