The configuration node holds the geographical location in form of latitude and longitude coordinates. That is required for the calculation of times based on sun and moon position. For privacy protection reasons, the coordinates are stored as credentials and therefore are not exported with the flows. If a time zone that differs from the time zone of the Node-RED host is required, this can also be specified. Additionally custom sun positions can be defined in this node. They can be used in the other nodes in a similar way as the predefined sun positions.

### General & Location Configuration

![Location](images/node_configuration_coords.png)

#### Name
The name is optional and can be used to better distinguish different configurations. If omitted, the location coordinates are used as name instead.

#### Latitude
The latitude denotes the northern or southern distance to the Equator in degrees and is expressed as floating point value between -90° and 90°.

#### Longitude
The longitude denotes the western or eastern distance to the prime meridian near Greenwich, England in degrees and is expressed as floating point value between -180° and 180°.

#### Map
The entered coordinates are visualized on a map provided by [OpenStreetMap](https://www.openstreetmap.org). This helps verifying that the entered latitude and longitude values are correct.

#### Time Zone
The name of a valid [time zone identifier](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). If omitted, the time zone configured on the host which runs Node-RED is used.

**Note:** A programmatic calculation of the time zone from the geographical coordinates is not performed! The reason is that this would require a large database to be included in the Node-RED contribution package.

### Custom Sun Positons

If the predefined sun positions are not sufficient, it is possible to define custom sun positions based on the solar zenith angle.

![Custom Sun Positions](images/node_configuration_cust_sun_positions.png)

New entries can be added to the list using the button at the bottom. Existing entries can be reordered or deleted. Each entry in the list can be configured as follows:

#### Angle
The solar zenith angle denotes the position of the sun in degrees relative to the horizon and is expressed as floating point value between -90° and 90°. Positive values specify sun positions above the horizon while negative values mean sun positions below the horizon.

#### Rise Name
This field specifies the name of the position for rising sun (i.e. in the morning).

#### Set Name
This field specifies the name of the position for setting sun (i.e. in the evening).

**Note:** Names can be composed of letters, digits and underscores and must be unique.