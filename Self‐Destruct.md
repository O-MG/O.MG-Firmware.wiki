# Self-Destruct #

Make your legal team happy by ensuring sensitive payloads & loot are gone, and the O.MG Cable is fully inoperable. (recoverable with O.MG Programmer) 

Self-Destruct allows you to disarm the cable and erase sensitive data. Full functionality can only be restored once the cable is physically reclaimed and the firmware is re-flashed. Until then, the cable stays neutralized. You even have the option to disconnect the cable’s data lines to make it appear “broken”, which encourages the target to dispose of the cable.

Self-Destruct can be achieved via two methods.
These commands can be integrated into your payload to achieve the desired form of self destruction or executed via the WebUi under [Settings] > [General]

#### SELF-DESTRUCT 1
Completely erase all data and disconnect data lines to make cable's data lines behave "broken". You will need to reflash the firmware to recover.

```
SELF-DESTRUCT 1
```

#### SELF-DESTRUCT 2
Erase all data, but leave data lines connected so it behaves like a normal cable. You will need to reflash the firmware to recover.

```
SELF-DESTRUCT 2
```

