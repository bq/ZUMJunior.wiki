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

* [setup()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#setup)
* [display()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#display)
* [displayString()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#displaystring)
* [displayInt()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#displayint)
* [displayPos0()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#displaypos0)
* [displayPos1()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#displaypos1)
* [displayChar0()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#displaychar0)
* [displayChar1()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#displaychar1)

### setup()
**Description**

Tries to run [begin()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#begin) function for 10 times.

**Syntax**

segmentDisplay.setup()

**Parameters**

void.

**Returns**

void.

### display()
**Description**

Displays the arguments on display 1 and 0. Usefull to turn on and off the segments with binary numbers.

**Syntax**

segmentDisplay.display(disp1, disp0)

**Parameters**

uint8_t i_disp1 - Decades display
uint8_t i_disp0 - Units display

**Returns**

void.

### displayString()
**Description**

Displays string argument positions 0 and 1 on the 7 segment display.

**Syntax**

segmentDisplay.displayString("string")

**Parameters**

string s - String with characters to display.

**Returns**

void.

### displayInt()
**Description**

Displays integer argument on the 7 segment display.

**Syntax**

segmentDisplay.displayString(integer)

**Parameters**

int num - Integer number to display.

**Returns**

void.

### displayPos0()
**Description**

Displays argument on the 7 segment display units position.

**Syntax**

segmentDisplay.displayPos0(integer)

**Parameters**

uint8_t i_disp0 - Argument to display.

**Returns**

void.

### displayPos1()
**Description**

Displays argument on the 7 segment display decades position.

**Syntax**

segmentDisplay.displayPos1(integer)

**Parameters**

uint8_t i_disp1 - Argument to display.

**Returns**

void.

### displayChar0()
**Description**

Displays character on the 7 segment display units position.

**Syntax**

segmentDisplay.displayChar0(integer)

**Parameters**

char c_disp0 - Character to display.

**Returns**

void.

### displayChar1()
**Description**

Displays character on the 7 segment display decades position.

**Syntax**

segmentDisplay.displayChar1(integer)

**Parameters**

char c_disp1 - Character to display.

**Returns**

void.

## Private Functions

* [begin()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#begin)
* [writeRegister()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#writeregister)
* [readRegister()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#readregister)

### begin()
**Description**

Configures the TCA9535 to set all the bits as outputs.

**Syntax**

segmentDisplay.begin()

**Parameters**

void.

**Returns**

SegmentStat

### writeRegister()
**Description**

Writes to I2C registers on I2C to GPIO expander.

**Syntax**

segmentDisplay.writeRegister()

**Parameters**

uint8_t ui8_Reg - Register to write.
uint8_t ui8_data - Data to write.

**Returns**

void.

### readRegister()
**Description**

Reads I2C registers from I2C to GPIO expander.

**Syntax**

segmentDisplay.readRegister()

**Parameters**

uint8_t ui8_Reg - Register to read.

**Returns**

uint8_t Data read.
