## General
* The settings can be saved as a .mat file and loaded either manually or automatically at startup. 
* To load the settings automatically on startup, the .mat file must be named "Settings.mat" and saved in the following directory       
C:\Users\[User]\Documents\FRETControl\Settings\Startup
![2024_06_20_14_21_32_Startup](https://github.com/christianhermann/FRETControl/assets/89738195/b05cb184-3143-42ea-8a6b-847911f26179)
* Nearly all settings can be checked and changed through the Labone Software.
## MFLI Lock-in Amplifier Connection
![2024-06-19 14_06_07-MATLAB App Settings Connection](https://github.com/christianhermann/FRETControl/assets/89738195/38e9aac5-249b-4c86-b50d-255d0ac95479)
* IP Address: The IP address is needed to connect to the MFLI lock-in amplifier. Sometimes the IP changes due to network changes. The current IP can be viewed in the LabOne software.     
![IP](https://github.com/christianhermann/FRETControl/assets/89738195/ef397bc3-0178-48ce-8566-9a90059d6a88)
* Device ID: The serial number of the amplifier. Do not change this unless you are changing the amplifier.
* Port: Port of the amplifier. Do not change this value. The current port can be seen in the LabOne software.
* API Level: The API level required to communicate with the amplifier. Do not change.
* Demodulators: The various demodulators that will be used. Do not change unless you know what you are doing.
* Size data array: The size of the preallocated data array. Do not change this unless you know what you are doing.
* Check Connection: Test if FRETControl is able to connect to the MFLI Lock-In amplifier with the current settings.
## MFLI Lock-in Amplifier
![2024-06-19 14_06_27-MATLAB App Settings Amplifier](https://github.com/christianhermann/FRETControl/assets/89738195/49aac2cc-ece1-4690-8b24-99b7a594667b)
* Frequency Oscillator 1-4: The frequency for the internal oscillators of the MFLI amplifier. These frequencies are used for demodulation, so they should be the same as the lighting frequency.
* Transfer Rate 1-4: The data transfer rate from the amplifier to the computer in Sa/s. 7-10 times higher than the low pass filter bandwidth is recommended.
* LED Wavelength 1-4: The wavelengths of the LEDs with the same lighting frequency as the frequency of the oscillator 1-4. This setting is purely cosmetic and serves as an orientation for the graphs.
* Low Pass Filter 1-4: Low-pass filters for the demodulated data from each oscillator.
* Demodulator 1-4 Input: The input stream for each demodulator. Can be SignalIn 1 (voltage) or CurrentIn 1 (current).
* Demodulator Oscillator 1-4: Selects which oscillator is used to demodulate the data in each demodulator.
## Plots
![2024-06-19 14_07_07-MATLAB App](https://github.com/christianhermann/FRETControl/assets/89738195/4cce5bcb-37c2-4ac3-b6c9-b2300dd01239)
* Set the default values for each plot axis and line color.
* Specify how the ratios are calculated.
## Other
![2024-06-19 14_28_14-MATLAB App](https://github.com/christianhermann/FRETControl/assets/89738195/d5fcd053-ee7f-4226-b58b-1e729219170a)
* Use low data mode to limit stored data to the bare minimum and save space

## Set Y-Axis
* Captures data for a few seconds and calculates the Y-axis limits to ensure that the data is visible in the plots. 

## Plots and demodulators

![2024-06-19 14_05_26-FRETControl - Kopie](https://github.com/christianhermann/FRETControl/assets/89738195/45d6098d-5243-441e-bc5c-a18f30fe114b)
