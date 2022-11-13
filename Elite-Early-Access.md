# Elite Early Access #
## Partition Editor ##
The Partition Editor allows you to re-allocate flash storage space to whichever features you expect to use most, and is available on every Plus and Elite device.
Note: the partition editor will erase and re-create any stored data on your device.

To access the Partition Editor, go to the Settings -> Debug menu, and click on the Partition Editor button.

This will let you choose the number of Payload Slots and their Size. Any remainder is allocated to the Keylogger.
The default layout is 7 Slots, and Medium Size.

If you wish to save larger payloads, simply increase the Size.

When you apply the change, your device will apply the new values and reboot.

## Air Gap Host Comms (Early Access) ##
Air Gap Host Comms (HIDX) is a bi-directional data transfer pathway using a USB control channel as a raw socket.
The O.MG Elite devices serve as a relay for said socket using its WiFi Radio to a "Catcher" server. 
Additional implementations that only rely on the WebUI are coming soon.

You can host the catcher server by installing the Go Programming Language via [https://go.dev/doc/install](https://go.dev/doc/install).
Next, download the Catcher server from: [/HIDX/Server - Go/server.go](https://github.com/O-MG/O.MG-Firmware/tree/beta/tools/HIDX/Server%20-%20Go/server.go)
Run the Catcher server via the command: go run server.go

This will create a service hosted on your computer. 
Note the "listening address" and "port number" displayed in your terminal.

Next, upgrade your O.MG Elite device to our Beta branch using Chrome and our [WebFlasher](https://o-mg.github.io/WebFlasher/).

Next, connect to the O.MG WebUI, open the Settings menu, Net menu, and scroll to the HIDX Settings section.
Enter the "HIDX Server Address" and "HIDX Port Number" that was displayed earlier in the "Catcher Server" step.
Click the slider for "Enable HIDX On Boot", and finally click the "Change Settings" button. 

The O.MG Device will reboot and apply the new settings.

Assuming the O.MG Device and Catcher Server have IP Connectivity between one another, at this point you should see an entry in the Catcher Server console for "Device Connected: <IP Address>:<Port Number>"

Finally, you will want to run the Stage1 payload for your Target OS.

On Windows, use the PowerShell version: [stage1.ps1](https://github.com/O-MG/O.MG-Firmware/tree/beta/tools/HIDX/Client%20-%20PowerShell/stage1.ps1)
On macOS or Linux, use the Python version: [usbtest.py](https://github.com/O-MG/O.MG-Firmware/tree/beta/tools/HIDX/Client%20-%20Python/usbtest.py)

Run the applicable script on the Target OS, and now the Target will be able to communicate with the HIDX socket.

In either script, you can call the "send" command to transfer data to the Catcher server.
Data is transferred in 64 Byte binary packets.a
On receipt, the Catcher server will print the output to the console.

## Command & Control - C2 (Early Access - Coming soon!) ##
Control your O.MG Devices from anywhere. Control a fleet of them if you need!

The latest Web UI on O.MG Devices have proven to be extremely powerful while also being very easy to use. But it requires that you connect your controlling device to the O.MG Device’s webserver. (either over an Access Point created by the O.MG Device, or on an existing wifi network where the O.MG Device is connected to). With C2, the O.MG Device can be configured to connect out to a C2 server. Your controlling device will then communicate directly with the C2 server, allowing you to control your O.MG Device from anywhere.

_Status: An initial proof of concept has been created for development. We will continue work on this after finishing our current dev cycle on the covert exfil feature. Once complete, we will have this integrated into Hak5 Cloud C² as well._
