# StealthLink

HIDX StealthLink allows remote access & exfiltration of loot even on Air Gapped machines. This is accomplished by enumerating a raw HID channel on the target device, as opposed to a network interface or an external drive. 

The code supplied in these examples is meant to be used a reference. You should implement your own versions for production & operational needs. 

Select which mode you would like to explore:
  - **Remote Shell / Covert Proxy**
    - [Windows PowerShell Remote Shell](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Windows-PowerShell---Shell)
    - [Linux Remote Shell](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Linux---Shell)
    - [macOS Python Remote Shell](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---macOS-Python---Shell)
  - **Exfiltration to Flash**
    - [Windows PowerShell Flash Exfil](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Windows-PowerShell---File-Exfil)
    - [Windows Python Flash Exfil](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Windows-Python---File-Exfil)
  - Exfiltration to TCP
    - [Windows PowerShell TCP Exfil](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Windows-PowerShell---TCP-Exfil)
    - [Windows Python TCP Exfil](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Windows-Python---TCP-Exfil)
  - [Technical Notes](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Technical-Notes)
  - [Troubleshooting](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-StealthLink---Troubleshooting)

Note: The "Universal" Python reference implementation provides both exfil and shell capabilities for customers looking to build capabilities cross platform. 