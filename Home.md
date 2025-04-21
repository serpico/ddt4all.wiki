Welcome to the DDT4All wiki!

# Introduction

DDT4all is a DDT2000 clone to create/modify your own ECU parameters screens and connect to your vehicle with a cheap ELM327 cable.

# Recommended Hardware (tested so far)

* OBDLink SX (STN1110 chip)
* ELM327 USB (with original PIC18F25K80 chip)
* ELM327 Bluetooth (with original PIC18F25K80 chip)
* KW902 Bluetooth

# ELM327 Bluetooth adapter setup (tested with OBDLink MX+)
###  Linux
- In a terminal:

`bluetoothctl show`

Will display/print in the terminal your laptop Bluetooth controller's MAC address and settings such as:

```
Controller XX:XX:XX:XX:XX:XX (public)
Name:
Alias:
Class:
Powered: yes
Discoverable: yes
DiscoverableTimeout: 
Pairable: yes
```

`bluetoothctl scan on`

Will scan for discoverable Bluetooth devices, including your ELM327 Bluetooth adapter, some adapters have a physical switch that needs to be pressed to make it discoverable, you'll get an answer like this:

`loren ipsum`

Once you get the MAC address of your Bluetooth adapter, in our example `ZZ:ZZ:ZZ:ZZ:ZZ:ZZ`, run the following command in the terminal :

`bluetoothctl pair ZZ:ZZ:ZZ:ZZ:ZZ:ZZ`

then

`bluetoothctl connect ZZ:ZZ:ZZ:ZZ:ZZ:ZZ`

If you get the following answer:

`Failed to connect: org.bluez.Error.NotAvailable br-connection-profile-unavailable`

You need to create and map virtual device /dev/rfcomm0 to your Bluetooth adapter, as follows:

`sudo rfcomm bind /dev/rfcomm0 ZZ:ZZ:ZZ:ZZ:ZZ:ZZ`

Then you should be able to connect to your Bluetooth adapter using:

`bluetoothctl connect ZZ:ZZ:ZZ:ZZ:ZZ:ZZ`

Or your laptop's graphical Bluetooth Manager/applet.

After [launching ddt4all](https://github.com/cedricp/ddt4all?tab=readme-ov-file#how-to-launch-the-application-), select the **/dev/rfcomm0[n/a]** ELM port at the top of the startup screen

![Capture d’écran_2025-04-21_11-40-37](https://github.com/user-attachments/assets/c17467f3-aa86-4ee4-8661-9918211f20ce)


# Connection issues
* Linux : Check user rights to access serial port [Ubuntu](https://askubuntu.com/questions/58119/changing-permissions-on-serial-port)
* Windows :

