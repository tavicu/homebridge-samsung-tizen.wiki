Since iOS 12.2 you can add custom inputs for every TV.

Inputs have two types. They can open an [Application]() or run a [Command]().

You can read more about how those types work in [Switches page]().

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