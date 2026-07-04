# Experiments

An **experiment** is the central unit of work in the µLogger GUI: it groups the
devices you are recording from, the data they produce, and the settings that
describe the run.

## The experiments list

The **Experiments** panel at the top of the screen lists all experiments in the
current group. Each row shows the experiment name, its owner, and its status.
Click a row to open that experiment; its details appear below the list.

<!-- Screenshot placeholder: the experiments list -->
![Experiments list](images/experiments-list.png)

The buttons on the left of the panel let you:

| Button | What it does |
| --- | --- |
| **Add new** | Create a new, empty experiment owned by you. It opens straight to the [[Experiment Configuration]] screen so you can name it. |
| **Refresh** | Reload the list from the database (useful when others have added or changed experiments). |
| **Hide** | Collapse the list to free up space once you have opened an experiment. Click the "Experiments" header to show it again. |

## Selecting an experiment

Selecting an experiment reveals a set of tabs beneath the list:

- **[[Data Visualization]]** — always available; plot and export the recorded data.
- **[[Experiment Configuration]]** — owners/admins only; name the experiment, manage
  its recording lifecycle, and edit its details.
- **[[Device Control]]** — owners/admins only; inspect and control the linked devices.

<!-- Screenshot placeholder: an opened experiment with its tabs -->
![Opened experiment with tabs](images/experiments-tabs.png)
