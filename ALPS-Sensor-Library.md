# Ambient Light and Proximity Sensor Library
The multi sensor module includes a [Vishay VCNL4200](https://www.vishay.com/optical-sensors/list/product-84430/) ambient light and proximity sensor (ALPS).

The library provides functions to get ambient light in luxes and a proximity value.

## Typedef
The library includes an enum typedefinition used as type for the return of several functions included.

`typedef enum {`
	`ALPS_OK,`
	`ALPS_NOK_i2cport,`
	`ALPS_NOK_config,`
	`ALPS_I2C_fail`
`} ALPSStat;`

## Public Functions

* [setup()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#setup)
* [getDistance()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#getdistance)
* [getAL()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#getal)

### setup()
**Description**

Tries to run [begin()](https://github.com/bq/ZUMJunior/wiki/BQ-ZUM-7-Segment-Display-Library#begin) function for 10 times.

**Syntax**

ALPSSensor.setup()

**Parameters**

void.

**Returns**

void.

### getDistance()
**Description**

Gets the distance measurement from the sensor.

**Syntax**

ALPSSensor.getDistance();

**Parameters**

void.

**Returns**

uint16_t - Distance value.

### getAL()
**Description**

Gets the ambient light measurement from the sensor and translates it into luxes.

**Syntax**

ALPSSensor.getAL();

**Parameters**

void.

**Returns**

float - Ambient light value in lux.

## Private Functions

* [begin()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#begin)
* [writeRegister()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#writeregister)
* [readRegister()](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library#readregister)

### begin()
**Description**

Configures the VCNL4200 setup registers.

**Syntax**

ALPSSensor.begin()

**Parameters**

void.

**Returns**

ALPSStat

### writeRegister()
**Description**

Writes on VCNL4200 registers.

**Syntax**

ALPSSensor.writeRegister()

**Parameters**

uint8_t ui8_Reg - Register.

uint8_t ui8_dataL - Low byte data.

uint8_t ui8_dataH - High byte data.

**Returns**

void

### readRegister()
**Description**

Reads from VCNL4200 registers.

**Syntax**

ALPSSensor.readRegister()

**Parameters**

uint8_t ui8_Reg - Register.

uint8_t *ui8_dataL - Pointer to Low byte data.

uint8_t *ui8_dataH - Pointer to High byte data.

**Returns**

void