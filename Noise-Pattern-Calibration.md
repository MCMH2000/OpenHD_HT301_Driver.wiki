Usually every uncooled microbolometric focal plane array suffers from unequal heat distribution.
Also the HT301 Thermal Camera has this issue as you can see here:

<img src="https://raw.githubusercontent.com/MCMH2000/OpenHD_HT301_Driver/master/pictures/uncalibrated.png" alt="uncalibrated" width="600"/>

Therefore you can compensate the differences with the calibration tool:
```
ht301_calibrate.py
```

1. Cover the Thermal Cameras field of view with an object with uniform temperature.
2. Then execute the calibarion tool and wait for the confirmation.

The calibration data will be saved.
The driver will load the calibration data automatically in order to give you correct measurements.