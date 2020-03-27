The [Tasmota](https://tasmota.github.io/docs/#/Home) project provides open source hardware for IoT devices. Otto can be used as a control panel for multiple Tasmota devices.

#### Prerequisites

Otto controls devices using MQTT over websockets, so you'll need an [MQTT broker with secure websockets enabled](http://www.steves-internet-guide.com/mqtt-websockets/).

There is usually no need to install Otto itself, as it is freely available at [otto.zenly.xyz](https://otto.zenly.xyz/).

#### Setting up a Tasmota device

Once you have a Tasmota device up and running on your WiFI network it can be configured to run with Otto:

1. From the device's web page, click on "Configuration" and then "Configure MQTT"
1. Set up the Host, Port, Client, User and Password of your MQTT broker
1. Change "Topic" to be a unique device name. For example "bob", in my case, because the light I want to control is called "bob" (don't ask me why)
1. Click "save" and let the device restart
1. Otto uses retained messages, so click on "Console", type in `PowerRetain 1` then press Enter to enable retained messages

![screenshot](https://raw.githubusercontent.com/douglas-gibbons/otto/master/wiki/images/tasmota-screenshot.png)

Your device should now be sending and receiving messages to and from your MQTT broker. Now you need to create a configuration message on your MQTT broker to tell Otto all about your device.

#### Creating a Config Message for Otto

Otto populates its control panel by reading retained configuration messages from your MQTT broker.

Tasmota devices can automatically send these configuration messages. Simply run `SetOption19 1` in the Tasmota console.
You may also want to change the name of the device; for example typing `FriendlyName sprinkler` in the Tasmota console changes the name of the device to "sprinkler".

Note that you'll have to use "homeassistant" as the discovery prefix in otto, as this is where Tasmota devices publish their discovery messages.
