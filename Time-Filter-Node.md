The time filter node is similar to the time switch node but instead of routing messages to different output ports, it forwards or discards messages depending on different conditions.

![Time Filter Node](https://github.com/jensrossbach/node-red-contrib-chronos/blob/master/images/filter.png)

# Configuration
On the configuration page, various settings of the node can be configured.

## General
![General Configuration](images/node_general.png)

### Name
The name is optional and can be used to better distinguish different time filter nodes. If omitted, a default name is displayed on the node instance.

### Configuration
The configuration node to be used must be selected here.

## Conditions
The conditions are evaluated against the time and date an incoming messages arrives. New entries can be added to the list using the button at the bottom. Existing entries can be reordered or deleted. Each entry in the list can be configured as follows:

### Operator
![Operator](images/node_switchfilter_operator.png)

The operator defines the type of operands which are used to evaluate the condition. The provided possibilities are described in more detail in the following table.

| Selection | Description |
|-----------|-------------|
|before|This operator checks if the message ingress time is before the specified time.|
|after|This operator checks if the message ingress time is at or after the specified time.|
|between|This operator checks if the message ingress time is at or between the two specified times.|
|outside|This operator checks if the message ingress time is before the first or after the second specified time.|
|week days|This operator checks if the message ingress date is at one of the selected week days.|
|months|This operator checks if the message ingress date is at one of the selected months.|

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
If the option _All conditions must match_ is selected, all conditions must evaluate to `true` in order to forward the message (logical AND combination). Otherwise only a single condition must match (logical OR combination).

If the option _Annotate only, do not filter_ is selected, incoming messages are forwarded in any case and the evaluation result of each condition is stored as an array of boolean values in property `msg.evaluation`. If the message already contains a property with this name, it is renamed to `msg._evaluation`. In annotation only mode, the option _All conditions must match_ is ignored.

The annotaton only mode is useful in case that the built-in expression possibilities (logical OR and logical AND combination of all conditions) are not sufficient. In this case, a function node can be connected downstream in order to form more complex expressions with the evaluation results of the configured conditions and filter accordingly.

![Annotation Only Mode](images/node_filter_annotation.png)


# Input
Incoming messages are either forwarded to the output port or discarded.

# Outputs
If the logical expression consisting of the configured conditions evaluates to `true`, the incoming message is forwarded. Otherwise it is discarded.
