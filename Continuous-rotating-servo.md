Moves a servo attached on port 2. On continuous rotation servo this is full speed in one direction. In mini servo, it sets the angle of the shaft to 180.

This example makes use of the ZUM Junior library.

### Hardware Required

* ZUM Junior Board
* Continuous rotating servo

### Circuit
![](https://github.com/bq/ZUMJunior/blob/master/images/examples/RotServo.PNG)

### Code
```C
#include <BQZUMJunior.h>
#include <BQZUMJuniorPorts.h>
#include <Servo.h>

Servo servo;

//connected to port 2
const uint8_t servoPin = BQ::ZUMJunior::ports[2][0];

//it could be connected to any port, including A, B, for example
//const uint8_t servoPin = BQ::ZUMJunior::ports[A][0];

void setup() {
  // put your setup code here, to run once:
  servo.attach(servoPin);
}

void loop() {
  servo.write(180);
}
```
