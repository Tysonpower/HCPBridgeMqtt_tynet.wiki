Our boards from tynet.eu ship with the normal Arduino-based firmware that is simple to use out of the box.
Sadly, this firmware, which was developed a few years ago, has some minor inconveniences that are not simple to fix.
If you are one of the few people that have an issue with the firmware or just want to use ESPHome instead, you can follow this guide.

ESPHome uses a native Home Assistant API instead of MQTT and is simple to set up. We also provide configuration files as well as ready to flash .bin files for our boards.

The default login to the ESPHome provided WEBUI is user: `admin` and pass: `tynet.eu`

## Advantages over the Arduino-based firmware

- More stable, especially with weak Wi-Fi signals
- Versions for Series 3 & Series 4 avaliable
- External sensors are simpler to add
- More secure due to password protection and optionally an encrypted protocol
- Does NOT require MQTT, as it uses Home Assistant APIs directly
- Binary sensor for the option Relay of the UAP HCP
- The light is implemented as light instead of a switch
- A button for the impulse function
- Half and vent position are available as button or switch depending on your preference
- The vent position is not determined by a hardcoded 4% value, but by the status sent by the motor

## Web UI

The web based interface of ESPHome is great to do the initial WiFi configuration or control the device directly from your browser.

<img width="934" height="912" alt="image" src="https://github.com/user-attachments/assets/87f9fac7-3828-4103-8551-441d51721300" />


