The Sonoff Pow R2 not only acts as a power switch, but can also monitor power consumption. This is an example of how to set it up with Otto, to monitoring power consumption for a car charging point.

<img src="https://raw.githubusercontent.com/douglas-gibbons/otto/master/wiki/images/car-charge.jpg" width="200" />

#### Prerequisites

* Otto controls devices using MQTT over websockets, so you'll need an [MQTT broker with websockets enabled](http://www.steves-internet-guide.com/mqtt-websockets/).
* The Sonoff Pow R2, should be correctly wired in between the mains power and the charger unit
* The device should be flashed with [Tasmota](https://github.com/arendst/Sonoff-Tasmota/wiki/Flashing) firmware
* [Wi-Fi access](https://github.com/arendst/Sonoff-Tasmota/wiki/Initial-Configuration#configure-wi-fi) should be configured
* There is usually no need to install Otto, as it is freely available at [otto.zenly.xyz](https://otto.zenly.xyz/).

<img src="https://raw.githubusercontent.com/douglas-gibbons/otto/master/wiki/images/sonoff-pow2.jpg" width="200" />
           
### Setting Up The Device

#### MQTT

1. From the device's web page, click on "Configuration" and then "Configure MQTT"
1. Set up the Host, Port, Client, User and Password of your MQTT broker
1. Change "Topic" to be a unique device name. For example "charger", in this case
1. Click "save" and let the device restart

#### Module Type Configuration

On the Tasmota web interface select "Configuration Module" and set the module type to "Sonoff Pow R2"

#### Console Options

Click on "Console", type in the following two lines (press [enter] after each line).

```
PowerRetain 1
SensorRetain 1
```

I also set the clock to my local time and set daylight saving time. This is for my timezone in California. Yours may well be different (see [time settings](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#timestd)).

```
TIMEDST 0,2,3,1,2,-420
TIMESTD 0,1,11,1,2,-480
```

The Sonoff Pow R2 should now be publishing messages to your MQTT broker.  You'll need to know the topics of these message for configuring Otto. These can be seen from the console output:

[[/images/pow2-console.png|Pow2 console]]

### Setting Up Otto

#### MQTT Broker Configuration

First configure Otto to access your MQTT broker. Enter your settings on the [configuration page](https://otto.zenly.xyz/identity). The settings will be saved in your browser's local storage.

The "Discovery Prefix" box is the first part of the configuration message topic that you'll use. It's what Otto uses to find it's configuration messages.  In this case; we're set it to "Otto".

Press "Connect" and make sure that you can connect to your MQTT broker.

#### Device Configuration Messages

Now that you're connected to your broker, publish some messages to let Otto discover your device. The [publish screen](https://otto.zenly.xyz/publish) in Otto can be used for this.

Press the "New Device" button on the [devices](https://otto.zenly.xyz/devices) page and configure topics for sensor readings and switches.

For example, these are the configuration I would use:

### The power switch

* Name: car charger
* Device type: switch
* Command Topic: cmnd/charger/POWER
* State Topic: stat/charger/POWER

[[/images/pow2-edit.png|Create device]]

### Current sensor

* Name: Charger current
* Device Type: sensor
* State Topic: tele/charger/POWER
* State Json Path: ENERGY.Current
* Unit of Measurement: A

### Total power usage from yesterday

This is why it is important to set the clock to the correct timezone):

* Name: Charger energy usage yesterday
* Device Type: sensor
* State Topic: tele/charger/SENSOR
* State Json Path: ENERGY.Yesterday
* Unit of Measurement: kWh

### Total power so far today:

* Name: Charger energy usage today
* Device Type: sensor
* State Topic: tele/charger/SENSOR
* State Json Path: ENERGY.Today
* Unit of Measurement: kWh

If all goes to plan, you should now be able to visit the [control](https://otto.zenly.xyz/control) page of Otto, and be able to turn on and off your charger, as well as view energy readings.

[[/images/pow2.png|Devices]]

