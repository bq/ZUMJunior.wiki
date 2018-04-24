Get and display the value returned by the distance sensor.

This example makes use of the [Ambient Light and Proximity Sensor library](https://github.com/bq/ZUMJunior/wiki/ALPS-Sensor-Library).

### Hardware Required

* ZUM Junior Board
* Multiple Sensor module

### Circuit
![](https://github.com/bq/ZUMJunior/blob/master/images/examples/Multi_USB.PNG)

### Code
```C
#include <BQZUMJunior.h>
#include <BQZUMI2CALPSSensor.h>

int i2cport = BQ::ZUMJunior::i2cPorts[A];
BQ::ZUM::I2CALPSSensor ALPSSensor(i2cport);

void setup() {
  Serial.begin(115200);
  ALPSSensor.setup();
}

void loop() {
  // put your main code here, to run repeatedly:
  uint16_t  ui16_Distance = 0;

  ui16_Distance = ALPSSensor.getDistance();
  
  Serial.print("DISTANCE:");
  Serial.println(ui16_Distance);

  delay(500);
}
```
