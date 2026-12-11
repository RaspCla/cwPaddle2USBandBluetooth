# Configure SDR-Console for usage with cwPaddle

## Step1: Load configuration for SDR-Console via Configuration Page
Before continuing here ensure that you have read the section [Adapter Configuration](AdapterConfiguration.md)

load configuration file "SDR-Console_(Audio-Interface&PTT-via.-DSR).txt" via Configuration Page<br>
(this file is located in folder  [exampleConfiguratios](../exampleConfiguratios/))<br> 

1. "Load Settings from file...."
2. "ok"

    <img src="./Pictures/MorsePaddle_WebCfg_LoadCfg.jpg" width="200" alt="MorsePaddle WebCfg LoadCfg"> <br>

3. Browse to config file and select

    <img src="./Pictures/MorsePaddle_WebCfg_LoadCfg2.jpg" width="400" alt="MorsePaddle WebCfg LoadCfg">

4. Save settings (not "save settings to file")

    <img src="./Pictures/MorsePaddle_WebCfg_LoadCfg3.jpg" width="200" alt="MorsePaddle WebCfg LoadCfg">


Wait until reboot is finished. 
If needed, keyer configuration can be changed for your own wishes

## Step2: Check Windows Device Manager for new interfaces
Open Windows device manager. Following devices should be availalbe now:
1. Ports (COM&LPT): new "Serial USB device" -> remember the COM port assigned to this interface
2. Sound Video and Game Controller: new "TinyUSB UAC1" device
3. Audio Inputs and Outputs: new "Microphone (TinyUSB UAC1)"

    <img src="./Pictures/DeviceManager_SDR-Console(cw).jpg" width="300" alt="MorsePaddle WebCfg LoadCfg">



## Step3: Start and configure SDR-Console
Before starting Simon Brown's SDR-Console the adapter configuration has to be finished. This means the new interfaces must be available before starting SDR-Console. Else the adapter will not be recognized by SDR-Console.

Go to SDR-Consoles "Transmitt Window" and select "TinyUSB UAC1" as microphone input
    <img src="./Pictures/SDR-Console_MicConfiguration(cw).jpg" width="400" alt="MorsePaddle WebCfg LoadCfg">

Now configure PTT via USB-Serial port
1. click to three dots
2. got to section "PTT (serial Port)
3. select the COM Port found in device manager, assign DSR pin and activate "enable"
4. click "Apply"

    <img src="./Pictures/SDR-Console_PTT-Config(cw).jpg" width="500" alt="MorsePaddle WebCfg LoadCfg">


If you now press the left or right paddle, the cwPaddle adapter will activate PTT and play the corresponding dit/dah tone.
Please take into account, that this tone is delayed so SDR-Console has enough time to activate the transmitter. 
Side-Tone functionality should be activated (piezo speaker to be connected to the adapter), so you are able to hear the tone without delay.
<br><br>
If you have any trouble, restart SDR-Console. In most cases the interfaces are detected afterwards.
<br>
<br>
[← back to table of contents](./README.md)
<br>


