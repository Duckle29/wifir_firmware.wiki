# Configuration feed

The configuration feed allows calibration of the temperature offset of each device, as well as a way to trigger a firmware update check and a device reboot

## Commands

| command | Description |
|---------|-------------|
|`reboot` | Sending this command will trigger a reboot of the device |
|`ota`    | Sending this command will trigger a firmware update check. If a newer firmware is found on the OTA server, a firmware update will be performed |
|`caltemp:xx.x` | This command allows setting the temperature offset for each device, by providing a known temperature. Once the device has reached steadystate, send this command with the known temperature, and the internal offset will be saved. For example, if the device is in a 23.5°C ambient air, send `caltemp:23.4` The unit is Celsius |