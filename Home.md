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

```Discovery started
[CHG] Controller XX:XX:XX:XX:XX:XX Discovering: yes
[CHG] Device ZZ:ZZ:ZZ:ZZ:ZZ:ZZ RSSI: -50
[CHG] Device ZZ:ZZ:ZZ:ZZ:ZZ:ZZ TxPower: 8`
```

Once you get the MAC address of your Bluetooth adapter, in our example `ZZ:ZZ:ZZ:ZZ:ZZ:ZZ`, run the following command in the terminal :

`bluetoothctl pair ZZ:ZZ:ZZ:ZZ:ZZ:ZZ`

then

`bluetoothctl connect ZZ:ZZ:ZZ:ZZ:ZZ:ZZ`

If you get the following answer:

`Failed to connect: org.bluez.Error.NotAvailable br-connection-profile-unavailable`

You can start by creating and maping virtual device /dev/rfcomm0 to your Bluetooth adapter, as follows:

`sudo rfcomm bind /dev/rfcomm0 ZZ:ZZ:ZZ:ZZ:ZZ:ZZ`

Then you should be able to connect to your Bluetooth adapter using your laptop's graphical Bluetooth Manager/applet:

![bluetoothmanager_ok](https://github.com/user-attachments/assets/b88e72c8-ca12-4a83-ab77-6613e229fabe)


By right-clicking on the adapter in the graphical Bluetooth Manager's window and choosing **Serial Port**

![bluetoothmanager+menu_ok](https://github.com/user-attachments/assets/9d6e6165-0ee4-4349-94bc-46483a00cbb0)





Note: when using the command:

`bluetoothctl connect ZZ:ZZ:ZZ:ZZ:ZZ:ZZ`

You might still get an answer similar to:

```
Attempting to connect to ZZ:ZZ:ZZ:ZZ:ZZ:ZZ
[CHG] Device ZZ:ZZ:ZZ:ZZ:ZZ:ZZ ServicesResolved: yes
Failed to connect: org.bluez.Error.Failed br-connection-unknown
```
But still being able to connect to your adapter using graphical Bluetooth Manager/applet and using it with ddt4all.

After [launching ddt4all](https://github.com/cedricp/ddt4all?tab=readme-ov-file#how-to-launch-the-application-), select the **/dev/rfcomm0[n/a]** ELM port at the top of the startup screen

![Capture d’écran_2025-04-21_11-40-37](https://github.com/user-attachments/assets/c17467f3-aa86-4ee4-8661-9918211f20ce)


# Connection issues
* Linux : Check user rights to access serial port [Ubuntu](https://askubuntu.com/questions/58119/changing-permissions-on-serial-port)
* Windows :

# Working with screens
## Basic display settings within the User Interface
* On the right side of the top toolbar there's 2 buttons _Agrandir_ and _Diminuer_ to respectively increase and decrease the zoom level of the _Ecran_ tab 

![toptoolbar_focus_agrandir_dim](https://github.com/user-attachments/assets/55417ad6-c73f-4fc1-96d0-12cd04efe393)



* To leave more space in the UI to the _Ecran_ tab while you're visualizing the parameters you can collaspse one or several windows by right-cliking on the black-dotted icon located at the left of the toolbar and unticking them.

![toptoolbar_collapse_uncoll_windows](https://github.com/user-attachments/assets/4b98aecc-48c2-448c-a2aa-ba7e348a730b)

## Modifying a screen
### Basic screen configuration overwiew
* The different screens available are defined in a `.json.layout` file, for every ECU there's a `.json` and his associated `.json.layout` file

* On the left side, towards the bottom of the ddt4all's GUI main windows you'll find the Screen Window ( Fenêtre d'écran ), Categories are collapsed by default.

<img width="392" height="601" alt="Screen_window" src="https://github.com/user-attachments/assets/4e306efa-7bff-4ead-81e4-478c79c817c3" />

* When unfolded, through the black arrow heads, each Category available screens are shown

<img width="401" height="597" alt="Screen_window_unfolded" src="https://github.com/user-attachments/assets/e20281cc-0ac0-44e5-8fce-8217d4ba46f8" />



Inside a `.json.layout` Categories are defined a the bottom of the file, within the last 200 lines or so ( out of a ~ 30 thousand line's file )  using `"categories": {`


Each Screen is configured using `"presend": [],`



