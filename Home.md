# µLogger Guide

Welcome to the user guide for our [**µLoggers**](https://github.com/kopflab/micrologger_device#%C2%B5logger) (***M**odular **I**nternet **C**ontrollable **R**eal-time **O**ptical-density Loggers*).

If you are setting up a µLogger for the first time, please head over to the [[Getting started]] page to assemble and power up your µLogger.





## Logging in to the web interface

With your µLogger(s) set up, it is time to set up an experiment. Log into the µLogger GUI (for labs working with KopfLab/GEOM, go to https://apps.kopflab.org/micrologger and log in with the credentials we provided you with). After signing in you land on the main screen, which looks something like this:

![Main screen after sign-in](images/gui_main_screen.png)

### The top bar

You typically do NOT need to interact with the buttons in the top navigation bar. The **Help** button simply links back to this tutorial, the other buttons provide the following functionality:

| Control | What it does |
| --- | --- |
| **Group** | If you belong to more than one lab group, pick which group's µLoggers and experiments to work with. |
| **Timezone** | The timezone used for all date/time displays and plots (if the app did not detect your time zone correctly). |
| **Theme** | The visual theme of the app (if you don't like our default). |
| **Light/Dark** | Toggle light or dark mode (everyone has their own preference, you know it). |

### Setting up your experiment!

The rest of the GUI's welcome screen is devoted to your **experiments** — see the **[[Experiments]]** tutorial to create a new experiment or work with an existing one.




The [**µLogger GUI**](https://github.com/KopfLab/micrologger#micrologger) is a web app for running experiments with 

From your browser you can:

- organize your lab work into **experiments** that capture live data from the µLoggers
- **control the µLoggers** directly — edit their settings, start/stop stirring, zero the optical density detector, etc.
- **visualize** the recorded time-series data and export it

<!-- Screenshot placeholder: overview of the running app -->
![µLogger GUI overview](images/overview.png)

## Contents

- **[[Getting Started]]** — setting up your µLoggers, logging into the GUI, using the top navbar (timezone, theme, etc.)
- **[[Experiments]]** — creating and selecting experiments
- **[[Experiment Configuration]]** — naming, describing, recording, finishing and deleting experiments
- **[[Managing Devices]]** — linking, unlinking, claiming, releasing and labeling
  the devices of an experiment
- **[[Data Visualization]]** — plotting the recorded data and exporting plots/data
- **[[Device Control]]** — inspecting and editing device settings, running quick
  actions and sending commands

> **Note:** the screenshots throughout this wiki are placeholders — replace the
> `images/*.png` files in the wiki repository with real screenshots.
