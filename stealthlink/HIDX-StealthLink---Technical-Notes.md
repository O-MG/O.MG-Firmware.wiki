
# HIDX StealthLink - Technical Notes 


- [HIDX StealthLink - Technical Notes](#hidx-stealthlink---technical-notes)
  - [General](#general)
  - [Windows PowerShell](#windows-powershell)
    - [Message Sizes on Windows](#message-sizes-on-windows)
    - [Message Size](#message-size)
    - [Loops](#loops)
  - [Universal Shell](#universal-shell)
    - [\_read vs read](#_read-vs-read)
      - [\_read](#_read)
      - [read](#read)
    - [write](#write)

## General

Each HID Report is 8 bytes, as a full report is transmitted it will be relayed to the destination.  If a message is smaller than 8 bytes it may not immediately leave the buffer. To resolve this we add padding to messages at the end of each command:

For example `Get-ChildItem` must be split up like: 
```
[Get-Chil][dItem   ]
```
A total of 3 spaces are added to the end of the message. 
However a message that is shorter such as `pwd` must be padded as well:
```
pwd     
```
A total of 5 bytes are padded to the end of the message. When using on Linux `cat file.txt > /dev/hidraw0` this is not experienced. However on Windows PowerShell this is noticed and worked around, in the Python Universal implementation this is carried over to ensure consistency. 



## Windows PowerShell

### Message Sizes on Windows
This implementation utilizes a Windows Kernel binding via C# to connect. This has particular implementation limitations as the report sizes must be 32+1 or 64+1 bytes long. This is defined in the Windows HID API. In our case the rest of the message of each is empty. It is important to ensure these messages are properly read to ensure the null bytes aren't sent as messages using up processing time.

These messagesare then in turn split to report size chunks of 8 bytes which are recieved by the end listener. 

### Message Size

Each message the first byte is presently reserved and not used on the Windows PowerShell implenementation. If used messages become cut off. 

### Loops

Because we want to ensure messages come across properly there is a loop on incoming messages that ensures only ascii characters can come across. Many terminals insert or allow the insertion of unicode or other non-printables which can cause issues when interpreting as a command. This loop does slow down processing and can be removed if you ensure messages are clean on the client side. In these reference implementations both sides attempt to clean messages. 

## Universal Shell 

### _read vs read

In order to make it easier to understand different ways of processing USB data there are two functions used that split the logic. 

#### _read

Directly calls the `pyusb` read() function to read data out. Data from USB HID reports is dependent on the USB device and speed. By default the _read function has the following configurable options
- `buffer_limit` - The maximum amount of data to read in one loop (this must be a multiple of `report_size`) (e.g. if report size is 8, it must be 16, 32, .. 64).  By default this is 8 (meaning one report will be processed at a time, if this is higher the loop will attempt to read multiple times before giving up)
- `report_size` - variable determines the size of the report to read. For O.MG Devices its 8 bytes. -
- `timeout` -` determines how long to wait for data. The higher the timeout the more likely you will get data intact, if it is shorter the timeout will expire and data may not be read in time. While the O.MG Devices do not send data until it is read, if the host (e.g. Windows) OS reads the  data it could be lost. Setting this to at least 100ms (100) usually is good enough to ensure most data is read. By default this is 100 or 100ms.

In addition, _read() validates the data coming in. This tool is designed primarily for demonistrating shell capabilities as such it strips non-printable ASCII characters:

```python
for _r in rawdata:
    if 32 <= _r <= 126 or _r in [10]:
        procdata+=chr(_r).encode()
```

This is at the expense of time and additional data. For example this will not send archive data well beacuse the data is primarily non printable bytes! Keep this in mind when working on your own implementations.

Finally the _read() function provides additional logic for validating connectivity. This can be moved out but keeping it in the read allows us to more closely check for recoverable errors. 
For example a `USBTimeoutError` is recoverable, however a `USBError` generally isn't and after several tries causes the _read() function to give up. These are implementation specific and this is all built around `pyusb` and `libusb`

#### read

This function splits out the logic with data processing and allows it to be more compact. Most of the read() functions logic is focused around whether data has come in successfully and how much we want to retry to get that data. 

Higher retries means we can recover from more read errors. Sometimes `libusb` is unable to access a USB endpoint for a period of time (usually no more then a few seconds) which is higher then expected. The flexibility of the read() function allows us to increase retries without changing lots of code.

### write

Because writing is simpler then reading and validating data it does not need to be as complex. 
All data that comes into the write function is read in as a string of bytes. This is then split to the `buffer_limit` size which matches the desired USB HID report size. These are then stored in a Python list object to allow us to easily collect new messages while sending out data in an ordered fashion. 
