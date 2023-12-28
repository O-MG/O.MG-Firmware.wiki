# Keylogger #

If you have an O.MG Device with added keylogger functionality, the Web UI will display an additional tab for keylogging. To successfully keylog, you need to physically connect the active end to the target host. The O.MG Device needs to sit in between the keyboard you want to log and the device the keyboard is attached to: 

`[Host Device]---[O.MG Device]---[Keyboard]`

Keylogging with O.MG Cables was designed specifically for keyboards with detachable cables. The O.MG Adapter on the other hand is designed for keyboards with permanent or detachable cables. 
In both cases this requires a physical, [Full Speed USB](https://en.wikipedia.org/wiki/USB#USB_1.x) keyboard to be attached. The speed of a keyboard can be verified by using unix tools like lsusb, `lsusb -vvv` or the Windows tool [USBview](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/usbview). The active end of the O.MG Cable has to be connected to the USB host, while the other end is connected to the physical keyboard. 

#### Verified Keyboards
Most modern keyboards are Full Speed (12mbps) USB. We support capture of Full Speed USB keyboards. Keyboards that have been tested as working by the customer community include: 
* Apple Magic Keyboard (note: versions with TouchID are currently producing mixed results depending on the Host hardware & deployment configuration)
* Razer Blackwidow Lite (RZ03-0264)
* Microsoft Sculpt Ergo
* Corsair K93 Wireless Entertainment Keyboard
* Dierya DK63, Reddragon K588
* Keychron K1
* Keychron K6
* E-YOOSA Super Scholar/Z-88
* Fingerworks TouchStream MacNTouch
* Drop CTRL Mechanical Keyboard
* Brydge C-Type
