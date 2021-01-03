## Configuration file
When using **client.py**, you can do this:
```bash
python client.py -c config.json monitor /dev/ttyUSB1
```
The configuration file should be JSON-formatted & can have:
 - configuration options
 - a schema (created a schema before discovery/eavesdropping)
 - an allowlist and/or a blocklist (you can use either, not both)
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


### Friendly names
ccc

### Allow / Block lists
ccc
