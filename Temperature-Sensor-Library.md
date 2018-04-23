The multi sensor module includes an [On Semiconductor NCT75](http://www.onsemi.com/PowerSolutions/product.do?id=NCT75) temperature sensor.

The library provides functions to get the temperature measured by the sensor.

## Typedef
The library includes an enum typedefinition used as type for the return of several functions included.

```C
typedef enum {
	TEMP_OK,
	TEMP_NOK_i2cport,
	TEMP_NOK_config,
	TEMP_I2C_fail
} TempStat;
```

## Public Functions

* [setup()](https://github.com/bq/ZUMJunior/wiki/Temperature-Sensor-Library#setup)
* [getTemp()](https://github.com/bq/ZUMJunior/wiki/Temperature-Sensor-Library#gettemp)

### setup()
**Description**

Tries to run [begin()](https://github.com/bq/ZUMJunior/wiki/Temperature-Sensor-Library#begin) function for 10 times.

**Syntax**

tempSensor.setup()

**Parameters**

void.

**Returns**

void.

### getTemp()
**Description**

Gets the temperature measured by the sensor on ºC.

**Syntax**

tempSensor.getTemp();

**Parameters**

void

**Returns**

float - Temperature

## Private Functions

* [begin()](https://github.com/bq/ZUMJunior/wiki/Temperature-Sensor-Library#begin)
* [getID()](https://github.com/bq/ZUMJunior/wiki/Temperature-Sensor-Library#getid)

### begin()
**Description**

Checks that NCT75 is connected by reading the ID.

**Syntax**

tempSensor.begin()

**Parameters**

void.

**Returns**

TempStat

### getID()
**Description**

Read NCT75 ID register.

**Syntax**

tempSensor.getID()

**Parameters**

void

**Returns**

uint16_t - ID expected as 0x4B00
