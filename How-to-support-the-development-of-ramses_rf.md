**ramses_rf** is very unforgiving (the reasons why are explained elsewhere).

It is likely that, especially for HVAC systems, the parsers may not support your particular needs, and you want to submit a PR to resolve that.

The key principle is that each change is covered by an associate test.

To progress, you will need a packet log that includes the (new) behaviour you wish to support. For example:
```
2024-10-10T18:10:21.527295 073  I --- 29:123150 29:099029 --:------ 22F1 003 000306
```

The above packet, `I|22F1|000306` is not supported by **ramses_rf** prior to 0.42.x. That is:
```
client.py: Starting ramses_rf...
03:26:32.480 Best practice is to provide a known_list and enforce it, configure: enforce_known_list = True

client.py: Starting engine...
03:26:32.481  I --- 29:123150 29:099029 --:------ 22F1 003 000306 < Support the development of ramses_rf by reporting this packet (unknown mode_set: 06)
18:10:21.527 ||  29:123150 |  29:099029 |  I | fan_mode         |      || {'fan_mode': 'high', '_scheme': 'orcon', '_mode_idx': '03', '_mo

client.py: Engine stopped: ended without error (e.g. EOF)
 - finished ramses_rf.
```