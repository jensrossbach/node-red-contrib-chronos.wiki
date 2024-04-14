The time change node is similar to the Node-RED change node, but all set and change operations are based on date and time values. The node sets message properties, flow variables or global variables to specific times or manipulates and converts timestamps from these input fields. Multiple actions can be configured per node which will be executed in the specified order. It is also possible to chain different actions for the same property or variable.

![Time Change Node](https://github.com/jensrossbach/node-red-contrib-chronos/blob/main/images/change.png)

Time calculation and conversion is locale aware. Please note that the current locale of the Node-RED host is applied, the language selected in the Node-RED editor has no effect on this.

# Configuration
On the configuration page, various settings of the node can be configured.

## General
![General Configuration](images/node_general.png)

### Name
The name is optional and can be used to better distinguish different time filter nodes. If omitted, a default name is displayed on the node instance.

### Configuration
The configuration node to be used must be selected here.

## Change Rules
The change rules are executed one after another. New entries can be added to the list using the button at the bottom. Existing entries can be reordered or deleted. Each entry in the list can be configured as follows:

### Action
![Action](images/node_change_action.png)

The action defines the type of operation to be executed. The provided possibilities are described in more detail in the chapters below.

### Target
![Target](images/node_change_target.png)

The target defines the input value that will be set or changed. This can be either a message property, a flow variable or a global variable.

### Set Action
Sets/overwrites the target value with a date and time value, which can be one of:

![Set Action](images/node_change_set_selection.png)

The provided possibilities are described in more detail in the following table.

| Selection | Description |
|-----------|-------------|
|current&nbsp;time|Sets the target value to the current time.|
|date&nbsp;&amp;&nbsp;time|Sets the target value to a specific date and time. The date has to be entered in the form `YYYY-MM-DD` and the time has to be specified as described in chapter [Time Input](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Home#time-input).|
|expression|Sets the target value to the result of the provided JSONata expression. All properties from the input message can be accessed and the selected target value is available through the variable `$target`. Additionally there are some function extensions provided, see [JSONata Expressions](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/JSONata-Expressions) for details. The expression must result in a time value (i.e., either a number or a string, see below for supported formats).|

### Change Action
Modifies the selected target according to the configured manipulation and conversion rules. The original target value must represent a time value and can be in the following format:

| Type | Range | Description |
|------|-------|-------------|
|Number|_n_&nbsp;&ge;&nbsp;86.400.000|Number of milliseconds elapsed since the UNIX epoch.|
|Number|0&nbsp;&le;&nbsp;_n_&nbsp;&lt;&nbsp;86.400.000|Number of milliseconds elapsed since midnight.|
|String|n/a|Either a stand-alone time in 12 or 24 hour format, a region-specific date and time or an ISO 8601 date and time.|

If no date is specified explicitly (i.e., either a number of milliseconds since midnight or a string containing a stand-alone time only), the date of the current day is applied.

#### Examples
Example target times for the 7th of April 2024 at 15:20 (UTC):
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

The resulting value will be a numerical UTC timestamp represented as number of milliseconds elapsed since the UNIX epoch unless the change action _Convert_ (see below) is configured as last rule for the target.

**Note:** If the target value is a global or flow context variable, intermediate results of rules for the same target will be stored in the variable during rule processing before the final rule applies its result.

The different possibilities for changing the target are described in below chapters.

#### Set
![Set](images/node_change_setpart.png)

Modifies a part of the target timestamp. The part to be changed can be selected in the dropdown box. Days of a week range from 1 to 7 and the interpretation of the first day of the week is depending on the current locale of the Node-RED host (e.g., in Germany, 1 means Monday, in the US, 1 means Sunday).

#### Add / Subtract
![Add/Subtract](images/node_change_addsub.png)

Adds time to or subtracts time from the target timestamp. The amount of time has to entered as number and the unit of time to be added/subtracted can be selected in the dropdown box.

#### Start Of / End Of
![Start of / end of](images/node_change_startendof.png)

Sets the target timestamp to the start or end of a unit of time. The unit of time can be selected in the dropdown box. The start and end of a week is depending on the current locale of the Node-RED host (e.g., in Germany, start is Monday and end is Sunday, in US, start Sunday and end is Saturday).

#### Convert
![Convert](images/node_change_convert.png)

Converts the target timestamp to a string representation in various ways. The provided possibilities are described in more detail in the following table.

| Selection | Description |
| --------- | ----------- |
| predefined&nbsp;format | The format can be selected from the dropdown box, see below. |
| custom&nbsp;format | Any format according to [Moment.js string formats](https://momentjs.com/docs/#/displaying/format) can be specified in the text box on the right. |

When selecting _predefined format_, one of the following formats can be chosen:

| Selection | Description |
| --------- | ----------- |
| regional | Creates a string containing the date and the time in a region-specific format. |
| regional&nbsp;(date&nbsp;only) | Creates a string containing the date in a region-specific format. |
| regional&nbsp;(time&nbsp;only) | Creates a string containing the time in a region-specific format. |
| relative&nbsp;time | Creates a string representing the time relative to the current time, being less precise the farer away it is. |
| calendar | Creates a string containing the absolute time (if not farer away than one week) and the date relative to today (or absolute if farer away than one week). |
| ISO&#8209;8601 | Creates an ISO-8601 string in local time (according to configured time zone). |
| ISO&#8209;8601&nbsp;(UTC) | Creates an ISO-8601 string in UTC time. |

Locale depending formats, the language for names of days, months etc. and the time zone are depending on the current locale of the Node-RED host and the configured time zone.

##### Examples

Regional date/time strings can look like the following

```javascript
"24.03.2024 16:20:57"    // German format
"03/24/2024 4:20:57 PM"  // US format
```

Relative time strings can look like the following:

```javascript
// past
"a few seconds ago"
"a minute ago"
"5 minutes ago"
"an hour ago"
"10 hours ago"
"a day ago"
"6 days ago"
"a month ago"
"3 months ago"
"a year ago"
"8 years ago"

// future
"in a few seconds"
"in a minute"
"in 5 minutes"
"in an hour"
"in 10 hours"
"in a day"
"in 6 days"
"in a month"
"in 3 months"
"in a year"
"in 8 years"
```

Calendar strings can look like the following:

```javascript
"Last Monday at 2:30 AM"  // last week
"Yesterday at 2:30 AM"    // the day before
"Today at 2:30 AM"        // the same day
"Tomorrow at 2:30 AM"     // the next day
"Sunday at 2:30 AM"       // the next week
"7/10/2011"               // far away
```

ISO-8601 strings can look like the following:

```javascript
"2024-03-24T16:20:57.684+01:00"  // local time
"2024-03-24T15:20:57.684Z"       // UTC time
```

A custom string with format `dddd, MMMM Do YYYY, h:mm:ss a` can look like the following:

```javascript
"Sunday, March 24th 2024, 4:20:57 pm"
```

# Input
Incoming messages are modified if there are change rules containing message property based targets.

# Outputs
The output port forwards any incoming message.
