# Device Control

The **Device Control** tab (owners/admins only) lets you inspect and change the
settings of the experiment's µLoggers in real time. It is powered by the
[sddsParticle](https://github.com/KopfLab/sddsParticle) device controller, so the
interface is built automatically from each device's self-described structure.

<!-- Screenshot placeholder: the Device Control tab -->
![Device Control](images/device-control-overview.png)

## Selecting devices

The **left sidebar** shows the devices under the control of this experiment. Select
the device(s) you want to work with; use the buttons above the table to refresh the
list, select/deselect all, or adjust which columns are shown.

<!-- Screenshot placeholder: the devices selection card -->
![Device selection](images/device-control-devices.png)

## Data structures

The main **Data structures** card shows the selected devices' settings as an
editable tree. Each value is rendered with an editor appropriate to its type
(numbers, on/off switches, durations, times of day, resistances, …). Click a row
to change its value; edited values are collected into a queue and only sent to the
devices when you choose.

Use **Request latest data** to pull the current values from the devices.

For a full description of everything that can be adjusted on a µLogger through this
tree, see the
[**SDDS structure tree**](https://github.com/KopfLab/micrologger_device#the-sdds-structure-tree)
of the µLogger device (the device-specific settings, e.g. the OD reader and
stirrer), in addition to the common
[**`SYSTEM` settings**](https://github.com/KopfLab/SDDS_particleSpike#the-system-structure)
shared by every SDDS Particle device (identity, vitals, and recording/publishing).

<!-- Screenshot placeholder: editing a data structure value -->
![Editing device settings](images/device-control-structures.png)

## Quick actions

The **Quick actions** menu provides one-click shortcuts for the common µLogger
operations:

| Action | What it does |
| --- | --- |
| **Zero OD Reader** | Zero the optical-density reader. |
| **Start stirring** | Start the stirrer. |
| **Stop stirring** | Stop the stirrer. |
| **Change speed** | Edit the stirrer set-point (rpm). |
| **Save state** | Persist the current settings on the device. |

<!-- Screenshot placeholder: the quick actions menu -->
![Quick actions](images/device-control-quick-actions.png)

## Controls

The **Controls** menu holds the remaining device operations:

| Control | What it does |
| --- | --- |
| **Send queue** | Review the queued changes and send the selected commands to the devices. |
| **Show/hide publishing** | Show or hide (and edit) the publishing interval of each variable. |
| **Show/hide SYSTEM / HARDWARE** | Show or hide the system and hardware sections of the tree. |
| **Fetch cmd logs** | Show the recent command history of the selected devices. |
| **Show events** | Show the live data events streamed by the selected devices. |

Commands are only ever sent to devices that are connected; anything queued for a
disconnected device is reported and skipped.

<!-- Screenshot placeholder: the controls menu / send queue -->
![Controls](images/device-control-controls.png)

## Publishing settings

How often each measurement is recorded to the µLogger database is controlled
**per variable**. When you edit a variable, the **Publishing** tab lets you choose
whether it is sent on every change, averaged over an interval, or not recorded at
all — and the **Show/hide publishing** control reveals each variable's current
setting next to its value in the tree.

For a full description of the available per-variable publishing options, see the
[**Per-variable publishing**](https://github.com/KopfLab/sddsParticle#per-variable-publishing)
section of the sddsParticle documentation.

<!-- Screenshot placeholder: the per-variable publishing settings -->
![Publishing settings](images/device-control-publishing.png)
