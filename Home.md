# Intro
All versions of the O.MG Cable, O.MG Adapter, and the O.MG Plug are supported with our new universal v2 firmware flasher. 

O.MG Cable is available at [https://hak5.org/omg](https://hak5.org/omg)

# Specs:
*  Interface: USB
*  Radio: 802.11b/g/n (2.4GHz) 
*  Power:
* * Voltage: 5v (+/- 0.5v)
* * Current: 500mA (or higher) 
*  Payload: Keystroke Injection transmitted via the active end of the cable/adapter.
*  Payload Syntax: DuckyScript, with enhancements to support extra O.MG capabilities.
*  Passthrough data speed (for O.MG Cable & O.MG Adapter): USB 2.0 (480mhz) when active end is connected to a USB host.
*  Passthrough charging (for O.MG Cable & O.MG Adapter): 
* * The active end must be connected to a 5v (max) charge source source for passthrough charging to work.
* * USB hosts are intended to be the charge source. However, advanced scenarios can utilize battery/wall charge sources as long as they output a fixed 5v. USB-PD is the only variable voltage charge protocol supported (USB-PD negotiation will be limited to 5v). 
* * Failure to follow the above requirements will risk damage to the O.MG Device and any connected devices.
*  Capacity: ~650,000 keystrokes of storage (for models with Keylogger)
*  Keylogging Support: USB Full Speed keyboards. (Full Speed USB = 12 Mbps) Details & tested keyboards are listed [here](https://github.com/O-MG/O.MG-Firmware/wiki#keylogger)




# Initial Setup & Using your O.MG Device 
O.MG Devices requires an initial firmware installation. After that, all controls happen inside the Web UI, which includes payload syntax documentation and example payloads. 

The process is simple: 
1. Insert your O.MG Device to an O.MG Programmer, and flash the latest firmware ([see detail instructions below](https://github.com/O-MG/O.MG-Firmware/wiki#flash-the-omg-device))
1. Connect over WiFi to the Web UI using a web browser ([see detail instructions below](https://github.com/O-MG/O.MG-Firmware/wiki#connect-to-the-omg-web-ui))
1. Once in the Web UI, the Help Menu contains a complete list of payload syntax and links to example payloads.
1. Read the Troubleshooting & Support section below if you run into issues. 



***
***


# Flash the O.MG Device

## Flashing - Easy Way
Just go to the [O.MG Web Flasher](https://o-mg.github.io/WebFlasher/) and follow the directions. 

The final page will remind you that the default network is SSID: O.MG Pass: 12345678

Note: The Web Flasher only works with browsers that [support web-serial](https://caniuse.com/web-serial), such as Chrome. You may need to install the [CP2102 driver](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers) for the programmer on some Operating Systems.

If the O.MG Web Flasher is not working for you, or you would like more control, please use the [python flasher](https://github.com/O-MG/O.MG-Firmware/wiki/Advanced-Flasher).

## Flashing - Advanced
If the Web Flasher does not work for your needs, or you would like more control than the Web Flasher allows, you can utilize our python flasher. This allows fully offline flashing of firmware, ability to customize the wifi settings while flashing, bulk flashing, creating backups, and factory resets.

[Advanced Flashing Instructions](https://github.com/O-MG/O.MG-Firmware/wiki/Advanced-Flasher) 

***
***

# Connect to the O.MG Web UI
After flashing firmware, unplug the O.MG Device from the programmer and plug the active end into a USB port on a USB Host device. (Ex: For * to A devices, the active end is the Type A connector. For * to C devices, the active end is the Type C connector). 

Then connect your controlling device (ex: your phone, or a laptop) to the O.MG's wireless network (Default SSID: O.MG, PASS: 12345678), wait for your device to get an IP, and then browse to the O.MG's IP address: http://192.168.4.1 

Note: You can change the SSID, Password, and toggle between AP Mode & Station Mode (AP vs WiFi Client) using the settings menu in the Web UI, and during flashing if you use the [python flasher](https://github.com/O-MG/O.MG-Firmware/wiki/Advanced-Flasher). 

***
***

# Modes & Features

## Elite Features
The new Elite features are currently in development as part of the Early Access availability and will only be available in v3 (beta) firmware. v3 firmware is currently planned for feature completion and promotion to "stable" during 2023. If you have an Elite model, when flashing your cable with the Web Flasher, choose the beta firmware branch to get the latest version of these features. You can also use the stable firmware branch if you want, but it will not have the newest features. Discussion, testing, and latest info around these features will happen inside the #beta-firmware-testing channel on our [discord](https://hak5.org/discord). 

For further detail on using currently available v3 beta features, see the Wiki Article: [Elite Early Access](https://github.com/O-MG/O.MG-Firmware/wiki/Elite-Early-Access)

## Active End vs Passthrough End
The active end transmits payloads to the device it is plugged into. The active end is also the end you connect to the O.MG Programmer when flashing your O.MG Device.

You will select the active end while adding the cable to your cart during purchase. For USB-A to * cables, the active end is the USB-A connector. For USB-C to * cables the active end is the USB-C connector. The Directional C to C cable has the active end of the cable marked with a USB logo. For O.MG Adapter, the active side is the USB-C connector.

Charging Passthrough: The active end is what "pulls" power from a power source and passes it to the passthrough end. By design, USB hosts are intended to be the power source. Advanced use-cases can utilize battery/wall charge sources ONLY if ALL [power requirements](https://github.com/O-MG/O.MG-Firmware/wiki/#specs) are satisfied. Failure to follow the above will risk damage to the O.MG Cable and devices that are attached.

Data Passthrough: USB 2.0 (480mps) data transfer is active when payloads are not being transmitted. The active end should connect to the USB Host.


## Payloads
#### Keystroke Injection
The O.MG Devices have an enhanced version of DuckyScript. Most existing DuckyScript payloads work, plus we have added extra features that are made possible by O.MG hardware, such as SELF_DESTRUCT, Geofencing (IF_PRESENT). You can find a full list of script syntax inside the Web UI under the Help menu or [our Syntax Guide here](https://github.com/O-MG/O.MG-Firmware/wiki/DuckyScript%E2%84%A2---Syntax-Guide). If you are looking for an explainer on what Keystroke Injection attacks are, and the basics of DuckyScript, Hak5 has a great rundown [here](https://docs.hak5.org/hak5-usb-rubber-ducky/ducky-script-basics/keystroke-injection).

By default, payloads use US keyboard layouts. If your target system is using a different layout, you can change the O.MG's layout with DUCKY_LANG at the top of the payload (Ex: `DUCKY_LANG FR`). We have 192 different layouts built in with a complete list in the help menu.

#### Example Payloads
We have included some basic Example Payloads in the Web UI, which are meant to give you a general idea on how to structure your own payloads. The example payloads can be found under the Help menu. There is also a public repository for OMG payloads here: [https://github.com/hak5/omg-payloads](https://github.com/hak5/omg-payloads). In the Hak5 / O.MG Discord Community, we also have channels for members to share tips and tricks around developing their own payloads. 

#### Executing Payloads
Payloads can be executed directly from the Web UI, just click run! You can also save and load payloads to the multiple slots inside the O.MG Device's flash storage. Additionally, the boot slot is a special payload slot that is executed every time the O.MG Device is powered on (which happens each time it is plugged into a USB port). Payloads will always transmit to the device connected to the O.MG's active end.

## Keylogger
If you have an O.MG Device with added keylogger functionality, the Web UI will display an additional tab for keylogging. To successfully keylog, you need to physically connect the O.MG Device between the keyboard you want to log and the device the keyboard is attached to: 

`Host Device > O.MG Device > Keyboard`

Keylogging with O.MG Cables was designed specifically for keyboards with detachable cables. The O.MG Adapter is designed for keyboards with permanent or detachable cables. In both cases this requires a physical, [full speed](https://en.wikipedia.org/wiki/USB#USB_1.x) keyboard to be attached. The speed of a keyboard can be verified by using unix tools like lsusb, `lsusb -vvv` or the Windows tool [USBview](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/usbview). The active end of the O.MG Cable has to be connected to the USB host, while the other end is connected to the physical keyboard. 

Most modern keyboards are Full Speed (12mbps) USB. We support capture of Full Speed USB keyboards. Keyboards that have been tested as working by the customer community include: Apple Magic Keyboard, Razer Blackwidow Lite (RZ03-0264), Microsoft Sculpt Ergo, Corsair K93 Wireless Entertainment Keyboard, Dierya DK63, Reddragon K588, Keychron K1, Keychron K6, E-YOOSA Super Scholar/Z-88, Fingerworks TouchStream MacNTouch, Drop CTRL Mechanical Keyboard, Brydge C-Type

## Mobile Payloads
Firstly, mobile payloads are "hard mode". You should familiarize yourself with payload creation and execution on desktop environments before you jump into mobile payloads. If you start with mobile payloads, you are going to have a very hard time. 

If your O.MG Device includes USB-C Smartphone & Tablet Keystroke Injection (O.MG Devices with an active USB-C connector), then deploying payloads against a smartphone or tablet is easy. Plug only the active USB-C end into a smartphone or tablet. No other steps are needed, the payload delivery will automatically work just like with host attacks. Check out the [video and payload for Android Reverse Shell](https://hak5.org/blogs/payloads/android-meterpreter-apk-install) if you are looking for ideas on how to experiment with mobile payloads. 

If you do not have an O.MG Device with an active USB-C end, or your target mobile device does not have a USB-C socket, you may be able to experiment with using an OTG adapter between the active end of the O.MG Device and your target device. Ex: For targeting devices with Lightning sockets, many users have found [this adapter](https://www.apple.com/shop/product/MK0W2AM/A/lightning-to-usb-3-camera-adapter) to work, but your results may vary. Elite model O.MG Devices typically have a larger chance of success for targeting mobile devices

## Directional Cable
The Directional O.MG Cable is different than the other O.MG Cables. Instead of being built for covert field deployments, the Directional O.MG Cable is designed for demos, training, and attacker deployed scenarios. Officially, there are 8 types of USB-C to USB-C cables a consumer can have. The O.MG C to C Directional cable is none of them! We exploit the Type C design specifications in a way that allows the cable's behavior to change depending on what direction you plug it in, unlike a "normal" C to C cable.

Example: Connect the active end to a host computer and the passive end to phone. Payloads will deliver to the host computer while the phone has a charge and data connection with the host. Now, unplug the O.MG Cable and plug just the active end into the phone, and now you can [deliver payloads to the phone](https://github.com/O-MG/O.MG-Firmware/wiki/#mobile-payloads) instead. 

As with all O.MG Cables, please follow the [guidelines and requirements for how to use the active end, power passthrough, and data passthrough.](https://github.com/O-MG/O.MG-Firmware/wiki#active-end-vs-passthrough-end)


***

# Support

If you have read all of the above and are still experiencing problems, please join the [Hak5 Discord](https://hak5.org/discord) to chat with the O.MG developers and customers who are familiar with the O.MG products. 

For initial setup and warranty related issues, use the [#omg-support channel](https://discord.gg/feRvhvx3Pd).

For general usage needs, use the [#omg-general-chat channel](https://discord.gg/Sw2pzaHT6N). 


***
<pre>










































</pre>

