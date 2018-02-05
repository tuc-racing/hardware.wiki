From the [rules document](https://www.formulastudent.de/uploads/media/FS-Rules_2018_V1.1.pdf):

### A 6.4.6
The following listed requirements are considered the minimum for a testing/operating
environment to qualify as safe. Following these guidelines does not guarantee safety under
all circumstances:
* Driver wearing full protection gear incl. arm restraints
* **Working TSAL, IMD, AMS, ASSI, RES, EBS, APPS/brake pedal plausibility check, APPS, and ETC plausibility check if applicable**
* Rules compliant chassis and mounted impact attenuator
* No other passenger cars, trucks etc. being parked or driven on the same premise at the same time, unless the areas are clearly separated
* No running under low visibility conditions
* No running at speeds above typical event speeds
* No running in areas where crashing into obstacles at the height of the driver’s head is possible, such that parts of the vehicle may pass below an obstacle, but the driver’s head can be trapped between the obstacle and the main hoop for example

### EV 7.1.6
If the shutdown circuit is opened by the AMS or the IMD, the TS must remain disabled until it is manually reset at the vehicle, by a person who is not the driver. This must be achieved by non-programmable circuits.
For example: Applying an IMD test resistor between HV+ and GLVS ground must deactivate the system. Disconnecting the test resistor must not re-activate the system.

### EV 7.1.7 
ll circuits that are part of the shutdown circuit must be designed in a way, that in the de-energized/disconnected state they are open such that each circuit will remove the current controlling the AIRs.

### EV 7.1.9
It must be possible to demonstrate that all features of the shutdown circuit function correctly. This includes all interlocks.

### EV 7.1.10 
Every system that is required to or is able to open the shutdown circuit must have its own, non-programmable, power stage to achieve this. The respective power stages must be designed to be able to carry the shutdown circuit current, e.g. AIR inrush currents, and such that a failure cannot result in electrical power being fed back into the electrical shutdown circuit.

### EV 7.4.4
In case of an insulation failure or an IMD failure, the IMD must open the shutdown circuit. This must be done without the influence of any programmable logic. See also EV 7.1.6 regarding the re-activation of the TS after an insulation fault.

### EV 7.4.5
A red indicator light in the cockpit that is easily visible even in bright sunlight and clearly marked with the lettering “IMD” must light up if the IMD opens the shutdown circuit. It must stay illuminated until the error state has been manually reset, see EV 7.1.6. Signals controlling this indicator are SCS, see T 10.4.

## T 10.4 System Critical Signals (SCSs)

