The time switch node is similar to the Node-RED switch node, but this node routes incoming messages to output ports based on specific times. These times are derived either from incoming message's ingress time, a timestamp from a message property, a timestamp from a global variable or a timestamp from a flow variable.

![Time Switch Node](https://github.com/jensrossbach/node-red-contrib-chronos/blob/master/images/switch.png)

# Configuration
On the configuration page, various settings of the node can be configured.

## General
![General Configuration](images/node_switchfilter_general.png)

### Name
The name is optional and can be used to better distinguish different time switch nodes. If omitted, a default name is displayed on the node instance.

### Configuration
The configuration node to be used must be selected here.

### Base Time
The base time specifies the time that is compared with the operands of the conditions. Different sources for the base time can be selected via the popup menu:

![Base Time](images/node_switchfilter_basetime.png)

The following tables explains the selection possibilities:

| Selection | Description |
|:---------:|-------------|
|![Message Ingress](images/node_switchfilter_basetime_msgingress.png)|Base time is the ingress time of the input message.|
|![Global Variable](images/node_global_variable.png)|Base time is a timestamp from a global variable as number of milliseconds elapsed since the UNIX epoch.|
|![Flow Variable](images/node_flow_variable.png)|Base time is a timestamp from a flow variable as number of milliseconds elapsed since the UNIX epoch.|
|![Message Property](images/node_msg_property.png)|Base time is a timestamp from a message property as number of milliseconds elapsed since the UNIX epoch.|

## Conditions
The conditions are evaluated against the configured base time. New entries can be added to the list using the button at the bottom. Existing entries can be reordered or deleted. Each entry in the list is assigned to a dedicated output port indicated by the number on the right side and can be configured as follows:

### Operator
![Operator](images/node_switchfilter_operator.png)

The operator defines the type of operands which are used to evaluate the condition. The provided possibilities are described in more detail in the following table.

| Selection | Description |
|-----------|-------------|
|before|This operator checks if the base time is earlier than the specified time.|
|after|This operator checks if the base time is equal to or later than the specified time.|
|between|This operator checks if the base time is equal to or later than the first and earlier than the second specified time.|
|outside|This operator checks if the base time is earlier than the first or later than the second specified time.|
|week days|This operator checks if the base time matches one of the selected week days.|
|months|This operator checks if the base time matches one of the selected months.|
|otherwise|This operator evaluates to true if all other conditions do not match.|

**Note:** Operator _otherwise_ is only allowed once per node instance and must not be the only condition.

### Operands
For operators _before_ and _after_ a single comparison time and for operators _between_ and _outside_ two comparison times have to be specified as described in chapter [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input). If the second time is equal to or before the first time, one day is added to the second time, so that you can specify a maximum range of 24 hours.

![Time Operands](images/node_switchfilter_operands_time.png)

When clicking on the double down arrow on the right side, an additional row appears, where an offset and optional randomization corresponding to the operand can be configured.

![Time Offset](images/node_switchfilter_operands_time_offset.png)

The offset will be added to or substracted from the operand time and must be entered in minutes in the range of -5h to +5h. If _Randomized_ is selected, the offset will be randomized between 0 and the specified value.

For operator _week days_ each day of a week can be selected or cleared.

![Week Days](images/node_switchfilter_operands_week_days.png)

For operator _months_ each month of a year can be selected or cleared.

![Months](images/node_switchfilter_operands_months.png)

## Options
If the option _Stop on first match_ is selected, evaluation of conditions is stopped on the first match, i.e. message are never routed to more than one output port.

# Input
Incoming messages are routed to none, one or multiple of the configured output ports. If the message is delivered to more than one port, it will be cloned at each but the first port.

# Outputs
Each output port is dedicated to a specific condition which is evaluated against the configured base time. If the condition evaluates to `true`, the message is forwarded to the corresponding output port.
