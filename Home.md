Welcome to the documentation of the Node-RED package **node-red-contrib-chronos**. This package comes with time-based scheduling, repeating, queueing, routing, filtering and manipulating nodes. Times can be expressed as user specified times or calculated based on the sun or moon position. There are predefined sun and moon positions but it is also possible to specify own custom sun positions based on the solar zenith angle.

# Nodes

The fundamental design of this package is that each node has a specific, limited scope for which it is responsible and there is as few as possible overlap or combination. So in node-red-contrib-chronos, you won't find this "Swiss army knife node" that is capable of everything, providing all functionality in a single entity. Instead, the guiding principle is to connect multiple nodes together - for instance, a scheduler node and a time filter node - in order to realize a certain use case.

The following nodes are available, please click on the link to get further help.

[**Configuration Node**](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Configuration-Node)

**Flow Nodes**
* [Scheduler Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Scheduler-Node)<br>
  Schedules the transmission of messages or setting of global/flow variables at specific times.
* [State Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/State-Node)<br>
  Maintains a state whose value is changed at specific times under consideration of specific conditions.
* [Repeat Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Repeat-Node)<br>
  Repeats each message passing through the node based on a configurable interval.
* [Delay Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Delay-Node)<br>
  Delays each message passing through the node for a configurable amount of time or until a specific point in time is reached.
* [Time Switch Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Time-Switch-Node)<br>
  Routes messages based on a specific time.
* [Time Filter Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Time-Filter-Node)<br>
  Filters messages based on a specific time.
* [Time Change Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Time-Change-Node)<br>
  Modifies time values in messages or context stores.

# Common Functions
Functionality which is common to all nodes is explained in the following chapters.

## Time Input
Each of the nodes somehow deals with times or time ranges. These times can be specified in different ways depending on what is selected with the button on the left side of the time input fields. When clicking on the button, a popup menu appears and the type of input can be selected.

![Input Type Selection](images/input_type_selection.png)

The provided possibilities are described in more detail in the following table.

| Selection | Description |
|-----------|-------------|
|time&nbsp;of&nbsp;day|This input type provides the possibility to directly enter the time in either 12 or 24 hour format with or without seconds.|
|sun&nbsp;position|The sun position input allows the selection of a solar zenith position from a list of predefined definitions. The time is calculated based on the selected sun position.<br>![Sun Position Selection](images/sun_pos_selection.png)|
|moon&nbsp;position|The moon position input is similar to the sun position input but calculates the time based on the selected position of the moon.<br>![Moon Position Selection](images/moon_pos_selection.png)|
|custom&nbsp;sun&nbsp;position|This input type allows to specify one of the user-defined sun positions which can be defined in a [configuration node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Configuration-Node). The entered name must match the name of the sun position for either the rising or the setting sun.|

The sun positions are described in the following table:

| Sun Position | Override <sup>1</sup> | Description |
|--------------|-----------------------|-------------|
|Astronomical&nbsp;Dawn|`nightEnd`|The night ends and the astronomical morning twilight starts.|
|Nautical&nbsp;Dawn|`nauticalDawn`|The astronomical morning twilight ends and the nautical morning twilight starts.|
|Civil&nbsp;Dawn|`dawn`|The nautical morning twilight ends and the civil morning twilight starts.|
|Sunrise&nbsp;(start)|`sunrise`|The civil morning twilight ends and the top edge of the sun appears at the horizon.|
|Sunrise&nbsp;(end)|`sunriseEnd`|The bottom edge of the sun touches the horizon and the morning golden hour starts.|
|Golden&nbsp;Hour&nbsp;(end)|`goldenHourEnd`|The morning golden hour ends.|
|Solar&nbsp;Noon|`solarNoon`|The sun is at its highest position.|
|Golden&nbsp;Hour&nbsp;(start)|`goldenHour`|The evening golden hour starts.|
|Sunset&nbsp;(start)|`sunsetStart`|The evening golden hour ends and the bottom edge of the sun touches the horizon.|
|Sunset&nbsp;(end)|`sunset`|The sun disappears below the horizon and the civil evening twilight starts.|
|Civil&nbsp;Dusk|`dusk`|The civil evening twilight ends and the nautical evening twilight starts.|
|Nautical&nbsp;Dusk|`nauticalDusk`|The nautical evening twilight ends and the astronomical evening twilight starts.|
|Astronomical&nbsp;Dusk|`night`|The astronomical evening twilight ends and the night starts.|
|Nadir|`nadir`|The darkest moment in the night when the sun is at its lowest position.|

The moon positions are described in the following table:

| Sun Position | Override <sup>1</sup> | Description |
|--------------|-----------------------|-------------|
|Moonrise|`rise`|The moon rises.|
|Moonset|`set`|The moon sets.|

<sup>1</sup> The override name has to be used when specifying programmatic sun or moon position overrides (via context variable or input message, see flow nodes for details) and with processing in context of [JSONata expressions](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/JSONata-Expressions).

![Twilight Categories](images/twilight_categories.png)
<sup><sub>Illustration based on "Twilight Subcategories" by TWCarlson - Own work, CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=21159109</sub></sup>

## Error Handling
Any error that the user should be aware of is catchable using a catch node. Such errors include if the time for a given sun or moon positions cannot be calculated at the current date and the configured geographical location. This can happen for instance for sun position based times at very northern locations at specific seasons, when the sun is always above or below the horizon. Also if the moon never rises or sets, the moon position based time cannot be calculated. In this case, an error is emitted and when caught by a catch node, details of the error are available through a property with the name `errorDetails`. If the input message already contains a property called `errorDetails`, it is renamed to `_errorDetails`.

The provided error information contains the following properties:

| Property   | Type    | Description                                                                 |
|------------|---------|-----------------------------------------------------------------------------|
|`type`      | String  | Time type, can be one of "time", "sun", "moon".                             |
|`value`     | String  | Depending on the type either the time or the name of the sun/moon position. |
|`alwaysUp`  | Boolean | `true` if moon is always above the horizon, `false` otherwise.              |
|`alwaysDown`| Boolean | `true` if moon is always below the horizon, `false` otherwise.              |

The properties `alwaysUp` and `alwaysDown` are only present if `type` is equal to "moon". In case of custom sun positions, property `type` is set to "sun" and `value` contains the custom sun position name prefixed by "\_\_cust\_".

There are also more simple errors emitted in case of invalid user input (e.g., not existing flow variable selected as base time).
