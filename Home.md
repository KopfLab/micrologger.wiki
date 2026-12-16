Welcome to the user guide for our [**µLoggers**](https://github.com/kopflab/micrologger_device#%C2%B5logger) (***M**odular **I**nternet **C**ontrollable **R**eal-time **O**ptical-density Loggers*).

If you are setting up a **µLogger** for the first time, please head over to the **[[Getting started]]** page to assemble and power up your **µLogger**.

## Quick Start Guide

> [!TIP]
> 1. **Power up** your WiFi hotspot and **µLoggers** (more details [[here | Getting-started]])
> 1. **Log in** to the [**µLogger App**](https://apps.kopflab.org/micrologger) (more details [[here | Home#µlogger-app]])
> 1. **Create a new experiment** (more details [[here | Experiments]])
> 1. Give your experiment a **name and link your µLoggers** to the experiment (more details [[here | Experiment-Configuration]])
> 1. Use the **device control Quick Actions** (more details [[here | Device-Control]]) to adjust the stirrer settings, (optionally) set up an illumination schedule, and zero the **µLoggers** with uninoculated culture vials that just have your growth medium and a magnetic stir bar
> 1. **Start your experiment recording** (more details [[here | Experiment-Configuration#3-status-and-recording-lifecycle]]) and inoculate your cultures (for best results, mark the culture vials to keep them always in the same orientation after zeroing)
> 1. **Visualize** the incoming data to follow the growth curves (more details [[here | Data-Visualization]])


## µLogger App

With your **µLoggers** set up, it is time to set up an experiment. Log into the [**µLogger App**](https://github.com/KopfLab/micrologger#micrologger) (for labs working with KopfLab/GEOM, go to https://apps.kopflab.org/micrologger and log in with the credentials we provided you with). Via this GUI, you can:

- organize your lab work into **experiments** that capture live data from the µLoggers
- **control the µLoggers** directly — edit their settings, start/stop stirring, zero the optical density detector, etc.
- **visualize** the recorded time-series data and export it

After signing into the app you land on the main screen (see screenshot below).

> [!TIP]
> **Jump over to the [[experiments]] tutorial to create a new experiment (or work with an existing one), send commands to your [[µLoggers | Device-Control]], start [[recording | Experiment-Configuration#3-status-and-recording-lifecycle]], and [[visualize the collected data | Data-Visualization]].**


![Main screen after sign-in](images/gui_main_screen.png)

> [!NOTE]
> You typically do NOT need to interact with the buttons in the top navigation bar but here is what they do just in case. The **Help** button simply links back to this tutorial, the other buttons provide the following functionality:
> - **Group**: if you belong to more than one lab group, pick which group's µLoggers and experiments to work with
> - **Timezone**: the timezone used for all date/time displays and plots (if the app did not detect your time zone correctly)
> - **Theme**: the visual theme of the app (if you don't like our default)
> - **Light/Dark**: toggle light or dark mode (everyone has their own preference, you know it)


## Bluetooth control

**µLoggers** (firmware version 1.7.0 or newer) can also be controlled directly via **bluetooth** — no WiFi or internet connection needed, you just need to be close to the µLogger. This is useful whenever a µLogger is **offline** (e.g. WiFi is down or the µLogger is out of range of the hotspot) and you still need to start/stop its recording, change its settings, or get the data it collected in the meantime. Bluetooth control is done with the [**SDDS browser**](https://devices.kopflab.org), not with the µLogger App.

> [!IMPORTANT]
> The SDDS browser needs a browser that supports Web Bluetooth: **Chrome or Edge** on a computer (macOS, Windows, Linux) or an Android phone/tablet. **Safari does not work** — on an iPhone/iPad, use the free [**Bluefy**](https://apps.apple.com/us/app/bluefy-web-ble-browser/id1492822055) browser app instead.

### Connecting to a µLogger

1. Open https://devices.kopflab.org in a supported browser and click **Connect Bluetooth**
1. Pick your µLogger from the list (µLoggers show up under their device name) and confirm — while a bluetooth client is connected, the µLogger's display shows a bluetooth symbol
1. The µLogger's settings tree is shown with live values: click on a menu to open it, click on a value to edit it or to trigger an action, and use the **search** field to find a setting by name (the `SYSTEM` and `HARDWARE` menus are hidden unless you check the **system** / **hardware** boxes)
1. Use **Save device state** to make sure your changes are kept if the µLogger restarts

![SDDS browser connected to a µLogger via bluetooth](images/sdds_browser_bluetooth.png)

These are the same settings you see in the **Data structures** table of the **[[Device Control]]** tab (see that page for what the most common settings do).

> [!NOTE]
> - Only **one** bluetooth connection is possible at a time (close the page or disconnect on one computer/phone before connecting with another).
> - When a µLogger is powered up without an internet connection, it does not know the current date and time. Connecting once via bluetooth automatically sets its clock (and data it already collected still gets the correct time stamps).
> - Bluetooth has no password: anyone in range with the SDDS browser can connect to a µLogger. If this is a concern, set `SYSTEM.bluetooth.state` to `OFF` and save the device state (this also means you can no longer connect via bluetooth until it is turned back on via the µLogger App).

### Starting/stopping recording on an offline µLogger

When you start, resume, or pause the recording of an experiment (see **[[Experiment Configuration | Experiment-Configuration#3-status-and-recording-lifecycle]]**), the µLogger App sends the recording command to all µLoggers of the experiment. If a µLogger is offline, the App shows a **Devices offline** warning listing the µLoggers it could not reach. In that case, either get them back online and pause + resume (or resume + pause) the recording to try again, or connect to each of them via bluetooth and click **Start recording** / **Stop recording** at the top of the SDDS browser page.

### Retrieving data from an offline µLogger

A µLogger that is offline keeps the data it records in its memory and sends it to the database as soon as it is back online — you typically don't need to do anything. If you need the data before then (or the µLogger will not come back online, e.g. because you have to move or power it down — **data that is only stored on the µLogger is lost when it is powered off**), you can download it via bluetooth and upload it to your experiment:

1. Connect to the µLogger with the SDDS browser (see above) and click **Fetch device data** — this downloads a copy of the data the µLogger has not sent yet (the data stays on the µLogger and is still sent to the database once it is back online)
1. Click **Save JSON** to save the data to a file on your computer (if you fetched the data on a phone, transfer the file to the computer you use for the µLogger App)
1. In the µLogger App, open your experiment's **[[Configuration | Experiment-Configuration#2-linked-µloggers]]** tab, select the µLogger in the **Devices** table and click **Upload data**
1. Select the saved file — the App shows a summary of what will be added — and click **Upload**

Only data recorded during the experiment's recording periods is added, and data that is already stored is never added twice. It is therefore safe to upload the same file more than once, and to upload data that the µLogger later also sends to the database by itself.

## Contents

Overview of the main pages of this wiki:

- **[[Getting Started]]** — setting up your µLoggers
- **[[Experiments]]** — creating, selecting and comparing experiments
- **[[Devices]]** — overview of all µLoggers in your lab group and starting experiments with them
- **[[Experiment Configuration]]** — naming, describing, recording, finishing and deleting experiments
- **[[Data Visualization]]** — plotting the recorded data and exporting plots/data
- **[[Device Control]]** — inspecting and editing device settings, running quick
  actions and sending commands
- **[[Bluetooth control | Home#bluetooth-control]]** — controlling offline µLoggers and retrieving their data via bluetooth
