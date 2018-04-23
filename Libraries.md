The ZUM Junior board package includes some libraries used to access the different hardware elements on board or on the modules.
* BQ ZUM Junior Board
* BQ ZUM 7 Segment Display
* BQ ZUM Ambient light and proximity sensor
* BQ ZUM Color Sensor
* BQ ZUM Temperature Sensor

# BQ ZUM 7 Segment Display
The 7 segment display module includes two [ROHM LF-3011VK](http://www.rohm.com/web/global/products/-/product/LF-3011VK) displays controlled through one [Texas Instruments TCA9535](http://www.ti.com/product/TCA9535) I2C to GPIO expander.

The library provides functions to displays characters, numbers and strings on the displays.

## Typedef
The library includes an enum typedefinition used as type for the return of several functions included.

`typedef enum {`
	`SEGMENT_OK,`
	`SEGMENT_NOK_i2cport,`
	`SEGMENT_NOK_config,`
	`SEGMENT_I2C_fail`
`} SegmentStat;`

## Public Functions
### setup()
**Description**

Tries to run _begin_ function for 10 times.

**Syntax**

segmentDisplay.setup()

**Parameters**

void.

**Returns**

void.

## Private Functions
### begin()
**Description**

Configures the TCA9535 to set all the bits as outputs.

**Syntax**

segmentDisplay.begin()

**Parameters**

void.

**Returns**

SegmentStat
