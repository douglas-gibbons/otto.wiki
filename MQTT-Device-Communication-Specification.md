## Purpose

This document outlines a format of [MQTT](http://mqtt.org/) message flow as used in several existing applications, including:

* [Home Assistant](https://www.home-assistant.io/docs/mqtt/discovery/)
* [Tasmota](https://tasmota.github.io/docs/#/MQTT)
* [Otto](https://otto.zenly.xyz/docs/discovery)
* [ESPHome](https://esphome.io/components/mqtt.html)

Applications may extend the basic messaging format for additional functionality. The MQTT protocol's use is wide ranging, and so this document does not seek to define _all_ messaging formats in common use, merely describe one common message flow.

## Definitions

* **Controller**: An entity that controls devices. This may be an application, or even another device
* **Device**: An entity that can respond to commands to change its state; for example an intelligent light bulb
* **Sensor**: An entity that can publish readings, such as a digital thermometer. A device may also be a sensor


## Message Flow

Three types of message are published:

* Discovery
* Command
* State

**Discovery** messages are used to broadcast information about devices and sensors. They can be published by the device itself, or another entity.

**Commend** messages are published by controllers and read by devices. A Command message is an order to change the state of a device (e.g. turn light on).

**State** messages are published by devices and sensors and refer to the device state. This may be a measurement, published on a regular basis (e.g. temperature reading), or a changed state of a device (e.g. that a light is now on)

#### Typical "Control" Message Flow

##### Setup

1. A Controller reads discovery topics to determine:
  1. what devices exist
  1. what command topics are used to controller them
  1. what state topics are used to determine the current state of devices
1. The controller reads state messages to determine the current state of devices

##### Control

1. A user interacts with the controller to change the state of a device
1. The controller publishes a command message to change the state of a device
1. The device reads the command message and changes its state
1. Once the device has changed its state, it publishes a state message to reflect the change
1. The controller reads the state message and updates its information about the device

#### Typical "Sensor" Message Flow

Message flow for sensors is much the same as a control flow, however, no control messages are needed. State messages may be published by sensors on a regular basis.

## Message Format

### Discovery

Discovery messages are stored on the MQTT broker and are picked up by subscribers of the message topic. Applications such as [Home Assistant](https://www.home-assistant.io/docs/mqtt/discovery/) make use of this feature for device discovery.

The [retain](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html#_Toc3901104) flag must be set to `1` for discovery messages, so that controllers can discover devices and sensors as soon as they connect to the MQTT broker.

A device or sensor may have more than one discovery topic associated with it; for example a sensor with several outputs.

Discovery messages are published to topics that match the pattern:

`<discovery_prefix>/<component>/[<secondary_object_id>/]<primary_object_id>/config`

Where:
* `discovery_prefix`: a pre-configured name used for message discovery
* `component`: the type of device or sensor, such as "switch", or "sensor". Different applications support different types of component
* `primary_object_id`: Primary identifier name of the object
* `secondary_object_id`: Optional secondary identifier for the object

The combination of component, object_id, and (where supplied) secondary_object_id form a unique identifier for the device or sensor.

Example discovery topic:

`homeassistant/swtich/light1/config`

Systems reading discovery messages should subscribe to these topics:

* `<discovery_prefix>/<component>/+/+/config`
* `<discovery_prefix>/<component>/+/config`

Where `<component>` is the component type, such as `switch` or `sensor`

Refer to [topic wildcards](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html#_Toc3901242) for use of wildcards ("+", and "#").

Message payloads for discovery messages are json format, with the following fields:

* `name`: Human readable identifier
* `command_topic` or `cmd_t` (optional): The MQTT topic that the device subscribes to, for it to read commands
* `state_topic` or `stat_t`: The MQTT topic that the device or sensor publishes state to
* `unit_of_measurement` or `unit_of_meas` (optional): Human readable format for the units of the state.
* `json_path` or `val_tpl` (optional): Json path to the state value in the state topic. Without this field, the state_topic is assumed to have a raw state as its message.  The format of this field is [JSONPath Syntax](https://github.com/kennknowles/python-jsonpath-rw#jsonpath-syntax)

Example device discovery payload for a device:

```
{
  "name":"Outside light",
  "state_topic":"stat/light2/POWER",
  "command_topic":"cmnd/light2/POWER",
}
```

Example device discovery payload for a sensor:

```
{
  "name":"Charger current",
  "state_topic":"tele/charger/SENSOR",
  "unit_of_measurement":"A",
  "json_path":"ENERGY.Current"
}
```

Additional fields may be added for additional metadata, such as `manufacturer` and `model`.

### Command

Devices subscribe to command messages to listen for status changes that they should act upon.

The payload for command messages should be one of:

* `ON`: Change the state to ON
* `OFF`: Change the state to OFF

### State

State messages sent by devices and sensors can have payloads of plain text, or JSON.

The [retain](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html#_Toc3901104) flag must be set to `1` for state messages, so that controllers can discover the current states of devices.

The payload for plain text state messages should be one of:

* `ON`: Device is currently "ON"
* `OFF`: Device is currently "OFF"
* A plain text representation of a reading, such as `21.04` for a temperature reading

Where JSON payloads are given, the json_path field of the discovery message may be used to specify a reading to collect.  Where several readings are needed, several discovery messages should be published.

Example JSON payload

```
{
	"Time": "2019-12-22T03:35:57",
	"ENERGY": {
		"Voltage": 121,
		"Current": 0.37
	}
}
```

With the above payload, setting a json_path of `ENERGY.Current` relates to the value of 0.37 above.


## References

* [MQTT V5.0 protocol](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html) specification
* [MQTT Discovery - Home Assistant](https://www.home-assistant.io/docs/mqtt/discovery/)
