The **Configuration** tab (visible to the experiment's owner and to admins) is where you name an experiment, edit its details, link **µLoggers**, and start/stop recording.

![Experiment configuration](images/gui_experiment_configuration.png)

## Name and description

The main area lets you give the experiment a **name** and a **description**. Type your text and click the **Save** button next to each field to store it. 
Use the **Notes** field to keep additional information about your experiment.

## Linked µLoggers

![Experiment configuration](images/gui_experiment_devices.png)

## Status and recording lifecycle

The left sidebar shows the experiment's **owner** and current **status**, together
with the actions available for that status:

| Status | Available action | Effect |
| --- | --- | --- |
| not recording, never started | **Start recording** | Begins the first recording segment; incoming device data is stored against this experiment. |
| not recording, started before | **Resume recording** | Starts a new recording segment for the experiment. |
| recording | **Pause recording** | Stops storing data (the experiment can be resumed later). |
| not recording, already started | **Finish experiment** | Archives the experiment and releases its devices. No more data can be recorded, but all existing data stays available. |
| not recording, not finished | **Delete experiment** | Permanently removes the experiment and all of its data (see below). |

<!-- Screenshot placeholder: the status sidebar with recording buttons -->
![Recording controls](images/configuration-recording.png)


## Deleting an experiment

**Delete experiment** is only offered while an experiment is *not recording* and
*not finished*. Because it removes the experiment **and all of its data**
irreversibly, you are asked to confirm by **typing the experiment's name** — the
confirm button only becomes active once the typed name matches exactly.

<!-- Screenshot placeholder: the delete confirmation dialog -->
![Delete confirmation](images/configuration-delete.png)
