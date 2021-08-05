# WiFIR documentation

## API
The WiFIR devices communicate over MQTT. 
The devices will join an MQTT broker with a unique name based on their MAC address `wifir-xxxxxx` where `xxxxxx` is the last three bytes of their MAC address (Also known as the ESP chipID)

Each device will have 8 feeds, named `wifir-xxxxxx-<feed name>`

The feeds are:

### Device to broker feeds (published by device)
| Feed name | Description |
|-----------|-------------|
|   temp    | Temperature readings |
|   humi    | Relative humidity readings |
|   eco2    | Estimated CO2 readings |
|   tvoc    | Total volatile organic compound readings |
| ir-state  | The last IR packet read as an IR aircon state |
|   log     | The device MQTT log |

### Broker to device feeds (subscribed by device)
| Feed name | Description |
|-----------|-------------|
| set-state | Set heat-pump state |
|   [config](Configuration feed)  | Device configuration |