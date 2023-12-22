# Info
For anyone getting a Device Calibration Error message when you first load the OMG Web UI, there are 2 possible scenarios causing this: 

1. You recently purchased the device and the calibration needs to be fixed. (Very rare, but it happens) If this is you, please jump in our [support channel](https://github.com/O-MG/O.MG-Firmware/wiki#support) for faster resolution so you do not have to wait weeks/months.

2. You bought the device before 2021 with v1 calibration. All pre-2021 devices require a calibration upgrade. For now, that upgrade is free! But it takes time as I manually create them in batches as time permits. 

# Fix
**ONLY DO THIS IF YOU ARE RECEIVING A CALIBRATION ERROR**

The solution for both of the above mentioned scenarios is easy. 

You just need to gather 5 pieces of info for each device:
1. **Device Model** (What connectors are on both ends, whether it has added keylogger or not, etc).
2. The **Hak5 order number**. (For me to tie it to a hardware batch number)
3. Approximate **date of purchase** (Should be in your order confirmation)
4. A **Hardware Profile**, which you can get by going to Settings > Support > generate hardware profile. It can sometimes take up to 40sec to build, so please be patient! When the hardware profile is presented, click "Save Message" to capture the output. 
5. **Frontend Log**, which is under Settings > Support > Download Frontend Log. 

IMPORTANT: A **desktop Chrome browser** will be required, and you will need to be using [the latest firmware](https://github.com/O-MG/O.MG-Firmware/wiki#flash-the-omg-cable).

IF YOU HAVE PROBLEMS GETTING THE REQUIRED INFO: Post in the [Support Channel](https://github.com/O-MG/O.MG-Firmware/wiki#support) and someone will help. Please note that upgrades for pre-2021 devices is a best effort exercise. 


# Submit Info
Please visit https://o.mg.lol/calibration.html to submit the information. 

### **The free upgrades are currently built manually. I try to do them in batch about once every 2-3 months, as time permits.** 
You can downgrade to the [v1 firmware](https://github.com/O-MG/O.MG-Firmware/releases/tag/v1.5.5) while waiting. Just make sure to upgrade again before applying the new calibrations when you receive them.

If you have multiple devices, just make a separate submission for each device. 



# v1 vs v2 Calibration

v1 devices are only capable of submitting small keystroke injection payloads. The keystroke speed is slow, wifi turns off during payload transmission, and in some conditions there can be keystroke errors. 

v2 calibration extends the payload capability significantly, while increasing the keystroke speed, removing keystroke errors, and keeping the wifi on during payload transmission. It is also a critical component for devices with additional advanced features like keylogging, as these operate at even higher speeds with more critical timing requirements. 

If you have one of the original v1 devices, the v2 upgrade will be a very noticeable performance boost. A lot of people suggested selling v2 as a new device, but we really appreciate all the support during that first year. So we spent several months building out a remote upgrade system. We have been manually building free upgrades since the start of 2021 as a way of saying thank you to the supporters. 

# Firmware compatibility with calibration version

v1 calibration is compatible only with v1 firmware, which can be found [here](https://github.com/O-MG/O.MG-Firmware/releases/tag/v1.5.5)

v2 calibration is compatible with v3, v2, and v1 firmware. The latest stable firmware will always be found [here](https://github.com/O-MG/O.MG-Firmware/wiki#flash-the-omg-device)


