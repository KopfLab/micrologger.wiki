The **Devices** tab (next to the **Experiments** tab at the top of the screen) gives you an overview of all **µLoggers** in your lab group and which experiments they are currently used by. It is also an alternative way to [[add a new experiment | Experiments#the-experiments-list]]: pick the µLoggers you want to use and start a new experiment with them in one step.

![Devices overview](images/gui_devices.png)

## The devices list

The table lists all µLoggers of your lab group (sorted alphabetically by device name) with the following information:

| Column | What it shows |
| --- | --- |
| **Device** | The name of the µLogger. |
| **Current experiment** | The experiment that currently controls the µLogger (or *Not in use* if it is available). |
| **Current controller** | The owner of that experiment (*You* if it's one of your experiments). |
| **Type** / **Version** | The device type and its firmware version. |
| **Last heard from** | When the µLogger last made contact. |
| **Connected** | Whether the µLogger is currently online. |

## Actions

The buttons in the left sidebar provide the following functionality:

- **Refresh**: reload the list of µLoggers and their status (e.g. after you just powered up a µLogger and want to check that it is online)
- **Start new experiment with the selected devices**: select one or multiple µLoggers in the table, then click this button to create a new experiment owned by you, link the selected µLoggers to it, and claim control over all of them that are *not in use* by another experiment. The new experiment opens straight to the **[[Experiment Configuration]]** screen so you can give it a name. If any of the selected µLoggers are still in use by another experiment, they are linked to your experiment but you can only claim control over them once the other experiment releases them (see the **Claim device** action in the [[Experiment Configuration]]).
- **Show "not in use" only**: only list the µLoggers that are not in use by any experiment, i.e. the ones that are available for your new experiment

> [!TIP]
> Starting an experiment from the **Devices** tab is the same as clicking **Add new** in the [[experiments]] list and then linking the µLoggers in the [[Experiment Configuration]] - it just saves you a few steps when you already know which µLoggers you want to use.
