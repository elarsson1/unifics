> This is a fork of [clyra/unifics](https://github.com/clyra/unifics), which its author has deprecated. It only carries the fixes needed to keep the sensor working on current Home Assistant releases.

# Unifi Counter Sensor

This sensor shows the number of devices connected to your unifi APs and also
shows the devices per AP and per ESSID as attributes of the sensor.

![unifi sensor](https://github.com/clyra/homeassistant/blob/master/unifi_sensor.png?raw=true)

## Install

To install via the Marketplace in Home Assistant:
1. Add https://github.com/elarsson1/unifics as a custom repository, with Integration as the category.
2. Download 'Unifi Counter Sensor'.
3. Restart Home Assistant.
4. Configure the integration (as per the next section)

To manually install the integration:
1. Copy the `custom_components/unifics` folder and all of its files to your `config/custom_components` directory in Home Assistant.
2. Restart Home Assistant
3. Configure the integration (as per the next section)

## Configure

The sensor can be configured in the UI or using a yaml file:

```yaml
sensor:
   - platform: unifics
     name: <whatever you want> (optional, default: "Unifi Couter Sensor")
     host: <your unifi controller ip or dns name>
     port: <controller port> (optional, default: 8443)
     username: <unifi_controller_username>
     password: <unifi_controller_password>
     site: <your "site" on controller> (optional, default: 'default')
     verify_ssl: <True/False> (optional, default: 'False')
     udm: <True/False> (optional, default: 'False'. If you have a device running UniFiOS such as a Unifi Dream Machine then use 'True' as the API is different.)
```

