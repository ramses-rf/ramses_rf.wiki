## Configuration file
You can do this:
```bash
python client.py -c config.json monitor /dev/ttyUSB1
```
The configuration file shoudl be JSON-formatted & can have:
 - configuration options
 - a schema (created a schema before discovery/eavesdropping)
 - an allowlist and/or a blocklist (you can use either, not both)
 - friendly names for devices (to use instead of device_id in messages)

### Configuration options
These are all the available options, with their default values. Generally, null is the same as false.
```json
{
    "config": {
        "serial_port": null,
        "disable_sending": null,
        DISABLE_DISCOVERY: false,
        ENFORCE_ALLOWLIST: null,
        ENFORCE_BLOCKLIST: null,
        EVOFW_FLAG: null,
        MAX_ZONES: 12,
        PACKET_LOG: null,
        REDUCE_PROCESSING: 0,
        USE_NAMES: true,
        USE_SCHEMA: null
    }
}
```