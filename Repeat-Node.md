The repeat node forwards an incoming message upon reception and then periodically sends out this messages according to the configured interval. The repetition ends when a new message is received and optionally at a specific time.

![Repeat Node](https://github.com/jensrossbach/node-red-contrib-chronos/blob/master/images/repeat.png)

# Configuration
On the configuration page, various settings of the node can be configured.

## General
![General Configuration](images/node_general.png)

### Name
The name is optional and can be used to better distinguish different repeat nodes. If omitted, the configured interval is displayed on the node instance.

### Configuration
The configuration node to be used must be selected here.

## Repetition
![Repetition](images/node_repeat_repetition.png)

### Interval
The interval for message sending repetition which can be expressed in seconds, minutes or hours.

### Until
The condition when periodic message sending should stop. A subsequently received message always stops the repetition of the previous message. If _next message_ is selected, this is the only stop condition. Otherwise a specific time can be configured as additional ending condition according to description in chapter [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input).

![Until Specific Time](images/node_repeat_until.png)

### Offset
If a specific ending time is selected, an offset can be specified which will be added to or substracted from that time. The offset must be entered in minutes and can be in the range of -300 to +300. If the checkbox on the right side is selected, the offset will be randomized between 0 and the specified value.

## Options
If the option _Preserve control properties in messages_ is selected, control properties as described in chapter [Input](#input) below are not deleted from forwarded input messages and hence still be present in the messages when they are sent to the output port.

# Input
The input message is forwarded as is but can also control the repetition behavior of the node. For this purpose, the following so called control properties can be added to a message:

| Property     | Type   | Description                                                                                                       |
|--------------|--------|-------------------------------------------------------------------------------------------------------------------|
|`msg.stop`    | Any    | If present, message sending repetition is immediately stopped. The message containing this property is discarded. |
|`msg.interval`| Object | Overrides the interval for message sending repetition.                                                            |
|`msg.until`   | Object | Overrides the condition when message sending repetition should end.                                               |

If a property called `interval` is present in the input message, the interval for repetition is overridden. The property must have the following content:

| Property           | Type   | Description                                                                              |
|--------------------|--------|------------------------------------------------------------------------------------------|
|`msg.internal.value`| Number | The duration of the interval.                                                            |
|`msg.internal.unit` | String | The unit for the interval duration, which can be one of "seconds", "minutes" or "hours". |

If a property called `until` is present in the input message, the condition when message sending repetition should end is overridden. The property may be `null`, in this case the repetition ends only upon reception of the next message. Otherwise the property must have the following content:

| Property | Type | Description |
|----------|------|-------------|
| `msg.until.type` | String | The type of the ending time, which can be one of "time", "sun", "moon" or "custom", see also [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input). |
| `msg.until.value` | String, Number | The ending time, whose content is depending on the type of the ending time, see also [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input). In case of type "time", the value may also be provided as number of milliseconds elapsed since midnight. |
| `msg.until.offset`| Number | The offset to the ending time in minutes, must be between -300 und +300. |
| `msg.until.random`| Boolean | If `true`, the offset will be randomized between 0 and the given offset value. |

### Examples
The following examples are JSON representations of the complete input message.

```javascript
// explicitly stops repeating the previously received message
{
    "stop": true
}
```

```javascript
// repeats this message every 5 minutes (independent from configuration)
{
    "topic":   "my/holy/message",
    "payload": 42,
    "interval":
    {
        "value": 5,
        "unit":  "minutes"
    }
}
```

```javascript
// repeats this message according to configured interval until sunset minus 15 minutes (randomized)
{
    "payload": "My repeating message",
    "until":
    {
        "type":   "sun",
        "value":  "sunset",
        "offset": -15,
        "random": true
    }
}
```

```javascript
// repeats this message every 2 seconds until next message is received (independent from configured ending time)
{
    "payload": true,
    "interval":
    {
        "value": 2,
        "unit":  "seconds"
    },
    "until": null
}
```

# Outputs
Messages are sent to the output upon reception and periodically until the next message or a message with the property `stop` has been received. If configured, message sending repetition also ends when the ending time has been reached.
