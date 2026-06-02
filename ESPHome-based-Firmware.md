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

<br><br>

## For advanced Users (optional)

If you want to add additional sensors to your board or make similar changes to our provided esphome yaml file you need to follow these steps.

### Set up ESPHome in Home Assistant

You can follow the [official guide](https://esphome.io/guides/getting_started_hassio) to install the ESPHome add-on for Home Assistant.

The main steps are:

1. Open your Home Assistant UI
2. Go to Settings -> Add-Ons -> Add-on Store and search for ESPHome
3. Install and activate the ESPHome Device Builder add-on

> [!NOTE]
> If you can't install the Add-On - for example because you use Home Assistant on Dokcer - just leave this step out.

### Change pre-flashed config

You need to take control of the device in ESPHome to ensure that you can customize the firmware or update Wi-Fi credentials in case of changes to your network infrastructure.

1. Open your Home Assistant UI
2. Go to Settings -> Apps and open the "ESPHome Device Builder" App
3. Click on "Open Web UI" in the bottom right
4. You should now see the discovered device, if not you may need to click "show" at the top right. Then click "take control" on the device. 
You can now enter your wifi credentials and change the name if you like.
<img alt="image" src="https://github.com/user-attachments/assets/2252b625-981c-4fb8-b6f1-9979c40ec887" />


5. If it ask you to install the config press "SKIP".
<img width="403" height="216" alt="image" src="https://github.com/user-attachments/assets/6b444ce9-e42b-484b-9d6e-4e61af8fbf98" />

6. Click on the "EDIT" button of the device and copy the api encryption key - then exit the edit mode via the X button.

<img width="448" height="195" alt="image" src="https://github.com/user-attachments/assets/3a8b36b3-b6dc-495a-833b-6627d7bdde5e" />

7. click on secrets at the top right, here you need to define at least the following secrets, the api_key is the one you just copied:

```
wifi_ssid: "myWifi"
wifi_password: "myWifiPassword"
api_key: "myApiSecretWeCopiedAfewMinutesAgo"
web_username: "admin"
web_password: "tynet.eu"
hcp_wifi_ap_password: "tynet.eu"
```

Now you are ready to validate and compile new yaml configurations.

### Validating, compile and flash

After you made hanges to the configuration (yaml file) of the device you need to verify and compile the firmware before you can use it on your device.

1. Click the three dot menu and press "Validate" - the result should be "INFO Configuration is valid!"
<img width="649" height="631" alt="image" src="https://github.com/user-attachments/assets/f5ea1f1e-1dcf-43e6-be2d-d3fdfe23c33d" />

2. Click "install", then select "Manual download", wait for the firmware to be built, select factory format to get the .bin file
<img width="1070" alt="image" src="https://github.com/user-attachments/assets/bc316b5e-8e84-47a2-a0fb-bd4f69eaa117">

<img width="1070" alt="image" src="https://github.com/user-attachments/assets/efff77d5-2ae1-4152-be38-c851fb496f2b">

3. Then go to [web.ESPHome.io](https://web.esphome.io/), click connect and select your ESP from the device list, click "install", select the .bin file you just downloaded and click "install".
If it doesn't work, try it multiple times
<img width="1070" alt="image" src="https://github.com/user-attachments/assets/5d1d382a-e449-4071-835c-67cbf3130ed4">
