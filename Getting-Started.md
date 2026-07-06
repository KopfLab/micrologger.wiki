# Getting Started

## Setting up the µLoggers

### Powering up the brain

Connect the 24V power supply to the back of the rectangular µLogger controller box (the "brain"). 

The µLogger brain will power up (takes 2-3 seconds), briefly show the version of the µLogger software running on the controller, and then switch to the following view with the name of your µLogger in the upper left corner (this uniquely identifies this particular brain), and a warning triangle and wifi symbol in the upper right corner. The warning triangle is display because the "brain" is not connected to a reader yet (hence the "connect to reader" message on the screen), and the wifi symbol indicates whether the brain is connected to the internet. Once the µLogger brain successfully connects to the internet (via Wifi), the wifi symbol will switch to the wifi symbol without the line through it (right). The brain may connect to the internet so quickly that you never actually see the crossed out wifi symbol shown on the left.

![Brain overview screen - no wifi](images/micrologger_display_no_wifi_3x.png)
![Brain overview screen - with wifi](images/micrologger_display_wifi_3x.png)

### Connecting device to brain

Connect the µlogger device to the brain with a standard network cable (any length works but we generally recommend cables < 20 meters to avoid potential signal interferences for the OD measurement). 
Once connected, the display on the brain will switch to one showing the device status, which typically looks something like this (default µLogger settings on the left, fully configured µLogger on the right):

![Brain overview screen - connected](images/micrologger_display_connected_3x.png) 
![Brain overview screen - connected](images/micrologger_display_configured_3x.png)

- **Line 1**: this line shows information about the OD reader
  - **left**: 
  - **right**: 
- **Line 2**: this line shows information about
  - **left**: 
  - **right**: 
- **Line 3**: this line shows information about
  - **left**: 
  - **right**: 
- **Line 4**: this line shows information about
  - **left**: 
  - **right**: 
- **Line 5**: this line shows information about
  - **left**: 
  - **right**: 
- **Line 6**: this line shows information about
  - **left**: 
  - **right**: 

Note that you can connect/disconnect µLogger devices at any time (including before powering up the brain). The settings are stored in the brain (not on the device) and will be transmitted to whichever device gets connected. However, powering down a brain (on purpose or from e.g. a power outtage) will reset all µLogger settings to the last saved state. However, any saved state IS preserved across power outtages and the µLogger will simply resume where it left off after power cycling. How to change µLogger settings and saving device states is explained in detail on the [[Device Control]] page but we recommend you follow this Getting Started guide until we get to that page.

Finally, if you ever still see the warning triangle (brain screen upper right corner) AFTER a device is connected, it means that there is a problem with the stirrer motor or one of the sensors. Look for error messages shown on the brain display or in the [[Device Control]] and check the [[Troubleshooting]] guide.


### Setting up the device




https://github.com/KopfLab/micrologger_device/blob/main/prints/README.md#adapter-balch


## Signing in

The µLogger GUI is a shared, multi-user web app. Open the app URL and sign in with
your account. What you can do depends on your role:

- **Members** can view the experiments and data of their group(s).
- **Owners** can additionally configure, record and control their own experiments.
- **Admins** have owner rights across all experiments in the group.

After signing in you land on the main screen, greeted with **"Hello \<your name\>"**
in the top-left of the navigation bar.

<!-- Screenshot placeholder: the app right after signing in -->
![Main screen after sign-in](images/getting-started-main.png)

## The top bar

All global controls live in the navigation bar at the top of the window:

| Control | What it does |
| --- | --- |
| **Group** | If you belong to more than one group, pick which group's µLoggers and experiments to work with. |
| **Timezone** | The timezone used for all date/time displays and plots. |
| **Theme** | The visual theme of the app. |
| **Light/Dark** | Toggle light or dark mode. |
| **µLogger GUI v…** | A link to the project repository and the installed version. |

<!-- Screenshot placeholder: the navigation bar controls -->
![Top bar controls](images/getting-started-topbar.png)

## What's next

The rest of the screen is devoted to your **experiments** — see
**[[Experiments]]** to create or open one.
