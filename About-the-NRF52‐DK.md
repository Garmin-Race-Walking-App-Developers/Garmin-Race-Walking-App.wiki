# Why you need it as a developer
- The board uses the same Bluetooth SOC as the Garmin watches that are compatible with BLE
- It gives you the capability to debug on Bluetooth connectivity, and messaging
- It is the *ONLY* supported device to use with the CiQ Simulator
- More information on the board itself can be found here: [Nordic NRF52-DK](https://www.nordicsemi.com/Products/Development-hardware/nrf52-dk)

# Setting up nRF52 board for Garmin App

**1\. Why use the nRF52?**

The RWECS app utilizes BLE (Bluetooth Low Energy) to communicate with the RWECS devices. It will run perfectly fine on a real Garmin watch with a built-in BLE module. However, development using the CIQ Simulator will fail as it does not have a built-in BLE module similar to the real watch. To overcome this issue with development, we can utilize a nRF52 board so that the CIQ Simulator can communicate with the RWECS devices.

**2\. Setting up the nRF52**

To set up the nRF52 to work with the CIQ Simulator, follow the instructions in [this article](https://developer.garmin.com/connect-iq/core-topics/bluetooth-low-energy/)