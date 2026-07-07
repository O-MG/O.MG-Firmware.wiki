# Intro
O.MG Cable is available at [https://hak5.org/omg](https://hak5.org/omg)

All versions of the O.MG Cable, O.MG Adapter, O.MG UnBlocker, and the O.MG Plug are supported with our new universal firmware flasher. 

O.MG Devices are shipped "deactivated" to comply with regulations. An O.MG Programmer is used to activate them. 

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
   * The active end must be connected to a 5v (max) charge source for passthrough charging to work.
   * USB hosts are intended to be the charge source. However, advanced scenarios can utilize battery/wall charge sources as long as they output a fixed 5v. USB-PD is the only variable voltage charge protocol supported (USB-PD negotiation will be limited to 5v). 
   * Failure to follow the above requirements will risk damage to the O.MG Device and any connected devices.
*  Capacity: 8 payload slots of Basic, Customizable up to 200 payloads for Plus & Elite models. ~650,000 keystrokes of storage (for models with Keylogger). 
*  Keylogging Support: Full Speed USB keyboards. (Full Speed USB = 12 Mbps) Details & tested keyboards are listed [here](https://github.com/O-MG/O.MG-Firmware/wiki/Keylogger)




# Setup - Easy Method
O.MG Devices requires an initial firmware installation. After that, all controls happen inside the Web UI. The Web UI also includes documentation for payload syntax.

Just go to the [O.MG Web Flasher](https://o-mg.github.io/WebFlasher/) and follow the directions on screen. If you get stuck on any step, click the help buttons.

The final page will remind you that the default network is SSID: O.MG Pass: 12345678

Browser Support: The Web Flasher only works with browsers that [support web-serial](https://caniuse.com/web-serial) such as Chrome.

Drivers: Some operating systems (especially Windows) may require you to install [CP2102 divers](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers) to be able to find the O.MG Programmer.

If the O.MG Web Flasher is not working for you, or you would like more control, please use the [Python Flasher in our Advanced Setup Page](https://github.com/O-MG/O.MG-Firmware/wiki/Advanced-Flasher).

# Setup - Advanced Method
This advanced method is meant to be for more experienced users who want to have more control over their devices during firmware flashing. The Python Flasher allows fully offline flashing of firmware, ability to customize the wifi settings while flashing, bulk flashing, creating backups, and factory resets.

[Advanced Flashing Instructions](https://github.com/O-MG/O.MG-Firmware/wiki/Advanced-Flasher) 

***

# Connect to the O.MG Web UI
After flashing firmware, unplug the O.MG Device from the programmer and plug the active end into a USB port on a USB Host device. (Ex: For * to A devices, the active end is the Type A connector. For * to C devices, the active end is the Type C connector). 

Then connect your controlling device (ex: your phone, or a laptop) to the O.MG's wireless network (Default SSID: O.MG, PASS: 12345678), wait for your device to get an IP, and then browse to the O.MG's IP address: http://192.168.4.1 

Note: You can change the SSID, Password, and toggle between AP Mode & Station Mode (AP vs WiFi Client) using the settings menu in the Web UI. If you would like to configure this during flashing, you can use the [python flasher](https://github.com/O-MG/O.MG-Firmware/wiki/Advanced-Flasher). 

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
    - [Linux TCP Exfil](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Linux---Exfil)


# Understanding the Hardware

## Active End vs Passthrough End
Connect this end to your target device. Payloads deliver from this end to the device it is connected to. You will also connect this end to the O.MG Programmer when loading firmware. 

Charging Passthrough: Devices connected to the Passthrough End will charge when the Active End is connected to a USB Host. The Active End is what "pulls" power from a power source and passes it to the Passthrough End. By design, USB hosts are intended to be the power source. Advanced use-cases can utilize battery/wall charge sources ONLY if ALL [power requirements](https://github.com/O-MG/O.MG-Firmware/wiki/#specs) are satisfied. Failure to follow the above will risk damage to the O.MG Cable and devices that are attached.

Data Passthrough: USB 2.0 (480mps) data transfer is active when payloads are not being transmitted. The Active End should be connected to a USB Host for data passthrough functionality. In this configuration, the USB Host will be able to communicate with a USB Device that is attached to the Passthrough End.

## C to C Cables
USB-C to USB-C O.MG Cables are directional, like all the other O.MG Cables. This means one end is the Active End and the other end is the Passive End. Depending on the specific model you selected, the active end of C to C cables will either be marked with a logo, or it will be identified with a removable clip. An O.MG Programmer's "OMG" light can also be used to identify the active end.

As with all O.MG Cables, please follow the [guidelines and requirements for how to use the active end, power passthrough, and data passthrough.](https://github.com/O-MG/O.MG-Firmware/wiki#active-end-vs-passthrough-end)

***

# Support

If you have read all of the above and are still experiencing problems, please join the [Hak5 Discord](https://hak5.org/discord) to chat with the O.MG developers and customers who are familiar with the O.MG products. 

For initial setup and warranty related issues, open a private ticket in the [#omg-support channel](https://discord.gg/feRvhvx3Pd).

For general usage needs, use the [#omg-general-chat channel](https://discord.gg/Sw2pzaHT6N). 


***
<pre>










































</pre>

