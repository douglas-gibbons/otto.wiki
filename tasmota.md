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

First, configure your MQTT connection in the [configuration panel](https://otto.zenly.xyz/identity), then go to the [devices](https://otto.zenly.xyz/devices) screen and click the button to add a device, filling in the MQTT topics for the Tasmota device.

The "command topic" is generally of the form; `cmnd/DEVICE_NAME/POWER`, and the "state topic" would look like; `stat/DEVICE_NAME/POWER`. Where DEVICE_NAME is the name of the tasmota device. If you're unsure, check the console logs of the device.

You can also configure Otto to take sensor readings from Tasmota devices. See [this example](pow2).
