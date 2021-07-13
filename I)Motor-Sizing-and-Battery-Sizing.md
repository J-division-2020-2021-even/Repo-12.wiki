#   Motor sizing and Battery sizing
## Motor Sizing
### Servo motor
* Acceleration due to gravity=9.8m/s^2
* Coefficient of friction=0.45
* Mass of the body(that hold)=0.03kg
* Diameter=0.02m

FORCE

F=mg* coefficient of friction=0.294* 0.45=0.13N

TORQUE(T)

T=F* (D/2)=0.13* (0.02/2)=0.0013 Nm

Let Factor of Safety FOS=1.3

Final Torque=T* FOS=0.0013* 1.3=0.0017 Nm

Therefore the required specification of servo motor of 12V

### Stepper Motor

Mass of the bot(m)=2kg

Diameter(D)=0.03m

Acceleration due to gravity=9.8m/s^2

coefficient of friction=0.45

FORCE=mg* coefficient of friction

F=8.8N

TORQUE

T=F*(D/2)=8.8*(0.03/2)=0.13Nm

Let Factor of Safety(FOS)=1.5

Total Torque=Torque* FOS=0.13* 1.5=0.198Nm  at 12V

Required motor: 12V , speed nearly 500 rpm

## Battery Sizing
|Components|Quantity|Voltage Rate(V)|Current Rate(mA)|
|----------|--------|---------------|----------------|
|Stepper Motor|2|12|600|
|LCD screen|1|5|200|
|Arduino|1|5|100|
|Potentiometer|1|12|2000|
|Buzzer|1|5|30|
|Sensor|1|5|20|

Total Current Drawn: 2970mA

Time:2hrs

## Battery Requirement
For 12V

Battery required=Current drawn* time=2600* 2=5200mAh

For 5V

Battery required=Current drawn* time=370* 2=740mAh

Total Battery required=current drawn* time=2970mA* 2hrs=5940mAh

Battery capacity =6Ah

We require battery of 6Ah,12V battery.




