## **Note:** 
This is an unofficial extension of FLRIG public source to include support for `Yaesu FTX-1` rig. Latest release at [FLRIG FTX-1](https://github.com/PhotoNomad0/flrig_newer/releases) 

Also started a [Troubleshooting](https://github.com/PhotoNomad0/flrig_newer/wiki/FLRIG-FTX%E2%80%901-Troubleshooting) Guide

## **Usage:**

Under `Config/Setup/Transceiver` select `FTX-1` for rig to enable FTX-1 specific functionality.

**Note:** currently only wide UI is supported with the `FTX-1` tab. 

- Under `Config/Setup/Configuration/User Interface` select `wide UI`

<img width="739" height="292" alt="Config User Interface" src="https://github.com/user-attachments/assets/a211001f-28ef-4c35-8e55-7bfa2569c83f" />

- Then select wide:

<img width="430" height="168" alt="Wide UI" src="https://github.com/user-attachments/assets/18f01c79-22ae-426c-9f7a-ffe4d4461954" />

- Now connect tabs to the main FLRIG dialog by checking `Embed Tabs`:

<img width="763" height="212" alt="Embed tabs" src="https://github.com/user-attachments/assets/60d1945e-dce7-4769-91c7-1eee632e8b80" />


## **Show Controls Button:**

<img width="743" height="287" alt="FTX1-VFO-mode-show-controls" src="https://github.com/user-attachments/assets/a4c6d9cd-acf5-4367-9c7c-bc6907529a1b" />

- Click the `Show/Hide Controls` Down button on right side of FLRIG to open the Control Tabs (click one or two times). Then you will see the FTX-1 tab between `Misc.` and `A` Tabs

## **FTX-1 Tab:**

<img width="740" height="293" alt="FTX1 Tab" src="https://github.com/user-attachments/assets/695dbb78-316b-4430-a075-565a352412dd" />

- buttons with labels such as `Scan STOP/SHF-START` Have two operations:
 - regular click stops the scan.
 - clicking while holding down shift button will start the scan when in memory mode (right click will do the same).

- The tooltips will give more info on controls.


## **RX/TX Audio Selection:**

<img width="740" height="293" alt="TX n RX Selection" src="https://github.com/user-attachments/assets/b761b092-8a1a-4e85-a787-700e2281bb5b" />

- These buttons are for routing audio. Only applicable when xcvr display is in dual rcvr mode (push DISP button to switch between single and dual radio displays)
  - top button is RX Source selector - it is a toggle button with two states: 
    - receive from single receiver (the current - Main or Sub)
    - receive from dual receivers (both main and sub).  Note that this option is not available if both main and sub receivers are on HF band (limitation of the FTX-1)
  - bottom button is TX Destination selector - it is a toggle button with two states: 
    - transmit through main transceiver
    - transmit through sub transceiver

## **Memory Mode Toggle:**

- clicking the `VFO/Mem` button toggles between VFO and Memory mode. Sometimes clicking it does not switch the FTX-1. But if I press the `V/M` button on the FTX-1 a couple times, the button on FLRIG will start working again. Maybe it's in a Memory mode other than `M-ALL`?

<img width="740" height="289" alt="FTX1-Memory-Mode-Toggle" src="https://github.com/user-attachments/assets/7dddb66b-c126-45a5-8fd4-9aaa6e0dc5cf" />


## **Memory Name:**

<img width="740" height="289" alt="FTX1-Memory-Name" src="https://github.com/user-attachments/assets/42d656fe-15f3-4f7d-8d6f-1ec70930c203" />


## **Channel Selector:**

<img width="743" height="293" alt="FTX1-Channel-Selector-2" src="https://github.com/user-attachments/assets/24181a3e-c001-4e1d-8789-95c07715fb30" />

The list is populated with channels that have been previously saved showing the tags.  And also the 60m memory channels added by Yaesu.


## **RX Clarifier:**

<img width="742" height="294" alt="Clarifier" src="https://github.com/user-attachments/assets/3250de9b-ceeb-4873-b08a-950003572abf" />

On the RX tab.  There is a slider adjustment for the frequency shift and a toggle button to enable/disable.
