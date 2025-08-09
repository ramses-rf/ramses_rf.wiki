## client.py Examples

To monitor ramses_rf messages picked up by a dongle connected to port USB0, and log them in `packet.log`:
```
python client.py monitor /dev/ttyUSB0 -o packet.log
```
To view the `client.py` help:
```
python client.py --help
```

To send a command to a device, type:
```
python client.py execute /dev/ttyUSB0 -x "_verb [seqn] addr0 [addr1 [addr2]] code payload"
```
Notes:
- Before the `I` verb, add a whitespace inside the opening double quote: [RP]|[RQ]|[ I]
- Skip empty device addresses;
- Don't enter the packet length.

Send command example:
```
python3 client.py execute /dev/cu.usbmodemFD131 -x " I 29:091138 32:022222 22F1 000406"
```

## client.py Configuration file
When using **client.py**, you can do this:
```bash
python client.py -c config.json monitor /dev/ttyUSB1
```
The configuration file should be JSON-formatted and can contain:
 - configuration options
 - a schema (created a schema before discovery/eavesdropping)
 - an allowlist or a blocklist (you can use either, not both)
 - friendly names for devices (to use instead of device_id in messages)


### Configuration options
These are all the available options, with their default values. Generally, `null` is the same as `false`:
```json
{
    "config": {
        "disable_sending": null,
        "disable_discovery": false,
        "enforce_allowlist": null,
        "enforce_blocklist": null,
        "evofw_flag": null,
        "max_zones": 12,
        "packet_log": null,
        "reduce_processing": 0,
        "serial_port": null,
        "use_names": true,
        "use_schema": null
    }
}
```

Note that most config options can be given via the CLI, and they will take precedence. For example:
```bash
python client.py -rr -c config.json listen /dev/ttyUSB1 -o packet.log
```

### Schema options
```json
{
    "config": {
        "use_schema": true
    },

    "schema": {
        "controller": "01:145038",
        "system": {
            "heating_control": "13:237335"
        }
    }
}
```


### Allow / Block lists

An example config file would be as follows:
{
    "config": {
        "enforce_allowlist": false,
        "enforce_blocklist": true,
        "use_names": true
        },

    "allowlist": {
        "01:145038": {"name": "Controller"},
        "13:999997": {"name": "Boiler relay"},
        "13:999998": {"name": null},
        "13:999999": {},
    },

    "blocklist": {
        "12:999999": {}
    }
}
The allow list will take precedence of the block list. 

### Friendly names
Friendly names are used in preference to device IDs, and are truncated at 18 characters.

