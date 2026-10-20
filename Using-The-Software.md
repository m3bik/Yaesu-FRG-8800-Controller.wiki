# Connection and Power

In this section the COM connection and radio power is controlled.

**COM port** – Select the COM port your radio is connected to

**Connect / Disconnect** – Option to Connect or Disconnect the COM port connection

**Power ON** – Once the COM is connected use this button to power the connection.

**Power OFF** – Powers off the radio connection.

For the software to work you need the COM to be connected (shows green) and the Power to be on (shows green)

<img width="1058" height="73" alt="power" src="https://github.com/user-attachments/assets/3936400d-65bc-4d53-8655-a52c289928c4" />

# EiBi Station Lookup and Memory Information

There is two parts to this lookup.   On the top we have the EiBi online lookup and on the bottom we have the memory channel lookup.

**EiBi Online Lookup**

The EiBi Online Lookup feature links to the EiBi shortwave schedule database, which is one of the most comprehensive and frequently updated schedules for shortwave broadcast stations.   The schedule file is updated and saved locally to your application data folder (%LocalAppData%\FRG8800Controller\eibi.csv) so the software can look up stations even when you don't have an active internet connection.
As you tune the receiver in the software the controller automatically cross-references the frequency against the loaded database.  If a match is found, the EiBi Online Database status label updates in real-time to display station details.

The EiBi and other online databases don’t display the country of origin and language in a understandable format, there is two spreadsheets included which get cross referenced and read by the software so they can be converted into a readable format as shown in the example below.

<img width="731" height="106" alt="freq display" src="https://github.com/user-attachments/assets/35c96e25-c3bf-41a2-a5ae-0c80334ff8f6" />

**Memory Channel**

The Memory Channel Status display provides live feedback on whether your receiver is currently tuned into a saved memory channel.  

When you use the Memory Manager and double-click or select "Tune to Selected" on a memory channel, the application tunes your radio to that specific frequency and mode. The status label instantly updates to show you are operating from a memory slot, displaying the details you have stored in the memory option, alongside what EiBi knows.

# Receiver Control

**Keypad**

On the left is a keypad with numbers 0-9 and a . option alongside the MHz or kHz option with a clear readout option.  You can input a frequency here by pressing the buttons such as 14.1234 and then press MHz which will take you to that frequency.  If you make a mistake you can press “Clear readout” button to remove what you typed.

<img width="1036" height="240" alt="keypad" src="https://github.com/user-attachments/assets/9bcdf48f-1951-4564-a652-a4d8edfe1865" />

**Step Up and Step Down**

This provides you with a manual tuning option.

**Frequency (MHz) and Set Frequency**

Here you can manually type the frequency you wish to go to, then press the “Set Frequency” button to take you to the frequency. 

**Mode Selection**

Here you can select your required mode, once selected the button will turn blue to indicate what mode is selected.

**Frequency Scan**

The Frequency Scan (step-and-dwell) feature allows you to automate scanning across a specific range of frequencies using your connected receiver.
You configure a Start frequency, an End frequency, an incremental Step size, and a Speed (Slow, Normal, Fast).  When the scan reaches the end frequency, it automatically loops back around to the start frequency. You can halt the process at any time by clicking "Stop scan". Remember to set the required mode (AM, FM etc) before you start a scan.

Note : Due to limitations with the radio it can not stop when a frequency is found. 

<img width="738" height="74" alt="freq-scan" src="https://github.com/user-attachments/assets/e9adfd0a-e116-4e7b-a20e-f92181ed6063" />

The default step rate is 0.0250

# Memory Management

The memory management feature allows you to save frequencies and modes into custom or default groups (like General or Ham radio etc) complete with station names and notes. Through the Memory Manager window, you can organize frequencies by group, search, edit, delete, and instantly tune your receiver to them. Additionally, it supports importing frequency lists and exporting selected memory groups to CSV files for backup or sharing.

**Save Current Frequency**

Opens a dialog allowing you to save the current frequency specifying its target group, frequency in MHz, station name, and notes.

**Import**

Lets you select a CSV file to bulk-import frequency channels directly into a chosen target memory group.  

Below is an example CSV file, the Notes field is not mandatory.

<img width="537" height="106" alt="sample-csv-import" src="https://github.com/user-attachments/assets/aae27301-9f1f-4f87-8632-fb8f8df14ed9" />

Under the “Mode” field if your entry just says “AM” it will import this as “AM Narrow”, if your entry says “FM” it will import this as “FM Narrow” and if your import says “CW” it will import this as “CW Wide”

**Export**

Allows you to save your currently selected memory group (or all memories) out to a CSV file for backup or sharing.

**Edit Selected**

Opens a dialog box for the currently highlighted memory channel or group, letting you update and change any required details.

**Delete**

Prompts you for confirmation and then removes the currently selected group or memory channel from the database.

**Tune to Selected**

Tunes to the selected frequency and mode of the highlighted memory channel.

**New Group (located on the left panel)**

Opens a prompt allowing you to create a brand-new custom memory group.

<img width="994" height="462" alt="memory-manager" src="https://github.com/user-attachments/assets/83447301-4a2a-4573-9c84-08ce6ce5d87e" />

Note : These memory’s are saved local to your PC and not to your Yaesu radio.

# Popular Bands

The Popular Bands buttons provide a row of quick-access shortcut buttons pre-programmed with standard amateur radio bands and broadcast frequencies.  The default layout features shortcuts for LW, MW, popular amateur shortwave bands (160m, 80m, 60m, 40m, 30m, 20m, 10m), Airband and the 2m VHF band.

Clicking any band button (such as 40m, 20m) instantly takes your receiver to that band's standard calling/operating frequency and automatically sets the correct default modulation mode

For VHF bands like Air (118 MHz) or 2m (144 MHz), the software automatically checks if your VHF Converter Board option is enabled under Options, showing a warning message if you try to tune there without the required hardware or the option is not enabled.

# VHF Converter Board

The Yaesu FRG-8800 has an option to add a VHF converter board which allows you access 118–174 MHz.  If you have this board installed in your radio click “Options” and select “Enable VHF Converter Board” this should then show green on the top bar this will now allow you to tune to frequencies in the 118–174 MHz range.

<img width="1058" height="73" alt="power" src="https://github.com/user-attachments/assets/47152219-4055-48ea-8de1-668d04ecca1e" />

Once you enable this board in the software settings, it will remember this option for future use. 

# Theme

From the “Options” menu there is a “Theme” option, from this you can select a light or dark theme.  Whichever is selected will be saved for future use.   The default theme is light.

# EiBi Database

From the “Options” menu there is a “EiBi Database” option, from here you can “Update Schedule” this will force a schedule update, this is however done by default when you open the software.  There is also a “Reload local cache” option and this re-reads the local EiBi broadcast schedule file (eibi.csv) stored in your application's data directory.  It clears the current active station list in memory and re-parses the local CSV file from disk.  For most users there is no need to select these options as checks are made when you first open the software.  

# Activity Log

From the “Options” menu select “Enable activity log” and this will open a new window.  As long as that window is left open it will log commands that are sent to the radio such as changing frequency or mode etc.  You then have the option to “Export log CSV” and this will save the log as a CSV file on your local PC, or you can ”Clear Display” and this will clear what is currently shown.

By default this log is also written to the %LocalAppData%\FRG8800Controller\activity.csv

<img width="658" height="389" alt="activity-log" src="https://github.com/user-attachments/assets/874a4b21-26e2-4fde-b045-352168c02224" />

From the “Options” menu there is a “Logging Filters” option where you can turn on or off various options relating to what is been logged. Under the “Logging Filters” option there is also an option where you can select the maximum log file size, by default this is set as 100MB, any changes to these option are saved.  

# Automatic Software Updates

Each time you open the software it will check for updates, if a new version is available a message will be displayed in the top right of the screen, you can click the link and download the new version.

<img width="1310" height="76" alt="software-update" src="https://github.com/user-attachments/assets/970df17d-3dc8-43f7-8465-9252b40707df" />



