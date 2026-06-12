# How to Connect Sensors to a Prebuilt PCB

The prebuilt PCBs sold by tynet.eu have four expansion ports ready to be extended with temperature sensors and more.
Adding a sensor is NOT plug & play currently, but still simple to get up and running.

After connecting it you maybe need to flash the correct Software over OTA Update to make it work.
On the Arduino Firmware most sensors are already useable, just activate them in the webUI - on esphome we support the BME280, you can add more by changing the Yaml.

You can find the firmware files here: [Firmware Files for OTA](https://github.com/Tysonpower/HCPBridgeMqtt_tynet/tree/main/HCPBridgeESP32/fw)

Login for OTA is `user: admin` and `pass: admin`.

## The expansion ports

| Name        | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
| ----------- | ------|-------|-------|-------|
| EXP_1       | 3V3 | GND | IO_5 | IO_6       |
| EXP_2       | GND | IO_7 | IO_8 | 3V3       |
| ONEWIRE_1   | GND | IO_4 | 3V3  |           |
| ONEWIRE_2   | GND | IO_40 | 3V3 |           |


Here you can also see the pin layout on the PCB

<img alt="image" src="https://github.com/user-attachments/assets/4f9ac6bd-3cd0-4445-95a1-44ab6226eac0" />

## Connecting temperature sensors

### DHT22

The DHT sensor uses a onewire connecting, so you can use one of the onewire expansion ports for it.

To make it work you need to flash the correct Software named: **esp32s3_tynet_DHT22**

<img alt="image" src="https://github.com/user-attachments/assets/8ba069d1-cb9e-4e52-839a-c9a1463e2662" />

### BME280

The BME280 Sensor is very popular and the EXP_1 port is optimized for it so most variants you can get are pin compatible.

Please make sure you get a real BME280 and NOT a cheaper BMP sensor - i used a 5V version, but the 3V3 will also work.

It can be just connected to the port as is, otherwise you need to connect the pins like the following:

| EXP_1 Pin | BMP280 Pin |
|-----------|------------|
| 3V3 | 3V3 |
| GND | GND |
| IO_5 | SCL |
| IO_6 | SDA |

<img width="544" height="444" alt="image" src="https://github.com/user-attachments/assets/2633af70-1594-4dde-9d11-cee08fd1deba" />