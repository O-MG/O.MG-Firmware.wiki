# Partition Editor

Elite and Plus OMG devices have extra onboard storage. This space is divided up into separate partitions for Payload slots, keylogs, HIDX exfil, and even some advanced usage. The Partition Editor allows you to modify the default partition layout to match your needs: 200 payload slots, 1 giant payload, 100% keylog storage, etc.

Note: the partition editor will erase and re-create any stored data on your device.

To access the Partition Editor, go to the [Settings] -> [General] menu, and click on the Partition Editor button.

This will let you choose the number of Payload Slots and their Size, as well as the size of the storage allocated for the exfiltration via HIDX StealthLink. Any remainder is allocated to the Keylogger.
The default layout currently is set to 50 Slots, and Medium Size.

When you apply the change, your device will apply the new values and reboot. Existing data inside the partitions will be erased during this operation.