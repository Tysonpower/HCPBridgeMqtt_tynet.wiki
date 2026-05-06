## Upgrade from the Arduino-based firmware

Our boards all ship with an Arduino-based based firmware, which can be easily upgraded.

With our web based flash tool you can either upgrade to ESPHome or update your Arduino based firmware to the newest version.
> [!NOTE]
> Flashing your board via this method will erase saved configurations like wifi and mqtt credentials.

1. Press the BOOT button and connect the board to power via the USB-C connector and wait a few seconds. The 3V3 LED will be lit.
2. Open our web flasher in Chrome or Edge: [https://esp.tynet.eu/](https://esp.tynet.eu/)
3. Click "Flash Now" on the Firmware Card you want to flash
<img width="623" height="923" alt="image" src="https://github.com/user-attachments/assets/5ee3a82d-a5a0-40df-8e61-e2978665319b" />


4. Follow the instructions on the screen and connect to the board, then click install
<img width="653" height="679" alt="image" src="https://github.com/user-attachments/assets/ecc544fa-8342-41ae-ae9a-56da5cfcc88e" />

5. Confirm that you want to install it and wait until it completes.
<img width="653" height="679" alt="image" src="https://github.com/user-attachments/assets/15da8071-48ae-4df6-bf04-a8970db5700c" />

6. Disconnect USB-C and reconnect to power cycle the board after the flash. Done.