# Intro
All versions of the O.MG Cable, O.MG Adapter, and the O.MG Plug are supported with our new universal v2 firmware flasher. 

O.MG Cable is available at [https://hak5.org/omg](https://hak5.org/omg)

# Specs:
*  Interface: USB
*  Radio: 802.11b/g/n (2.4GHz) 
*  Power:
   * Voltage: 5v (+/- 0.5v)
   * Current: 500mA (or higher) 
*  Payload: Keystroke Injection transmitted via the active end of the cable/adapter.
*  Payload Syntax: DuckyScript, with enhancements to support extra O.MG capabilities.
*  Passthrough data speed (for O.MG Cable & O.MG Adapter): USB 2.0 (480mbps) when active end is connected to a USB host.
*  Passthrough charging (for O.MG Cable & O.MG Adapter): 
   * The active end must be connected to a 5v (max) charge source source for passthrough charging to work.
   * USB hosts are intended to be the charge source. However, advanced scenarios can utilize battery/wall charge sources as long as they output a fixed 5v. USB-PD is the only variable voltage charge protocol supported (USB-PD negotiation will be limited to 5v). 
   * Failure to follow the above requirements will risk damage to the O.MG Device and any connected devices.
*  Capacity: ~650,000 keystrokes of storage (for models with Keylogger)
*  Keylogging Support: USB Full Speed keyboards. (Full Speed USB = 12 Mbps) Details & tested keyboards are listed [here](https://github.com/O-MG/O.MG-Firmware/wiki/Keylogger)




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

# Features

Your O.MG Device has many features. Click the relevant documentation to explore. ***Please note:** some features are only available for specific O.MG models.*
- [Payloads](https://github.com/O-MG/O.MG-Firmware/wiki/Payloads)
  - [Keystroke Injection](https://github.com/O-MG/O.MG-Firmware/wiki/Payloads#keystroke-injection)
  - [Example Payloads](https://github.com/O-MG/O.MG-Firmware/wiki/Payloads#example-payloads)
  - [Executing Payloads](https://github.com/O-MG/O.MG-Firmware/wiki/Payloads#executing-payloads)
  - [USB Overclock](https://github.com/O-MG/O.MG-Firmware/wiki/Payloads#usb-overclock)
  - [Mobile Payloads](https://github.com/O-MG/O.MG-Firmware/wiki/Payloads#mobile-payloads)
- [Geofencing](https://github.com/O-MG/O.MG-Firmware/wiki/Geofencing)
- [Self-Destruct](https://github.com/O-MG/O.MG-Firmware/wiki/Self%E2%80%90Destruct)
- [Keymap Viewer](https://github.com/O-MG/O.MG-Firmware/wiki/Keymap-Viewer)
- [Keylogger](https://github.com/O-MG/O.MG-Firmware/wiki/Keylogger)
- [Partition Editor](https://github.com/O-MG/O.MG-Firmware/wiki/Partition-Editor)
- [C2](https://github.com/O-MG/O.MG-Firmware/wiki/C2)
- [HIDX StealthLink](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink)
  - **Remote Shell / Covert Proxy**
    - [Windows PowerShell Remote Shell](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Windows-PowerShell---Shell)
    - [Linux Remote Shell](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Linux---Shell)
    - [macOS Python Remote Shell](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---macOS-Python---Shell)
  - **Exfiltration to TCP**
    - [Windows PowerShell TCP Exfil](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Windows-PowerShell---TCP-Exfil)
    - [macOS Python TCP Exfil](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---macOS-Python---Shell)
    - [Linux TCP Exfil](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Windows-PowerShell---TCP-Exfil)


# Understanding the Hardware

## Active End vs Passthrough End
The active end transmits payloads to the device it is plugged into. The active end is also the end you connect to the O.MG Programmer when flashing your O.MG Device.

You will select the active end while adding the cable to your cart during purchase. For USB-A to * cables, the active end is the USB-A connector. For USB-C to * cables the active end is the USB-C connector. The Directional C to C cable has the active end of the cable marked with a USB logo. For O.MG Adapter, the active side is the USB-C connector.

Charging Passthrough: The active end is what "pulls" power from a power source and passes it to the passthrough end. By design, USB hosts are intended to be the power source. Advanced use-cases can utilize battery/wall charge sources ONLY if ALL [power requirements](https://github.com/O-MG/O.MG-Firmware/wiki/#specs) are satisfied. Failure to follow the above will risk damage to the O.MG Cable and devices that are attached.

Data Passthrough: USB 2.0 (480mps) data transfer is active when payloads are not being transmitted. The active end should connect to the USB Host.

## Directional Cable
The Directional O.MG Cable is different than the other O.MG Cables. Instead of being built for covert field deployments, the Directional O.MG Cable is designed for demos, training, and attacker deployed scenarios. Officially, there are 8 types of USB-C to USB-C cables a consumer can have. The O.MG C to C Directional cable is none of them! We exploit the Type C design specifications in a way that allows the cable's behavior to change depending on what direction you plug it in, unlike a "normal" C to C cable.

Example: Connect the active end to a host computer and the passive end to phone. Payloads will deliver to the host computer while the phone has a charge and data connection with the host. Now, unplug the O.MG Cable and plug just the active end into the phone, and now you can [deliver payloads to the phone](https://github.com/O-MG/O.MG-Firmware/wiki/Payloads#mobile-payloads) instead. 

As with all O.MG Cables, please follow the [guidelines and requirements for how to use the active end, power passthrough, and data passthrough.](https://github.com/O-MG/O.MG-Firmware/wiki#active-end-vs-passthrough-end)

***

# Support

If you have read all of the above and are still experiencing problems, please join the [Hak5 Discord](https://hak5.org/discord) to chat with the O.MG developers and customers who are familiar with the O.MG products. 

For initial setup and warranty related issues, open a private ticket in the [#omg-support channel](https://discord.gg/feRvhvx3Pd).

For general usage needs, use the [#omg-general-chat channel](https://discord.gg/Sw2pzaHT6N). 


***
<pre>










































</pre>

