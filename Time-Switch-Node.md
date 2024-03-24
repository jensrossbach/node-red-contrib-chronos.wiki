The time switch node is similar to the Node-RED switch node, but this node routes incoming messages to output ports based on specific times. These times are derived either from incoming message's ingress time, a timestamp from a message property, a timestamp from a global variable or a timestamp from a flow variable.

![Time Switch Node](https://github.com/jensrossbach/node-red-contrib-chronos/blob/main/images/switch.png)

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
|-----------|-------------|
|message&nbsp;ingress|Base time is the ingress time of the input message.|
|global.|Base time is taken from a global variable and must be a timestamp as number of milliseconds elapsed since the UNIX epoch or a string containing a date and time which must be parsable according to [Moment.js documentation](https://momentjs.com/docs/#/parsing/string/).|
|flow.|Base time is taken from a flow variable and must be a timestamp as number of milliseconds elapsed since the UNIX epoch or a string containing a date and time which must be parsable according to [Moment.js documentation](https://momentjs.com/docs/#/parsing/string/).|
|msg.|Base time is taken from a message property and must be a timestamp as number of milliseconds elapsed since the UNIX epoch or a string containing a date and time which must be parsable according to [Moment.js documentation](https://momentjs.com/docs/#/parsing/string/).|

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
|days|This operator checks if the base time matches special days of a month.|
|week&nbsp;days|This operator checks if the base time matches one of the selected week days.|
|months|This operator checks if the base time matches one of the selected months.|
|otherwise|This operator evaluates to true if all other conditions do not match.|

**Note:** Operator _otherwise_ is only allowed once per node instance and must not be the only condition.

### Operands
For operators _before_ and _after_ a single comparison time and for operators _between_ and _outside_ two comparison times have to be specified as described in chapter [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input). If the second time is equal to or before the first time, one day is added to the second time, so that you can specify a maximum range of 24 hours.

![Time Operands](images/node_switchfilter_operands_time.png)

When clicking on the double down arrow on the right side, an additional row appears, where an offset and optional randomization corresponding to the operand can be configured.

![Time Offset](images/node_switchfilter_operands_time_offset.png)

The offset will be added to or subtracted from the operand time and must be entered in minutes in the range of -300 to +300. If _Randomized_ is selected, the offset will be randomized between 0 and the specified value.

For operator _days_ the type of days can be selected from the dropdown box. The provided possibilities are described in more detail in the following table.

| Selection | Description |
|-----------|-------------|
|first|Matches the first week day, day, workday or weekend day of the month.|
|second|Matches the second week day of the month.|
|third|Matches the third week day of the month.|
|fourth|Matches the fourth week day of the month.|
|fifth|Matches the fifth week day of the month.|
|last|Matches the last week day, day, workday or weekend day of the month.|
|even days|Matches all even days of the month.|
|specific day|Matches a specific day of a specific month or of every month.|

The conditions can be negated by selecting the _Exclude_ (⊘) checkbox.

For days types _first_, _second_, _third_, _fourth_, _fifth_ and _last_ the related day has to be selected:

![Special Days](images/node_stateswitchfilter_special_days.png)

| Selection | Applicable to | Description |
|-----------|------|-------------|
|MO&nbsp;..&nbsp;SU|all|Matches the selected day of the week.|
|day|first, last|Matches any day.|
|workday|first, last|Matches a day of the workweek (Monday to Friday).|
|weekend&nbsp;day|first, last|Matches a day of the weekend (Saturday and Sunday).|

For days type _specific_ the day of the month has to be entered and the month has to be selected:

![Specific Days](images/node_switchfilter_specific_days.png)

| Selection | Description |
|-----------|-------------|
|JAN&nbsp;..&nbsp;DEC|Matches the selected month.|
|any|Matches any month.|

For operator _week days_ each day of a week can be selected or cleared.

![Week Days](images/node_stateswitchfilter_operands_week_days.png)

For operator _months_ each month of a year can be selected or cleared.

![Months](images/node_switchfilter_operands_months.png)

### Source
![Source](images/node_switchfilter_source.png)

The source group specifies the data source for the condition. The provided possibilities are described in more detail in the following table.

| Selection | Description |
|-----------|-------------|
|expression|The condition result is taken from the provided JSONata expression.|
|context|The condition is loaded from a global or flow context variable.|

When selecting _expression_ in the source group of the dropdown menu, a JSONata expression must be specified which must result in a boolean value. All properties from the input message can be accessed and the base time is available through the variable `$baseTime`. Additionally there are some function extensions provided, see [JSONata Expressions](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/JSONata-Expressions) for details.

When selecting _context_ in the source group of the dropdown menu, an environment variable or a global or flow context variable can be specified from which the condition will be loaded at runtime. This allows dynamic configuration of one or more conditions and is useful when using the node in a sub flow or if the data for the conditions should be retrieved from a runtime source like e.g., a Node-RED dashboard UI. The content of the variables is loaded on message ingress and must be an object with the following properties:

| Property | Type | Description |
| -------- | ---- | ----------- |
| `operator` | String | The operator for comparison, which can be one of "before", "after", "between", "outside", "days", "weekdays", "months" or "otherwise". |
| `operands` | Object, Array | The operand(s) for comparison, see below for content. |

If `operator` is:
- "before" or "after", `operands` must be an object.
- "between" or "outside", `operands` must be an array containing two objects corresponding to the first and second operand.

The objects must each include the following properties:

| Property | Type | Description |
| -------- | ---- | ----------- |
| `type` | String | The operand type, which can be one of "time", "sun", "moon" or "custom", see also [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input). |
| `value` | String | The operand value, whose content is depending on the operand type, see also [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input). |
| `offset` | Number | The offset to the operand time in minutes, must be between -300 und +300. |
| `random` | Boolean | If `true`, the offset will be randomized between 0 and the given offset value. |

If `operator` is "days", `operands` must be an object containing the following properties:

| Property | Type | Description |
| -------- | ---- | ----------- |
| `type` | String | The operand type, which can be one of "first", "second", "third", "fourth", "fifth", "last", "even" or "specific". |
| `day` | String, Number | Depending on the operand type the name of a day ("monday", "tuesday", ..., "sunday", "day", "workday" or "weekend") or the day of the month as number. This property is not applicable for type "even". |
| `month` | String | The name of the month ("january", "february", ...). This property is only applicable for type "specific" and optional. When omitted, condition matches for any month. |
| `exclude` | Boolean | When set to `true`, the result of the condition will be negated. |

If `operator` is "weekdays", `operands` must be an object. It may contain boolean properties with names of days of the week. If `true`, the condition is fullfilled for base times on that day or not fulfilled if the property is `false` or not present.

If `operator` is "months", `operands` must be an object. It may contain boolean properties with names of months of the year. If `true`, the condition is fullfilled for base times in that month or not fulfilled if the property is `false` or not present.

If `operator` is "otherwise", `operands` is not required.

#### Examples
The following examples are JSON representations of context variables as they can be loaded by the time switch node.

```javascript
// condition evaluates to true if base time is before sunrise
{
    "operator": "before",
    "operands":
    {
        "type":   "sun",
        "value":  "sunrise",
        "offset": 0,
        "random": false
    }
}
```

```javascript
// condition evaluates to true if base time is between sunset  minus 15 minutes (randomized) and 22:30
{
    "operator": "between",
    "operands":
    [
        {
            "type":   "sun",
            "value":  "sunset",
            "offset": -15,
            "random": true
        },
        {
            "type":   "time",
            "value":  "22:30",
            "offset": 0,
            "random": false
        }
    ]
}
```

```javascript
// condition evaluates to true if base time is on the last working day of the month
{
    "operator": "days",
    "operands":
    {
        "type":    "last",
        "day":     "workday",
        "exclude": false
    }
}
```

```javascript
// condition evaluates to true if base time is not on the 12th of October
{
    "operator": "days",
    "operands":
    {
        "type":    "specific",
        "day":     12,
        "month":   "october",
        "exclude": true
    }
}
```

```javascript
// condition evaluates to true if base time is on a weekend
{
    "operator": "weekdays",
    "operands":
    {
        "saturday": true,
        "sunday":   true
    }
}
```

```javascript
// condition evaluates to true if base time is between october and march
{
    "operator": "months",
    "operands":
    {
        "january":  true,
        "february": true,
        "march":    true,
        "october":  true,
        "november": true,
        "december": true
    }
}
```

## Options
If the option _Stop on first match_ is selected, evaluation of conditions is stopped on the first match, i.e. message are never routed to more than one output port.

# Input
Incoming messages are routed to none, one or multiple of the configured output ports. If the message is delivered to more than one port, it will be cloned at each but the first port.

# Outputs
Each output port is dedicated to a specific condition which is evaluated against the configured base time. If the condition evaluates to `true`, the message is forwarded to the corresponding output port.
