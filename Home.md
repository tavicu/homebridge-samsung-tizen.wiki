This is a plugin for [homebridge](https://github.com/nfarina/homebridge).
It allows you to control your Samsung TV with HomeKit and Siri.

Please follow [Installation page](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Installation) for step by step instructions on how to install it!

If you do have a problem please check [Common Issues page](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Common-Issues) where you find answers for most common issues!
In case you didn't find your answer make sure to follow the indications from that page of **[how to open an issue](https://github.com/tavicu/homebridge-samsung-tizen/wiki/Common-Issues#how-to-open-a-new-issue)**!

**Issues that are opened without reading this documentation will be closed right away!**

***

At first when I developed this plugin I did it because nothing was working fine! After having a good version I released it to public so others can enjoy it :)
A few months later and the plugin started to be a success. So people wanted to have new features implemented!

Maintaining the plugin and adding new features it's made in my spare time!
If you do want to help me first you can **star this plugin**. And if you realllly want to help me, you can donate through [PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=5QLCDRNH77Z9L&source=url) whatever you think I deserve :D

***

## Important Notes
- The Tizen API will not work if the TV is powered down. In order to turn the TV on we send a WoL (Wake on LAN) command to the **MAC address**. That's why the **IP address** and **MAC address** are **required**.

- Unfortunately the Tizen API will not offer information about the TV, like the current channel, volume or if the TV is on mute or not. That's why the custom switches are stateless switches (except sleep). *This means the switch will always be OFF*.

- The custom switches that are sending a list of commands will have a delay between them. By default the delay is set to `400 ms` but it can be changed in the config file. *Setting it to a lower value may result in not sending some of the commands*.

- When you are turning the TV ON or OFF there is a delay of three seconds until you can send another command. That's why if you will try to toggle the switch right away after you already did, it will show you as failed and in the console you will get a message that the TV is in powering ON/OFF process.