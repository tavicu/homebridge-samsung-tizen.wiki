Below you can find a table with most common apps.

| Application | Older TVs (< 2020) | Newer TVs (>= 2020) |
| :------------ | :------------ | :------------ |
| YouTube | 111299001912 | 111299001912 |
| Netflix | 11101200001 | 3201907018807 |
| HBO GO | 3201706012478 | - |
| Internet | org.tizen.browser | 3201907018784 |
| Steam Link | 3201702011851 | - |
| Prime Video | 3201512006785 | 3201910019365 |

## Getting list with apps installed on TV

If you don't find what you are looking for you can start the homebridge server with **tizen-apps** as parameter (`homebridge tizen-apps`) and it will show a table with all the apps that are installed on the TV.

Please make sure your TV is ON and paired.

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

---

If you have a problem and the table is not showing read the steps from [Common Issues page](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Common-Issues) on **[how to open an issue](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Common-Issues#how-to-open-a-new-issue)**.

**Posting the logs from debug it's a must!**