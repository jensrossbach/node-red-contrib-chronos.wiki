The time filter node is similar to the time switch node but instead of routing messages to different output ports, it forwards or discards messages depending on different conditions.

![Time Filter Node](https://github.com/jensrossbach/node-red-contrib-chronos/blob/main/images/filter.png)

# Configuration
On the configuration page, various settings of the node can be configured.

## General
![General Configuration](images/node_switchfilter_general.png)

### Name
The name is optional and can be used to better distinguish different time filter nodes. If omitted, a default name is displayed on the node instance.

### Configuration
The configuration node to be used must be selected here.

### Base Time
The base time specifies the time that is compared with the operands of the conditions. Different sources for the base time can be selected via the popup menu:

![Base Time](images/node_switchfilter_basetime.png)

The following tables explains the selection possibilities:

| Selection | Description |
|-----------|-------------|
|message&nbsp;ingress|Base time is the ingress time of the input message.|
|global.|Base time is taken from a global context variable.|
|flow.|Base time is taken from a flow context variable.|
|msg.|Base time is taken from a message property.|

The format for the context variables or message properties containing the base time must be like described below:

| Type | Range | Description |
|------|-------|-------------|
|Number|0&nbsp;&le;&nbsp;_n_&nbsp;&lt;&nbsp;86.400.000|Number of milliseconds elapsed since midnight.|
|Number|_n_&nbsp;&ge;&nbsp;86.400.000|Number of milliseconds elapsed since the UNIX epoch.|
|String|n/a|Either a stand-alone time in 12 or 24 hour format, a region-specific date and time or an ISO 8601 date and time.|

If no date is specified explicitly (i.e., either a number of milliseconds since midnight or a string containing a stand-alone time only), the date of the current day is used.

#### Examples
Example base times from the input message for the 7th of April 2024 at 15:20 (UTC):
```javascript
{
    "unixEpoch":     1712503200000         // timestamp as milliseconds since the UNIX epoch (UTC-only)
    "sinceMidnight": 55200000              // timestamp as milliseconds since midnight (time-only)
    "time12":        "3:20 pm"             // string containing time only in 12 hour format
    "time24":        "15:20"               // string containing time only in 24 hour format
    "regionalDE":    "07.04.2024 15:20"    // string containing region-specific date and time (Germany)
    "regionalUS":    "04/07/2024 3:20 pm"  // string containing region-specific date and time (US)
    "iso8601":       "2024-04-07 15:20"    // string containing ISO 8601 format (space-separated)
    "iso8601T":      "2024-04-07T15:20"    // string containing ISO 8601 format ('T'-separated)
}
```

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
The conditions are evaluated against the configured base time. New entries can be added to the list using the button at the bottom. Existing entries can be reordered or deleted. Each entry in the list can be configured as follows:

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

### Operands
For operators _before_ and _after_ a single comparison time and for operators _between_ and _outside_ two comparison times have to be specified as described in chapter [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input). Additionally to what is described there, time filter node supports to enter a time at a specific date if _time of day_ is selected. This can be specified either in region-specific or in ISO 8601 format (see above for examples).

If the second time is equal to or before the first time and both times have no explicitly provided date (and hence, the date of the base time is applied), one day is added to the second time, forming a range of a maximum of 24 hours from the first to the second time. If the first and the second time have different dates and the second time is before the first time, the two times are flipped to form a valid range.

![Time Operands](images/node_switchfilter_operands_time.png)

When selecting _env variable_, _global_, _flow_ or _msg_, the time is retrieved from the specified environment variable, context variable or property of the input message. The time can be provided in the same way as for the base time, see above for more information and examples. Additionally, it is possible to provide a sun time, a moon time or a custom sun time via a string, optionally in combination with a date. The date can be specified in either regional or ISO 8601 format. Predefined sun and moon times have to be specified with their override name (see chapter [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input)), custom sun times have to be prefixed with `custom:` followed by a configured custom sun time rise or set name.

#### Examples
Example sun/moon times from the input message:
```javascript
{
    "sun":             "sunrise"                         // sun time without date (-> date of base time is used)
    "sunWithDate":     "13.04.2024 sunset"               // sun time with date
    "moon":            "rise"                            // moon time without date (-> date of base time is used)
    "moonWithDate":    "04/13/2024 set"                  // moon time with date
    "custom":          "custom:blueHourDawn"             // custom sun time without date (-> date of base time is used)
    "customWithDate":  "2024-04-13 custom:blueHourDusk"  // custom sun time with date
}
```

When clicking on the expand/collapse arrow on the right side, an additional row appears, where an offset and optional randomization corresponding to the operand can be configured.

![Time Offset](images/node_switchfilter_operands_time_expanded.png)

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
|context|The condition is loaded from an enviroment or a context variable.|

When selecting _expression_ in the source group of the dropdown menu, a JSONata expression must be specified which must result in a boolean value. All properties from the input message can be accessed and the base time is available through the variable `$baseTime`. Additionally there are some function extensions provided, see [JSONata Expressions](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/JSONata-Expressions) for details.

When selecting _context_ in the source group of the dropdown menu, an environment variable or a global or flow context variable can be specified from which the condition as a whole will be loaded at runtime. This allows dynamic configuration of one or more conditions and is useful when using the node in a sub flow or if the data for the conditions should be retrieved from a runtime source like e.g., a Node-RED dashboard UI. In contrast to the functionality described in chapter [Operands](#operands) above to retrieve single times from environment or context variables, here you can specify whole conditions including offsets for time-based operators as well as _days_, _week days_ and _months_ operators in such variables. The content of the variables is loaded on message ingress and must be an object with the following properties:

| Property | Type | Description |
| -------- | ---- | ----------- |
| `operator` | String | The operator for comparison, which can be one of "before", "after", "between", "outside", "days", "weekdays" or "months". |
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

#### Examples
The following examples are JSON representations of context variables as they can be loaded by the time filter node.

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
// condition evaluates to true if base time is between sunset minus 15 minutes (randomized) and 22:30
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

# Input
Incoming messages are either forwarded to the output port or discarded.

# Outputs
If one or multiple conditions match the configured base time according to the specified evaluation method, the message is sent out. Otherwise it is discarded.
