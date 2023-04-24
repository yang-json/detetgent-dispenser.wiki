# Detergent Dispenser

**Team Members: Jason Yang, Greyson Lovett, Eli Nunez, Pate King**

**GT ECE 4180**

![](https://github.com/yang-json/detetgent-dispenser/blob/main/dispenser_front.jpg?raw=true)

## Project Idea

Isn't it annoying to... do your laundry every week? Gross.

We can at least take one step out of this slightly bothersome task.

With a simple embedded system, we can place a box next to the washing machine and choose a preset amount of detergent we need. The box will automatically dispense the requested amount and the user does not even have to touch the pesky detergent container even once!

This can be accomplished by having a detergent reservoir on the side of the washing machine that has a microcontroller, a pump, a few pushbuttons, and a couple of to extend the tubing above the load. These pushbuttons will allow for a very simple user interface where the entire process can be completed in a single push. As such, the system needs to be tested before release in order to ensure the timings are correct for the amount to be dispensed.

## Parts List
MOSFET - https://www.adafruit.com/product/355

Reservoir - https://www.amazon.com/IceCap-Liquid-Dosing-Container-1-5/dp/B07JR8TQ9T

Microcontroller - https://www.amazon.com/Seeeduino-Smallest-Microcontroller-Interfaces-Compatible/dp/B08745JBRP/ref=sr_1_1?keywords=seed+studio+xiao+samd21&qid=1682368619&sr=8-1

Pump - https://www.amazon.com/INTLLAB-Peristaltic-Flowrate-Aquarium-Analytical/dp/B07MTBV5RR

Tubing - https://www.amazon.com/Learn-Brew-LLC-Grade-Tubing/dp/B000E62TCC/ref=sr_1_2?keywords=fermtech+food+grade+vinyl+tubing+-+10+feet+5%2F16id&qid=1682368527&sr=8-2

3 Pushbuttons - https://www.sparkfun.com/products/97

Solenoid - https://www.amazon.com/Beduan-Normally-Closed-Electric-Solenoid/dp/B07QQS5DCM/ref=sr_1_6?crid=OO4FBB80PQ5O&keywords=1%2F4%22+NPT+electric+solenoid+valve&qid=1682368544&sprefix=1%2F4+npt+electric+solenoid+valve%2Caps%2C91&sr=8-6

Fittings - https://www.amazon.com/PHITUODA-Coupler-Fittings-Compression-Quick-Connect/dp/B09B34HFLQ/ref=sr_1_2?crid=3BS2Y7WNTF1PN&keywords=phituoda+5pcs+5%2F16%22+hose+barb&qid=1682367867&sprefix=phituoda+5pcs+5%2F16+hose+barb%2Caps%2C109&sr=8-2

LED - https://www.sparkfun.com/products/9590

H Bridge motor driver - https://www.sparkfun.com/products/14451

## Schematic

Although it was done on a small Arduino, this could be easily accomplished in an mbed with very similar code and connections just by ensuring the DigitalOut and PWM pins correspond to each other.

## Physical Setup


## Source Code
```
#include <Servo.h>

#define ledPin LED_BUILTIN

const int smallLoadBtnPin = 0;
const int mediumLoadBtnPin =  1;
const int largeLoadBtnPin = 2;

const int ain2 = 3;
const int ain1 = 4;
const int pwmPin = 5;

const int solenoidPin = 6;

Servo primaryServo;
Servo secondaryServo;

// -1 = Backwards; 0 = Stop; 1 = Forwards
void setMotors(int value) {
  //digitalWrite(ain1, LOW);
  //digitalWrite(ain2, LOW);
  switch (value) {
    case 0:
      digitalWrite(ain1, LOW);
      digitalWrite(ain2, LOW);
      break;
    case -1:
      digitalWrite(ain1, LOW);
      digitalWrite(ain2, HIGH);
      break;
    case 1:
      digitalWrite(ain1, HIGH);
      digitalWrite(ain2, LOW);
      break;
    default:
      digitalWrite(ain1, LOW);
      digitalWrite(ain2, LOW);
      break;
  }
}

// 3 buttons small, medium, light
// 2 servos
// pump - Hbridge - only needed for bi-directional support
// Solenoid - mosfet

// duration - how long to run the pump (in milliseconds)
void dispenseLoad(int duration) {
  digitalWrite(ledPin, LOW);
  // Set servos to fully extended
  primaryServo.write(200);
  secondaryServo.write(0);

  //Open Solenoid
  digitalWrite(solenoidPin, HIGH);

  delay(500); // Wait for the arms to extend before starting pump
  //Turn on Motor in the forward direction
  setMotors(1);

  delay(duration);

  // Clean up

  setMotors(0);

  delay(250); // Don't immediately reverse the pump

  setMotors(-1);
  delay(500);
  primaryServo.write(10);
  secondaryServo.write(180);
  delay(7500);
  setMotors(0);
  digitalWrite(solenoidPin, LOW);

  digitalWrite(ledPin, HIGH);
}

void setup() {
  pinMode(smallLoadBtnPin, INPUT_PULLUP);
  pinMode(mediumLoadBtnPin, INPUT_PULLUP);
  pinMode(largeLoadBtnPin, INPUT_PULLUP);

  primaryServo.attach(8);
  secondaryServo.attach(9);
  primaryServo.write(10);
  secondaryServo.write(180);

  pinMode(ledPin, OUTPUT);

  
  pinMode(ain1, OUTPUT);
  pinMode(ain2, OUTPUT);
  pinMode(pwmPin, OUTPUT);

  digitalWrite(pwmPin, HIGH);
  //analogWrite(pwmPin, 80);
  setMotors(0); // stop;
  
  pinMode(solenoidPin, OUTPUT);
}

void loop() {
  if (!digitalRead(smallLoadBtnPin)) {
    dispenseLoad(10000);
  } else if (!digitalRead(mediumLoadBtnPin)) {
    dispenseLoad(30000);
  } else if (!digitalRead(largeLoadBtnPin)) {
    dispenseLoad(60000);
  }
  delay(100);
}
```