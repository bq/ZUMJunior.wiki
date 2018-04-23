The multi sensor module includes a [ROHM BH1745NUC](http://www.rohm.com/web/global/products/-/product/BH1745NUC) color sensor.

The library provides functions to get the color components detected by the sensor.

## Typedef
The library includes an enum typedefinition used as type for the return of several functions included.

```C
typedef enum {
	COLOR_OK,
	COLOR_NOK_i2cport,
	COLOR_NOK_config,
	COLOR_I2C_fail
} ColorStat;
```
The library also includes a typedef to return the predominan color:

```C
typedef enum{
	RED,
	GREEN,
	BLUE,
	WHITE,
	BLACK
} Colors;
```

## Public Functions

* [setup()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#setup)
* [getDistance()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#getdistance)
* [getAL()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#getal)

### setup()
**Description**

Tries to run [begin()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#begin) function for 10 times.

**Syntax**

colorSensor.setup()

**Parameters**

void.

**Returns**

void.

### getColor()
**Description**

Gets the color components from the sensor.

**Syntax**

colorSensor.getColor();

**Parameters**

float *ui16_Red - Pointer to red component value.
float *ui16_Green - Pointer to green component value.
float *ui16_Blue - Pointer to blue component value.
float *ui16_Clear - Pointer to clear component value. Measures the intensity of the light.

**Returns**

void

### whichColor()
**Description**

Averages 100 measurements from color sensor and returns the predominant color.

**Syntax**

colorSensor.whichColor();

**Parameters**

void.

**Returns**

Colors.

## Private Functions

* [begin()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#begin)
* [writeRegister()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#writeregister)
* [readRegister()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#readregister)

### begin()
**Description**

Configures the BH1745NUC setup registers.

**Syntax**

colorSensor.begin()

**Parameters**

void.

**Returns**

ColorStat

### writeRegister()
**Description**

Writes on BH1745NUC registers.

**Syntax**

colorSensor.writeRegister()

**Parameters**

uint8_t ui8_Reg - Register.

uint8_t ui8_data - Data.

**Returns**

void

### readRegister()
**Description**

Reads from BH1745NUC registers.

**Syntax**

colorSensor.readRegister()

**Parameters**

uint8_t ui8_Reg - Register.

**Returns**

uint8_t - Data
