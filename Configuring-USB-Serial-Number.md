# Configuring USB Serial Number

It is often desirable to connect multiple uBlox GNSS modules to a single computer over USB (enumerating as multiple serial UART devices). When connecting multiple GNSS modules to a computer, the computer must be able to distinguish which serial UART device belongs to which physical GNSS module, e.g. if I have a GNSS module on the left and right sides of my vehicle, I want to know which data streams are coming from which physical GNSS modules. This is not handled automatically, since most operating systems assign a COM port (COM0, COM1, COM2, etc.) to each serial device in the order they are connected to the computer (a user-friendly process, but not an automation-friendly process). A solution to this problem is to assign a persistent symbolic name that is tied to the _serial number_ of the serial UART device that is known apriori (note: I just used the word "serial" in two different contexts; "serial number" refers to a manufactuer serial number, and "serial UART" refers to the serial communication method). [This process is described in detail in this walkthrough.](https://github.com/brennanyama/RobotOperatingSystem/wiki/Assigning-persistent-symbolic-names-for-USB-serial-devices-in-Linux/)

The process of assigning persistent symbolic names only works if the serial UART device actually has a serial number to begin with. Interestingly, uBlox GNSS modules _do not_ have assigned serial numbers from the factory; however, it is possible for us to assign serial numbers manually using the u-center software. This walkthrough describes this process.

# 1. Determine whether or not your GNSS module already has an assigned serial number

* As already discussed, uBlox modules from the factory (or from a fresh factory firmware update) do not have an assigned serial number, so it is unlikely that your GNSS module already has a set serial number, but it is good practice to check first.
* We assume you already have u-center installed and are connected to the GNSS module.

## 1.1. View GNSS serial number using `UBX-CFG-USB`

* First open Configuration View (View > Configuration View OR Ctrl+F9), then click on "USB (Universal Serial Bus)".

<details><summary>You should be presented with this screen. </summary><ul>
<img src="https://github.com/brennanyama/UBloxUCenter/blob/main/Documentation/Images/20211201_uCenterUbxCfgUsbSerialNumber.png" width="600" class="centerImage">
</ul></details>

* Note how the "Serial Number" field is blank. Although it may look like you can edit the Serial Number field on this sceen, you cannot.

## 1.2. Get GNSS serial number using `UBX-CFG-VALGET`

* Alternatively, you can also extract the serial number using `VALGET`. Open Configuration View (View > Configuration View OR Ctrl+F9), then click on "VALGET (Get Configuration Item Values)".
* Under the "Group" dropdown select "CFG-USB", and under the "Key Name" dropdown select "CFG-USB-SERIAL_NO_STR0" (the "Key ID" and "Type" fields should autofill). Finally click "Add to List".
* Then go back to the "Key Name" dropdown and select "CFG-USB-SERIAL_NO_STR1", "CFG-USB-SERIAL_NO_STR2", and "CFG-USB-SERIAL_NO_STR3", remembering to click "Add to List" after each selection. You should now have four different Key Names listed under "Configuration item values to get...".
* Next under the "Get from layer" dropdown, select "Flash".
* Finally click the "Send" button at the bottom left of your Configuration View window to send the get command. 

<details><summary>You should be presented with this screen.</summary><ul>
<img src="https://github.com/brennanyama/UBloxUCenter/blob/main/Documentation/Images/20211201_uCenterUbxCfgValgetCfgUsbSerialNoStr0.png" width="600" class="centerImage">
</ul></details>

* If your GNSS module does not have an assigned serial number, the "Value" of all of these fields should remain blank ("-") as pictured.

# 2. Changing the GNSS serial number using `UBX-CFG-VALSET`

* In section 1.2., we retrieved the serial number using `UBX-CFG-VALGET`; similarly, we can _set_ a different serial number using `UBX-CFG-VALSET`.
* First, decide on your serial number; it can be a maximum of 32 ASCII characters. We recommend a simple short name like `b01` (for base station 01), or `r05` (for rover 05), etc. First, convert your ASCII string to a hexidemial representation, e.g. `b01` in ASCII converts to `0x62` `0x30` `0x31` in hex.
* Open Configuration View (View > Configuration View OR Ctrl+F9), then click on "VALSET (Set Configuration Item Values)". Under the "Group" dropdown select "CFG-USB", and under the "Key Name" dropdown select "CFG-USB-SERIAL_NO_STR0" (the "Key ID" and "Type" fields should autofill). Click "Add to List".
* Click on "CFG-USB-SERIAL_NO_STR0" line on the "Configuration item values to set" list; a new field for "Value" should appear underneath the list. Leave the "Set/clear bits" dropdown as-is and edit the "Value (hex)" field to reflect the desired serial name expressed as hex _in reverse order_, e.g. `b01` should be `313062`.
* Under the "Set value in layers" field, check "Flash", "BBR", and "RAM". Leave the "Transaction" field as "No Transaction".
* Finally click the "Send" button at the bottom left of your Configuration View window to send the get command.

<details><summary>You should be presented with this screen.</summary><ul>
<img src="https://github.com/brennanyama/UBloxUCenter/blob/main/Documentation/Images/20211201_uCenterUbxCfgValsetUsbSerialNoStr0.png" width="600" class="centerImage">
</ul></details>

* If your desired serial number is less than 8 ASCII digits, you only need to set "CFG-USB-SERIAL_NO_STR0", but if is longer than than 8 ASCII digits, then you also want to add "CFG-USB-SERIAL_NO_STR1", "CFG-USB-SERIAL_NO_STR2", and "CFG-USB-SERIAL_NO_STR3" to the "Configuration item values to set" list and edit them as appropriate. 
* You can check that the serial number was sucessfully changed using steps 1.1 or 1.2.

