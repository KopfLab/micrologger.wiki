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


## Contents

Overview of the main pages of this wiki:

- **[[Getting Started]]** — setting up your µLoggers
- **[[Experiments]]** — creating, selecting and comparing experiments
- **[[Devices]]** — overview of all µLoggers in your lab group and starting experiments with them
- **[[Experiment Configuration]]** — naming, describing, recording, finishing and deleting experiments
- **[[Data Visualization]]** — plotting the recorded data and exporting plots/data
- **[[Device Control]]** — inspecting and editing device settings, running quick
  actions and sending commands
