# Managing Devices

Each experiment records data from one or more **µLogger devices**. You link and
manage those devices from the **Devices** section of the
[[Experiment Configuration]] tab. Device management is only possible while the
experiment is **not recording** — pause recording first if needed.

<!-- Screenshot placeholder: the devices section of an experiment -->
![Experiment devices](images/devices-overview.png)

## Linking devices

The devices table lists the µLoggers currently linked to the experiment, with
their live connection status. The buttons let you:

| Button | What it does |
| --- | --- |
| **Refresh** | Fetch the latest status of the linked devices from the cloud. |
| **Link devices** | Add one or more of your group's µLoggers to the experiment. |
| **Unlink device** | Remove the selected device from the experiment. |
| **Claim device** | Claim the selected device for exclusive control by this experiment (others cannot control it while claimed). |
| **Release device** | Make the selected device available for others to use again. |

<!-- Screenshot placeholder: linking a device -->
![Linking devices](images/devices-link.png)

## Device labels

Select a linked device to give it a **custom label**. Labels are used to identify
traces in the [[Data Visualization]] plots, so a meaningful label (e.g. the
reactor or sample it is attached to) makes the data much easier to read. Type the
label and click **Save**.

<!-- Screenshot placeholder: setting a device label -->
![Device label](images/devices-label.png)

## Claiming vs. linking

- **Linking** associates a device with the experiment so its data is recorded
  under that experiment.
- **Claiming** additionally gives this experiment *exclusive control* of the
  device, so its settings can be changed from the [[Device Control]] tab without
  interference from other experiments.
