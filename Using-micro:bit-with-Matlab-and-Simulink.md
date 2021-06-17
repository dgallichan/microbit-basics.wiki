## How to get started
If you want to use the Microbit with Simulink, you need to install the [Simulink Coder support package for Microbit](https://uk.mathworks.com/matlabcentral/fileexchange/60273-simulink-coder-support-package-for-bbc-micro-bit-board)
(which also requires: Simulink, Simulink Coder, Matlab Coder). This package also includes a 'microbit' Matlab object, which can be useful for communicating directly with a connected microbit from within Matlab - but that can also be achieved directly using USB-serial commands if preferred.

## Using the 'microbit' MATLAB object
With the Simulink support package installed, you should be able to connect to a USB-connected microbit by typing simply 

```m = microbit``` 

in the Matlab command window. The functions you then have available are:

- clearLED
- configurePin
- device
- read
- readAcceleration
- readDigitalPin
- readMagneticField
- readVoltage
- scanI2CBus
- showPins
- writeDigitalPin
- writeLED
- writePWMDutyCycle
- writePWMVoltage

It is worth noting that 'radio' (and/or bluetooth) features are currently (R2021a) missing from this list - meaning that this method doesn't allow easy remote communication with other microbits.

### _This page still needs completing with more info on Matlab and Simulink!_