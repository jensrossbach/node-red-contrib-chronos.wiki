# Documentation

Welcome to the documentation of the Node-RED node package node-red-contrib-chronos. This package comes with time-based scheduling, queueing, routing and filtering nodes. Times can be expressed as user specified times or calculated based on the sun or moon position. There are predefined sun and moon positions but it is also possible to specify own custom sun positions based on the solar zenith angle.

## Time Input
Each of the nodes somehow deals with times or time ranges. These times can specified in different ways depending on what is selected with the button on the left side of the time input fields. When clicking on the button, a popup mean appears and the type of input can be selected.

![Input Type Selection](images/input_type_selection.png)

The provided possibilities are described in more detail in the following table.

| Selection | Description |
|:---------:|-------------|
|![Time of Day](images/input_type_time.png)|This input type provides the possibility to directly enter the time in the form `hh:mm:ss` with the seconds part being optional. The time can be entered in either 24h or 12h format, in case of the latter, a suffix of `am` or `pm` has to be appended.|
|![Sun Position](images/input_type_sun.png)|The sun position input allows the selection of a solar zenith position from a list of predefined definitions. The time is calculated based on the selected sun position.<br>![Sun Position Selection](images/sun_pos_selection.png)|
|![Moon Position](images/input_type_moon.png)|The moon position input is similar to the sun position input but calculates the time based on the selected position of the moon.<br>![Moon Position Selection](images/moon_pos_selection.png)|
|![Custom Sun Position](images/input_type_custom.png)|This input type allows to specify one of the user-defined sun positions which can be defined in a [configuration node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Configuration-Node). The entered name must match the name of the sun position for either the rising or the setting sun.|

## Nodes

The following nodes are available, please click on the link to get further help.

* [Configuration Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Configuration-Node)
* [Scheduler Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Scheduler-Node)
* [Delay Until Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Delay-Until-Node)
* [Time Switch Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Time-Switch-Node)
* [Time Filter Node](https://github.com/jensrossbach/node-red-contrib-chronos/wiki/Time-Filter-Node)