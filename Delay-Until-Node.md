The delay until node is similar to the Node-RED delay node but instead of delaying messages for a certain time span, it queues incoming messages until a specific point in time is reached. The time can be either manually entered or based on sun or moon position. Upon reaching the target time, all messages in the queue are forwarded to the output port of the node.

![Delay Until Node](https://github.com/jensrossbach/node-red-contrib-chronos/blob/master/images/delay.png)

# Configuration
On the configuration page, various settings of the node can be configured.

## General
![General Configuration](images/node_general.png)

### Name
The name is optional and can be used to better distinguish different delay until nodes. If omitted, the target time (or sun/moon position) and the offset (if not equal to 0) are display on the node instance. If offset randomization is configured, the offset is prefixed by "~".

### Configuration
The configuration node to be used must be selected here.

## Target Time
![General Configuration](images/node_delay_target_time.png)

### When
The time when the message buffer shall be flushed and all queued messages shall be forwarded to the output port can be specified as described in chapter [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input).

### Offset
An offset can be specified which will be added to or substracted from the target time. The offset must be entered in minutes and can be in the range of -5h to +5h. If the checkbox on the right side is selected, the offset will be randomized between 0 and the specified value.

# Input
Incoming input messages are passed through delayed but can also be used to control the queueing behavior of the node. For this purpose, the following properties (of any type and value) must be added:

| Property    | Type | Description                                         |
|-------------|------|-----------------------------------------------------|
|`msg.drop`   | Any  |Drops all queued messages if present.                |
|`msg.flush`  | Any  |Sends out all queued messages immediately if present.|
|`msg.enqueue`| Any  |Enqueues control message.                            |

The control properties `drop` and `flush` are mutually exclusive but can both be combined with property `enqueue` if needed. The latter only has a meaning when being paired with one of the other two. By default, a message containing either `drop` or `flush` is treated a control message and thereby discarded and not enqueued. But sometimes it is required that a normal message which shall pass through the node, must control the queueing at the same time. This can be achieved by adding property `enqueue`, which changes the default behavior and the control message is treated like any other message, i.e. it will be enqueued and forwarded at the target time. Additionally, the control properties will be deleted from the message. As all previous messages in the queue are either dropped or sent out, the control message will then be the first new message in the queue.

Calculation of the target time (from sun/moon position and offset randomization) only happens upon reception of the first incoming message when the queue is empty. All subsequently enqueued messages do not alter the target time anymore.

### Examples

```javascript
// drops all queued messages including this one
{
    "drop": true
}
```

```javascript
// sends out all queued messages immediately and enqueues this one
{
    "topic":   "my/holy/message",
    "payload": 42,
    "flush":   true,
    "enqueue": true
}
```

# Outputs
The output port forwards the queued messages either when the target time has been reached or if a message with property `flush` was received.
