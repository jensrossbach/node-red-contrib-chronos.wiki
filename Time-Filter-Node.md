The time filter node is similar to the time switch node but instead of routing messages to different output ports, it forwards or discards messages depending on different conditions.

![Time Filter Node](https://github.com/jensrossbach/node-red-contrib-chronos/blob/main/images/filter.png)

# Configuration
On the configuration page, various settings of the node can be configured.

## General
![General Configuration](images/node_general.png)

### Name
The name is optional and can be used to better distinguish different time filter nodes. If omitted, a default name is displayed on the node instance.

### Configuration
The configuration node to be used must be selected here.

### Reference
This specifies the time reference for the [base time](#base-time) (see below). If set to _absolute time_, the node is in moment mode and all conditions are compared with the absolute base time. Otherwise, the node is in duration mode and all conditions are compared with the time span between reference time and base time (which is referred to as base duration).

![Base Time](images/node_switchfilter_reference.png)

The reference time has to be specified as described in section [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#ui-configuration). Additionally to what is described there, time filter node supports to enter a time at a specific date if _time of day_ is selected. This can be specified either in region-specific or in ISO 8601 format (see section [Time Input → External Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#external-input) for examples). For time-only values the date of the current day is applied.

Furthermore, the following possibilities are given:

| Selection | Description |
|-----------|-------------|
|env variable|Reference time is taken from an environment variable.|
|global.|Reference time is taken from a global context variable.|
|flow.|Reference time is taken from a flow context variable.|
|msg.|Reference time is taken from a message property.|

The format for the environment/context variables or message properties containing the reference time must be according to the basic format as described in section [Time Input → External Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#external-input). For time-only values the date of the current day is applied.

### Base Time
The base time specifies the absolute time or - if a reference time is specified - the end of a time span (base duration) that is compared with the operands of the conditions. Different sources for the base time can be selected via the popup menu.

![Base Time](images/node_switchfilter_basetime.png)

The following table explains the selection possibilities:

| Selection | Description |
|-----------|-------------|
|message&nbsp;ingress|Base time is the ingress time of the input message.|
|global.|Base time is taken from a global context variable.|
|flow.|Base time is taken from a flow context variable.|
|msg.|Base time is taken from a message property.|

The format for the context variables or message properties containing the base time must be according to the basic format as described in section [Time Input → External Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#external-input). For time-only values the date of the current day is applied.

## Evaluation
Specifies the evaluation method for forwarding messages based on the results of the [conditions](#conditions).

![Evaluation](images/node_filter_evaluation.png)

The following table describes the possible evaluation methods:

| Selection | Description |
|-----------|-------------|
|logical&nbsp;OR|The message is forwarded if at least one of the conditions evaluates to `true`.|
|logical&nbsp;AND|The message is forwarded only if all conditions evaluate to `true`.|
|annotation|The message is annotated and always forwarded. Evaluation of the condition results must be performed outside of the node.|
|expression|The message is forwarded if the specified JSONata expression evaluates to `true`.|

### Annotation Mode
If _annotation_ is selected, incoming messages are forwarded in any case and the evaluation result of each condition is stored as an array of boolean values in property `msg.evaluation`. If the message already contains a property with this name, it is renamed to `msg._evaluation`.

The annotaton mode is useful in case that the evaluation of the condition results should be performed outside of the filter node. In this case, a function node can be connected downstream in order to handle the results of the configured conditions.

![Annotation Mode](images/node_filter_annotation.png)

### JSONata Expression

If _expression_ is selected, a JSONata expression can be specified in order to perform enhanced evaluation of the condition results. The JSONata expression must result in a boolean value, otherwise an error is emitted. If the expression evaluates to `true`, the message is forwarded, in case of `false`, it is discarded.

![JSONata Expression](images/node_filter_jsonata_expression.png)

In the JSONata expression, the results of the conditions can be accessed through the variable `$condition` which is an array of boolean values. Additionally all properties from the input message can be queried for including them in the evaluation.

The purpose of the JSONata expression is solely to evaluate the filter result, it can **not** be used to change properties of the input message.

#### Examples

```python
($condition[0] or $condition[1]) and $condition[2]

($condition[0] and $not($condition[1])) or $condition[2]

$condition[3] and (topic = "lights")
```

## Conditions
The conditions are evaluated against the configured base time or duration. New entries can be added to the list using the button at the bottom. Existing entries can be reordered or deleted. Each entry in the list is assigned to a dedicated output port indicated by the number on the right side.

### Moment Mode
The following sections explain the possible conditions in moment mode.

#### Operator
![Operator](images/node_switchfilter_operator_moment.png)

The operator defines the type of operands which are used to evaluate the condition. The provided possibilities are described in more detail in the following table.

| Selection | Description |
|-----------|-------------|
|&equals;|This operator checks if the base time is equal to the specified time.|
|&ne;|This operator checks if the base time is not equal to the specified time.|
|before|This operator checks if the base time is earlier than the specified time.|
|until|This operator checks if the base time is earlier than or equal to the specified time.|
|since|This operator checks if the base time is equal to or later than the specified time.|
|after|This operator checks if the base time is later than the specified time.|
|between|This operator checks if the base time is equal to or later than the first and earlier than or equal to the second specified time.|
|outside|This operator checks if the base time is earlier than the first or later than the second specified time.|
|days|This operator checks if the base time matches special days of a month.|
|week&nbsp;days|This operator checks if the base time matches one of the selected week days.|
|months|This operator checks if the base time matches one of the selected months.|

#### Operands
![Time Operands](images/node_switchfilter_operands_time.png)

For operators _&equals;_, _&ne;_, _before_, _until_, _since_ and _after_ a single comparison time and for operators _between_ and _outside_ two comparison times have to be specified as described in section [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#ui-configuration). Additionally to what is described there, time filter node supports to enter a time at a specific date if _time of day_ is selected. This can be specified either in region-specific or in ISO 8601 format (see section [Time Input → External Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#external-input) for examples). For time-only values the date of the base time is applied.

When selecting _env variable_, _global_, _flow_ or _msg_, the time is retrieved from the specified environment variable, context variable or property of the input message. The time can be provided in the basic or extended format as described in section [Time Input → External Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#external-input). For time-only values the date of the base time is applied.

When clicking on the expand/collapse arrow on the right side of some of the operands, an additional row appears. Here, an (optionally randomized) offset and the precision for the comparison corresponding to the operand can be configured.

![Time Offset](images/node_switchfilter_operands_time_expanded.png)

The offset must be entered in the range of -300 to +300 minutes and will be added to or subtracted from the operand time. If a randomization span between 1 and 300 minutes is specified in the second numeric field, the offset will be randomized within that time span whereat the specified offset denotes the center of the randomization span. The precision specifies the least significant part of the operand's date and time that will be considered at most for the comparison. E.g., when selecting _millisecond_ (the default), all parts from year up to millisecond will be considered. Selecting for instance _hour_ will only consider the year, the month, the day and the hour, but not the minute, the second and the millisecond.

If the second time is equal to or before the first time and both times have no explicitly provided date (and hence, the date of the base time is applied), one day is added to the second time, forming a range of a maximum of 24 hours from the first to the second time. If the first and the second time have different dates and the second time is before the first time, the two times are flipped to form a valid range.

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

### Duration Mode
The following sections explain the possible conditions in duration mode.

#### Operator
![Operator](images/node_switchfilter_operator_duration.png)

The operator defines the type of operands which are used to evaluate the condition. The provided possibilities are described in more detail in the following table.

| Selection | Description |
|-----------|-------------|
|&equals;|This operator checks if the base duration is equal to the specified duration.|
|&ne;|This operator checks if the base duration is not equal to the specified duration.|
|&lt;|This operator checks if the base duration is earlier than the specified duration.|
|&le;|This operator checks if the base duration is earlier than or equal to the specified duration.|
|&ge;|This operator checks if the base duration is equal to or greater than the specified duration.|
|&gt;|This operator checks if the base duration is greater than the specified duration.|
|between|This operator checks if the base duration is equal to or greater than the first and earlier than or equal to the second specified duration.|
|outside|This operator checks if the base duration is earlier than the first or greater than the second specified duration.|
|otherwise|This operator evaluates to true if all other conditions do not match.|

> [!IMPORTANT]
> Operator _otherwise_ is only allowed once per node instance and must not be the only condition.

#### Operands
![Time Operands](images/node_switchfilter_operands_duration.png)

For operators _&equals;_, _&ne;_, _&lt;_, _&le;_, _&ge;_ and _&gt;_ a single comparison duration and for operators _between_ and _outside_ two comparison durations have to be specified.

When selecting _number_, the duration can be specified as a number and the unit of the duration can be selected from the dropdown box on the right side. If _string_ is selected, the duration can be specified in the form `d.hh:mm:ss.SSS` or in ISO-8601 format (see also duration format in section [Time Input → External Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#external-input)).

When selecting _env variable_, _global_, _flow_ or _msg_, the duration is retrieved from the specified environment variable, context variable or property of the input message. The duration can be provided in the duration format as described in section [Time Input → External Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#external-input).

### Source
The source operators are mostly the same for moment and duration mode and only differ slightly (the differences are described below).

![Source](images/node_switchfilter_source.png)

The source group specifies the data source for the condition. The provided possibilities are described in more detail in the following table.

| Selection | Description |
|-----------|-------------|
|expression|The condition result is taken from the provided JSONata expression.|
|context|The condition is loaded from an enviroment or a context variable.|

When selecting _expression_ in the source group of the dropdown menu, a JSONata expression must be specified which must result in a boolean value. All properties from the input message can be accessed and the base time is available through the variable `$baseTime`. In duration mode, the reference time can be accessed through the variable `$refTime` and the base duration can be accessed through the variable `$baseDuration`. Additionally there are some common expression variables and function extensions provided, see [JSONata Expressions](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/JSONata-Expressions) for details.

When selecting _context_ in the source group of the dropdown menu, an environment variable or a global or flow context variable can be specified from which the condition as a whole will be loaded at runtime. This allows dynamic configuration of one or more conditions and is useful when using the node in a sub flow or if the data for the conditions should be retrieved from a runtime source like e.g., a Node-RED dashboard UI. In contrast to the functionality described in operands sections above to retrieve single times/durations from environment or context variables, here you can specify whole conditions.

#### Moment Mode

For moment mode, dynamic configuration includes the operators, the times, possibly with offsets if applicable as well as _days_, _week days_ and _months_ operators. The content of the variables is loaded on message ingress and must be an object with the following properties:

| Property | Type | Description |
| -------- | ---- | ----------- |
| `operator` | String | The operator for comparison, which can be one of "equal", "notEqual", "before", "until", "since", "after", "between", "outside", "days", "weekdays" or "months". |
| `operands` | Object, Array | The operand(s) for comparison, see below for content. |

If `operator` is:
- "equal", "notEqual", "before", "until", "since" or "after", `operands` must be an object.
- "between" or "outside", `operands` must be an array containing two objects corresponding to the first and second operand.

Above mentioned objects must follow the structured input format as described in section [Time Input → External Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#external-input). Additionally, the operand object may contain the property `precision`. The property must be a string and can be one of "millisecond", "second", "minute", "hour", "day", "month" or "year".

If `operator` is "days", `operands` must be an object containing the following properties:

| Property | Type | Description |
| -------- | ---- | ----------- |
| `type` | String | The operand type, which can be one of "first", "second", "third", "fourth", "fifth", "last", "even" or "specific". |
| `day` | String, Number | Depending on the operand type the name of a day ("monday", "tuesday", ..., "sunday", "day", "workday" or "weekend") or the day of the month as number. This property is not applicable for type "even". |
| `month` | String | The name of the month ("january", "february", ...). This property is only applicable for type "specific" and optional. When omitted, condition matches for any month. |
| `exclude` | Boolean | When set to `true`, the result of the condition will be negated. |

If `operator` is "weekdays", `operands` must be an object. It may contain boolean properties with names of days of the week. If `true`, the condition is fullfilled for base times on that day or not fulfilled if the property is `false` or not present.

If `operator` is "months", `operands` must be an object. It may contain boolean properties with names of months of the year. If `true`, the condition is fullfilled for base times in that month or not fulfilled if the property is `false` or not present.

#### Duration Mode

For duration mode, dynamic configuration includes the operators and durations. The content of the variables is loaded on message ingress and must be an object with the following properties:

| Property | Type | Description |
| -------- | ---- | ----------- |
| `operator` | String | The operator for comparison, which can be one of "equal", "notEqual", "less", "lessOrEqual", "greaterOrEqual", "greater", "between" or "outside". |
| `operands` | Number, String, Array | The operand(s) for comparison, see below for content. |

If `operator` is:
- "equal", "notEqual", "less", "lessOrEqual", "greaterOrEqual" or "greater", `operands` must be a number or a string.
- "between" or "outside", `operands` must be an array containing two elements being either a number or a string.

The operand values must be provided in the duration format as described in section [Time Input → External Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#external-input).

#### Examples
The following examples are JSON representations of context variables as they can be loaded by the time filter node.

##### Moment Mode
Condition evaluates to true if base time is before sunrise:
```javascript
{
    "operator": "before",
    "operands":
    {
        "type":   "sun",
        "value":  "sunrise",
        "offset": 0,
        "random": 0
    }
}
```

Condition evaluates to true if base time is between sunset minus 15 minutes (randomized across 30 minutes) and 22:30:
```javascript
{
    "operator": "between",
    "operands":
    [
        {
            "type":      "sun",
            "value":     "sunset",
            "offset":    -15,
            "random":    30,
            "precision": "minute"
        },
        {
            "type":      "time",
            "value":     "22:30",
            "offset":    0,
            "random":    0,
            "precision": "minute"
        }
    ]
}
```

Condition evaluates to true if base time is on the last working day of the month:
```javascript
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

Condition evaluates to true if base time is not on the 12th of October:
```javascript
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

Condition evaluates to true if base time is on a weekend:
```javascript
{
    "operator": "weekdays",
    "operands":
    {
        "saturday": true,
        "sunday":   true
    }
}
```

Condition evaluates to true if base time is between october and march:
```javascript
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

##### Duration Mode
Condition evaluates to true if base duration is greater than 3 hours:
```javascript
{
    "operator": "greater",
    "operands": 10800000
}
```

Condition evaluates to true if base duration is between 10 minutes and 5 days:
```javascript
{
    "operator": "between",
    "operands":
    [
        600000,
        432000000
    ]
}
```

Condition evaluates to true if base duration is less than 2 hours, 15 minutes and 30 seconds:
```javascript
{
    "operator": "less",
    "operands": "02:15:30"
}
```

Condition evaluates to true if base duration is equal to 1 year, 5 months, 3 days and 10 hours:
```javascript
{
    "operator": "equal",
    "operands": "P1Y5M3DT10H"
}
```

# Input
Incoming messages are either forwarded to the output port or discarded.

# Outputs
If one or multiple conditions match the configured base time according to the specified evaluation method, the message is sent out. Otherwise it is discarded.
