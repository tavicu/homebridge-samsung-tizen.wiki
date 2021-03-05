# Applications list

We made a table with IDs we know until now but we cannot guarantee that it will work for your TV.

Depending on which year the TV was released and which version of app you have installed, the ID can be different. If these IDs don't work, below you can find instructions on how to get a list with installed applications from your TV.

| Application | Older TVs (< 2020) | Newer TVs (>= 2020) |
| :------------ | :------------ | :------------ |
| YouTube | 111299001912 | 111299001912 |
| Netflix | 11101200001 | 3201907018807 |
| HBO GO | 3201706012478 | - |
| Internet | org.tizen.browser | 3201907018784 |
| Steam Link | 3201702011851 | - |
| Prime Video | 3201512006785 | 3201910019365 |

# Getting list with installed applications from your TV

Here you will find instructions on how to retrieve the installed apps depending on which year your model of TV was released.

Unfortunately starting with 2020 Samsung removed the automatic way of retrieving the list and it is more complicated, requiring the installation of a program on your personal computer.

Please follow the instructions below matching your model year. If you don't know which year your TV is from, please do your own research on Google by TV model number. You will find everything you need on Samsung's website.

## Older TVs (Model year < 2020)

Start the homebridge server with **tizen-apps** as parameter (`homebridge tizen-apps`) and it will show a table with all the apps that are installed on the TV.

**Please make sure your TV is ON and paired.**

---

Another option is to set the `app_list` to `true` in the config file.

```
"platforms": [
    {
        "platform": "SamsungTizen",
        "app_list": true,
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

## Newer TVs (Model year >= 2020)

_In Working - Soon_
