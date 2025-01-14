# Context
Manage heater with petrol-boiler and wood-boiler. Each room should have a temperature control.

## S01
Should acquire some aera temperature
## S02
Sensors should be described on a YAML
## S03
Each sensors should be on an aera
## S04
The YAML describe each aera with threshold parameter
## S05
The YAML describe actuators
## S06
The class "control" describe action to be of parameter of each aera.
## S07
Sensors data should be save for an exploitation later
Date, aera, name and data of the sensor should appear in the data save.
### YAML Format:
Sensor: NAME TYPE AERA
Aera: NAME HEAT_PRIORITY LOW_THRESHOLD HIGH_THRESHOLD (NOMINAL_HEATER)
Actuator: NAME TYPE AERA
## S08
Each aera temperature should be manage by a descendant class of "control"
## S09
Sensors and actuators are ethernet protocol.
## S10
Detect fonctionnement of wood boiler by temperature sensor.
## S11
If heater circuit pressure decrease, stop petrol-boiler and raise an alarm. If wood-boiler is in fonctionnement, open fresh water valve to increase pressure to nominal parameter.
## S12
Detect activity on aera by using ligth and acting on heater 
Security of wood boiler:
Never close all heater in the same time. If the internal temperature of the boiler increase the limit, open heater by priority defined in the YAML (by aera). The probably cause due to a bubble in circuit and avoid circulation in the heater circuit. Raise an alarm if the temperature increase.