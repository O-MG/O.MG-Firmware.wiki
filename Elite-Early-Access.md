# Elite Early Access #
This page contains status and instructions for the Elite features. All of these features require that you flash v3, which can be selected in the Web Flasher. Discussion, testing, and latest info around these features will happen inside the #beta-firmware-testing channel on our [discord](https://hak5.org/discord). 

- Elite Features:
  * [Partition Editor](#partition-editor) (increase payload slot count/size) 
  * [HIDX Stealth Link](#hidx-stealth-link)
    - [Covert Exfiltration To Flash](#covert-exfiltration-to-flash)
    - [Covert Proxy](#covert-proxy) (ex: remote shell)
  * [C2](#c2)

# Partition Editor #
The Partition Editor allows you to re-allocate flash storage space to whichever features you expect to use most, and is available on every Plus and Elite device.
Note: the partition editor will erase and re-create any stored data on your device.

To access the Partition Editor, go to the [Settings] -> [General] menu, and click on the Partition Editor button.

This will let you choose the number of Payload Slots and their Size, as also to size of the storage allocated for the exfiltration via HIDX Stealth Link. Any remainder is allocated to the Keylogger.
The default layout currently is set to 50 Slots, and Medium Size.

If you wish to save larger payloads, simply increase the Size.

When you apply the change, your device will apply the new values and reboot.

# HIDX Stealth Link #
HIDX Stealth Link allows remote access & exfiltration of loot even on Air Gapped machines. And it works without a network interface or external drive shown to the target host. It is accomplished over a covert USB HID channel. 

Select which mode you would like to explore: 
* [Covert Exfiltration To Flash](#covert-exfiltration-to-flash)
* [Covert Proxy](#covert-proxy) (ex: remote shell)

## Covert Exfiltration To Flash
Using the USB control channel to accept data from the target host, the O.MG Elite device will write the received data to its internal storage.
Received data can be stored onto the OMG device itself or you can use the OMG device as a proxy to relay received information to a waiting listener.

To configure HIDX - Covert Exfil, you have to browse your OMG devices web interface: 
### HIDX to File
- For storing exfiltrated data on your OMG device, use the WebUI to run the partition editor, under [SETTINGS] -> [GENERAL] -> [PARTITION EDITOR] and choose a file size for the "hidxfile". 

![HIDX partition](https://imgur.com/VRvOXqc.png)

Then navigate to the SETTINGS' USB tab, scroll down to the bottom and enable "HIDX file".

![HIDX file](https://imgur.com/cM7S9Qp.png)

Exfiltrated data will now be saved onto the OMG devices flash storage and can be retreived via the [Download HIDX File] button.

After you have configured HIDX to your need, exfiltrating data is easy and straight forward, find examples for different Operating Systems below:
- **Linux**: For Unix based systems, refer to the instructions on using commands to utilize Covert Exfiltration to exfiltrate data, [`Linux: Covert Exfiltration`](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-Stealth-Link:-Linux#linux-covert-exfiltration)
- **Windows**: For Windows, refer to the instructions on using the PoC script via Powershell, [`Windows: Covert Exfiltration`](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-Stealth-Link-%E2%80%90-Windows#windows-covert-exfiltration)


## Covert Proxy
Using the USB control channel to accept data from the target host, the O.MG Elite device will relay the data over it's wifi radio to a connected "Catcher" server. This can be operated to allow the "catcher" to transfer data to/from the target host. 

A great example of this is to use this proxy for remote shell access. Right now as part of Early Access, Linux and Windows systems are supported as part of our reference implementations. Other operating systems might be coming later, however any operating system that supports raw HID access from the operating can be supported. 

Please note due to limitations of the USB Specification, the maximum size of a packet sent over the Air Gap Comms system is 64 bytes at this time. Keep below that size to ensure you do not cause a reset on the USB Bus. The real world transfer speed will depend heavily on the target host, the specific proxy tooling, and the ongoing progress of our firmware. 

### Configure HIDX for proxy 
If you want to use the OMG device as a proxy for exfiltrated data, open up [SETTINGS] and navigate to the bottom of the [USB] tab. Configure HIDX with an IP-address and port the OMG device can connect to and start "HIDX TCP" by toggleing the switch. For the best experience, you may want to enable HIDX on boot aswell.

![HIDX menu](https://imgur.com/fxaRJqF.png)

Afterwards, data can be received via the listening host. Any language or tool that supports a listening TCP socket can be used with the OMG device. The easiest example is utilizing nc (netcat) to create a persistent listener to receive the relayed data: ```nc -kvl 0.0.0.0 1234```, but you may want to use our listener for the best experience:[`Universal Python listener`](https://github.com/O-MG/O.MG-Firmware/blob/beta/tools/HIDX/python/universal-hidxcli.py)

You can start the python listener on your receiving host with the port you defined above. This will create a network connection between your host and the O.MG Elite device: `python3 universal-hidxcli.py <host> <port>`

![Py listener](https://imgur.com/MAuYxAn.png)

_The message above refers to the O.MG device successfully connecting to the python listener_


To demonstrate the PoCs power, Covert Proxy was utilized to gain remote access to systems, not requiring them to have a network connection:

- **Windows**: As an example of the Covert Proxies' capabilities, a bidirectional, powershell like connection was achieved, using the [`win-hidshell.ps1 PoC`](https://github.com/O-MG/O.MG-Firmware/blob/beta/tools/HIDX/powershell/win-hidshell.ps1). For instructions on this PoC, visit the instruction-page:[`Windows: Covert Proxy`](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-Stealth-Link-%E2%80%90-Windows#windows-covert-proxy)
- **Linux**: For Linux systems, instructions on how to utilize a PoC to gain remote access, can be found here: [`Linux: Covert Proxy`](https://github.com/O-MG/O.MG-Firmware/wiki/HIDX-Stealth-Link:-Linux#linux-covert-proxy)

# C2 #
Control your O.MG Devices from anywhere. Control a fleet of them if you need!

The latest Web UI on O.MG Devices have proven to be extremely powerful while also being very easy to use. But it requires that you connect your controlling device to the O.MG Device’s webserver. (either over an Access Point created by the O.MG Device, or on an existing wifi network where the O.MG Device is connected to). With C2, the O.MG Device can be configured to connect out to a C2 server. Your controlling device will then communicate directly with the C2 server, allowing you to control your O.MG Device from anywhere.
The O.MG C2 Server is available as a Stand-Alone Beta, and will later be added to Hak5's CloudC2 Server.

## Overview C2 ##
The O.MG C2 Server acts as an asynchronous relay, where the AdminUI will leave commands for the O.MG Elite device to later retrieve on its next poll, where it will also respond with the command output.

This means that traffic is **NOT** real-time as you may be familiar with from StandAlone mode. Messages will process as fast or as slow as you configure under the Poll Intervals, explained in greater detail below.

While data is sent over HTTP, it is encrypted using MonoCypher. This was chosen to ensure the data would be encrypted, while also more likely to work within networks that may contain packet inspection or content filtering. After all, the traffic will appear inspectable.

You should ideally restrict C2Admin to a private network, and only open C2Server to the public internet. You can do this via a firewall rule, Nginx reverse proxy, etc.

### Requirements ###
- To run the O.MG C2 Server, you will need **python3** installed on your computer. See: https://www.python.org/downloads/
- You may also need to install **pymonocypher** via pip. To do that, you can run the following command: ```pip3 install pymonocypher```
- Depending on your Host, open the required ports in your Firewall configuration (Default: 8080 & 8000)

## Instructions ##
- Download the c2server folder from our GitHub O.MG-Firmware Repo: https://github.com/O-MG/O.MG-Firmware/tree/beta/c2server. (_Note where you've downloaded it, and where you wish to run from._)

- Open your Terminal, navigate to the downloaded c2server folder (_probably: ~/Downloads/c2server_) And then run the following command to provision a new O.MG Elite Device: ```python3 c2server.py provision```
  - **cableName** = An alias for you to easily identify diffrent devices. 
  - **slowInterval** = How often the O.MG Device should connect to C2Server to see if there are any queued commands waiting to run. Time is measured in Seconds between 1 and 2600000 (approx: 1 month). 
  - **fastInterval** = How often the O.MG Device should connect to the C2Server to continue executing queued commands when data is waiting. Time is measured in Seconds between 1 and 600 (10 minutes). 
  - **connectInterval** = How often the O.MG Device should connect to the C2Server to try completing provisioning. Time is measured in Seconds between 1 and 2600000 (approx: 1 month).

Example: ```python3 ./c2server.py provision cableOne 60 1 600```
This example will run a normal polling check every 60 seconds, and then on the next check, if there is data waiting, will check in every second until the backlog has been cleared. If unable to connect to the C2 Server, it will back off for 10 minutes and then try again.
You will be given a Provision-File, which will look something like this:

![C2 provision](https://i.imgur.com/L86W9kX.png)

Copy the content without including the header, so your configuration string will look like this:
```host_pk = 02b81b0ebc514c3d6d6236c6c3d4e8bdfa72c2fd64bd4e7c4d281d69d6b88e6d,host_url = 192.168.50.107,host_port = 8000,host_path = "",client_id = 894703,client_sk = 9f68355f14968d70bdcda1be6a14e72cf8a9c66782bdbf3fadf70a44819a3f92,poll_rate = 30,fast_rate = 5```

The given Provision-String needs to be copy/pasted into the Cable's WebUI under [SETTINGS] -> [NET] -> C2 Config

![C2 config](https://i.imgur.com/ImsCzt2.png)

Press the [Change Settings] button to Apply.

If you have multiple devices you wish to provision at once, you can append them to the provision command. Example: ```python3 ./c2server.py provision cableOne 60 2 60 cableTwo 30 5 300 cableThree 15 15 600```

Once you have completed provisioning, start the server via the command: ```python3 ./c2server.py```

![C2 start](https://i.imgur.com/vNpxAXY.png)

Default Ports: C2Server: 8000 C2Admin: 8080

Once the server is running, just open your browser and connect to your bound IP Address at port 8080. Example: http://192.168.1.107:8080/

## User Interface ## 
In general, the user interface matches the frontend of the OMG Elite device like you already know it. The main differences are the [Queue] tab as also the device selection.

In the Top-Left of the Header Bar, you are able to select the device you want to control, these are named after the identifiers you used while provisioning. The name of the device you are currently in control of acts as a button. When pressed, it will let you select which provisioned device you wish to administer.

![C2 device_select](https://imgur.com/HXfhxJm.png)

The other main difference is the [Queue] tab. Selecting this tab allows you to send commands directly, checking the command queue and different C2 specfic options.

![C2 queuetab](https://i.imgur.com/IesEl8v.png)

Otherwise, the C2 Frontend behaves pretty much the same like it does on the OMG Elite device.