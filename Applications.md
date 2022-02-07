We made a table with IDs we know until now but we cannot guarantee that it will work for your TV.

Depending on which year the TV was released and which version of app you have installed, the ID can be different. If these IDs don't work, below you can find instructions on how to get a list with installed applications from your TV.

| Application | Older TVs (< 2020) | Newer TVs (>= 2020) |
| :------------ | :------------ | :------------ |
| Netflix | 11101200001 | 3201907018807 |
| YouTube | 111299001912 | 111299001912 |
| YouTube TV | - | 3201707014489 |
| YouTube Kids | 3201611010983 | 3201611010983 |
| HBO GO | 3201706012478 | - |
| HBO Max | - | 3201601007230 |
| Hulu | - | 3201601007625 |
| Plex | 3201512006963 | 3201512006963 |
| Prime Video | 3201512006785 | 3201910019365 |
| Rakuten TV | 3201511006428 | 3201511006428 |
| Disney+ | 3201901017640 | 3201901017640 |
| NOW TV | 3201603008746 | 3201603008746 |
| NOW PlayTV | 3202011022131 | - |
| VOYO.RO | 111299000769 | - |
| Discovery+ | - | 3201803015944 |
| Apple TV | - | 3201807016597 |
| Apple Music | - | 3201908019041 |
| Amazon Music | 3201710014874 | - |
| Spotify | 3201606009684 | 3201606009684 |
| TIDAL | 3201805016367 | - |
| TuneIn | 121299000101 | - |
| Deezer | 3201608010191 | - |
| Radio UK | 3201711015226 | - |
| Radio WOW | 3202012022468 | - |
| Steam Link | 3201702011851 | - |
| Gallery | 3201710015037 | 3201710015037 |
| Internet | org.tizen.browser | 3201907018784 |
| Focus Sat | 3201906018693 | - |
| PrivacyChoices | 3201909019271 | - |
| AntenaPlay.ro | 3201611011005 | - |
| Eurosport Player | 3201703012079 | 3201703012079 |
| EduPedia | 3201608010385 | - |
| BBC News | 3201602007865 | 3201602007865 |
| BBC Sounds | - | 3202003020365 |
| BBC iPlayer | - | 3201601007670 |
| The Weather Network | 111399000741 | - |
| Orange TV Go | 3201710014866 | - |
| Facebook Watch | 11091000000 | 11091000000 |
| ITV Hub | 121299000089 | 121299000089 |
| UKTV Play | - | 3201806016432 |
| All 4 | - | 111299002148 |
| VUDU | - | 111012010001 |
| Explore Google Assistant | - | 3202004020674 |
| Amazon Alexa | - | 3202004020626 |
| My5 | 121299000612 | 121299000612 |
| SmartThings | 3201710015016 | 3201910019378 |
| BritBox | - | 3201909019175 |
| TikTok | - | 3202008021577 |
| RaiPlay | - | 111399002034 |
| DAZN | - | 3201806016390 |
| McAfee Security | 3201612011418 | - |
| hayu | 3201806016381 | - |
| Tubi Free Movies ＆ TV | - | 3201504001965 |
| CTV | - | 3201506003486 |
| Crave | 3201506003488 | 3201506003488 |
| MLB | 3201603008210 | - |
| Love Nature 4K | 3201703012065 | - |
| SiriusXM | 111399002220 | - |
| 7plus | 3201803015934 | 3201803015934 |
| 9Now | 3201607010031 | - |
| Kayo Sports | 3201910019354 | - |
| ABC iview | 3201812017479 | - |
| 10 play | 3201812017479 | 3201704012147 |
| Telstra TV Box Office | 11101000407 | - |
| Telecine | 3201604009182 | - |
| globoplay | 3201908019022 | - |
| DIRECTV GO | 3201907018786 | - |
| Stan | - | 3201606009798 |
| BINGE | - | 3202010022098 |
| Foxtel | - | 3201910019449 |
| SBS On Demand | - | 3201510005981 |
| Security Center | - | 3202009021877 |
| Google Duo | - | 3202008021439 |
| Kidoodle.TV FREE, KidSafe Videos | - | 3201910019457 |
| Emby | - | vYmY3ACVaa.emby |
| Pathe Thuis | - | 3201506003175 |
| Canaal Digitaal | - | 3201803015869 |
| NL Ziet | - | 3202012022421 |
| NPO | - | 3201706014250 |
| Kijk | - | 3201901017768 |
| Videoland | - | 3201810017074 |
| Universal Guide | 3201710015067 | - |
| CANAL+ | - | 3201606009910 |
| Molotov | - | 3201611011210 |
| OQEE by Free | - | 3202103023185 |
| B.tv | - | 3201910019420 |
| RMC Sport | - | 3201704012212 |
| Telefoot | - | 3202008021462 |
| Playzer | - | 3201810017091 |
| OCS | - | 3201703012029 |
| ARTE | - | 3202011022316 |
| Benshi | - | 3202007021336 |
| france.tv | - | 3202103023232 |


# Getting list with installed applications from your TV

Here you will find instructions on how to retrieve the installed apps depending on which year your model of TV was released.

Unfortunately starting with 2020 Samsung removed the automatic way of retrieving the list and it is more complicated, requiring the installation of a program on your personal computer.

Please follow the instructions below matching your model year. If you don't know which year your TV is from, please do your own research on Google by TV model number. You will find everything you need on Samsung's website.

If you find an application that is not in our table, please open an Issue so we can add it :)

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

Unfortunately Samsung decided to remove the API that we used to get installed applications.
The good news is that we still have an option available that will require installing Tizen Studio on your personal computer.

1. Download and install `Tizen Studio` and `TV Extensions-<version>`. https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/installing-tv-sdk.html

2. Put your TV in Developer Mode and set the IP of your PC where you installed Tizen Studio. https://developer.samsung.com/smarttv/develop/getting-started/using-sdk/tv-device.html

3. In Tizen Studio Device Manager, right click on the entry with your TV and select `Installed Web App List` from the dropdown.
If you can't see `Installed Web App List` in the dropdown, make sure you installed the TV Extenstion from the first step!

4. A list with all installed applications should appear. 

5. As ID use the value from `App ID - WAS`.

6. You can uninstall Tizen Studio now.
