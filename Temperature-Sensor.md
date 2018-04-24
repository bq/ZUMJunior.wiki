Get and display the ambient temperature through serial port.

This example makes use of the [Temperature Sensor library](https://github.com/bq/ZUMJunior/wiki/Temperature-Sensor-Library).

### Hardware Required

* ZUM Junior Board
* Multiple Sensor module

### Circuit
![](https://github.com/bq/ZUMJunior/blob/master/images/examples/Multi_USB.PNG)

### Code
```C
#include <BQZUMJunior.h>
#include <BQZUMI2CTempSensor.h>

int i2cport = BQ::ZUMJunior::i2cPorts[A];
BQ::ZUM::I2CTempSensor tempSensor(i2cport);

void setup() {
  Serial.begin(115200);
  tempSensor.setup();
}

void loop() {
  float     f_Temperature = tempSensor.getTemp();
  Serial.print("Temperature: ");
  Serial.println(f_Temperature);

  delay(1000);
}
```
