The scheduler node can send messages or set global or flow variables at specific times which are either manually entered or based on sun or moon position. Multiple events can be planned and each can have a different trigger time and produce a different kind of output.

![Scheduler Node](https://github.com/jensrossbach/node-red-contrib-chronos/blob/master/images/scheduler.png)

# Configuration
On the configuration page, various settings of the node can be configured.

## General
![General Configuration](images/node_general.png)

### Name
The name is optional and can be used to better distinguish different scheduler nodes. If omitted, a default name is displayed on the node instance.

### Configuration
The configuration node to be used must be selected here.

## Schedule
The schedule contains the list of scheduled events that will be triggered at the configured times. New entries can be added to the list using the button at the bottom. Existing entries can be reordered or deleted. Each entry in the list can be configured as follows:

### Trigger
The first row defines the trigger for the event.

![Event Trigger](images/node_scheduler_trigger.png)

The time can be specified as described in chapter [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input). On the right to the time input is a numeric field where an offset can be specified which will be added to or substracted from the event time. The offset must be entered in minutes and can be in the range of -5h to +5h. If the checkbox on the right side is selected, the offset will be randomized between 0 and the specified value.

### Output
The next two rows define the output of the event. The scheduler node supports sending messages on its output port as well as setting variables as a result of triggering events.

![Output](images/node_scheduler_output.png)

Different kind of outputs are supported, depending on the selection when clicking on the button on the left side:

![Output Type Selection](images/node_scheduler_output_selection.png)

The provided possibilities are described in more detail in the following table.

| Selection | Description |
|:---------:|-------------|
|![Global Variable](images/node_global_variable.png)|This output type sets a global variable. The name of the variable has to be entered in the text field on the right to the selection button.|
|![Flow Variable](images/node_flow_variable.png)|This output type sets a flow variable. The name of the variable has to be entered in the text field on the right to the selection button.|
|![Message Property](images/node_msg_property.png)|This output type sends a message with a single property. The name of the property has to be entered in the text field on the right to the selection button.|
|![Full Message](images/node_scheduler_output_fullmsg.png)|This output type sends a message which is completely customizable.|

For global and flow variables as well as message properties, the content is specified on the third row and can be of various types (the types are not described in more detail as they are provided by Node-RED and should be well known):

![Output Value Type Selection](images/node_scheduler_output_value_selection.png)

For full messages, the message structure must be described in the third row as JSON expression.

![Full Message Output Value](images/node_scheduler_output_fullmsg_json.png)

## Options

If the option _Dedicated output ports for schedule events_ is selected, the node will potentially have multiple output ports instead of a single one.

![Multiple Output Ports](images/node_scheduler_multi_port.png)

In this case, for each schedule event producing an output message, a dedicated output port is created and the event's output message is sent out via the corresponding output port.

# Input
The scheduler node can be controlled via specifically formed input messages. In this way it is possible to either disable or re-enable the schedule or parts of it.

| Property | Type | Description |
|----------|------|-------------|
|`msg.payload`|Boolean|Enable entire schedule if `true` and disable otherwise.|
|`msg.payload`|Array|Each element of the array must be a boolean value and corresponds to the event in the schedule at the same index. If the value is `true`, the matching event is enabled, otherwise it is disabled.|

### Examples

```javascript
{
    "payload": false  // disable entire schedule
}
```

```javascript
{
    "payload":
    [
        true,   // enable first event
        false,  // disable second event
        false,  // disable third event
        true    // enable fourth event
    ]
}
```

# Outputs
Scheduled messages, i.e. for events which have set its output type to message property or full message, are sent to the output port(s) of this node. The structure and content of the messages can be defined through the [configuration](#output).
