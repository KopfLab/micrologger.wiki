All **µLogger** data is organized in experiments. 
While you run an experiment, you can take exclusive control of one/multiple µLoggers available in your lab and all data they send will be stored with your experiment.

## The experiments list

The **Experiments** panel at the top of the screen lists all experiments in your lab group. Your active and finished experiments are listed first, then those of other members in your lab group. Each row shows the experiment name, its owner, status and when it last started/stopped recording. Click a row to load that experiment (note that you can only edit experiments that belong to you). The action buttons (red rectangle in screenshot below) provide the following functionality:

- **Help**: Launches this wiki page
- **Add new**: Creates a new, empty experiment owned by you. It opens straight to the **[[Experiment Configuration]]** screen so you can name your experiment and link µLoggers to it. Alternatively, if you already know which µLoggers you want to use, you can select them in the **[[Devices]]** tab and start a new experiment with them in one step
- **Refresh**: Reload the list from the database (useful when others have added or changed experiments)
- **Hide**: Collapse the list of experiments to free up space on your screen once you have opened an experiment. Click the "Experiments" header to show the experiments table again.
- **Compare**: Switch to selecting multiple experiments to [[compare their data | Data-Visualization#comparing-experiments]]. The button changes to **Single** to go back to working with a single experiment. As soon as more than one experiment is selected, only the **[[Data Visualization]]** tab is available.

![Experiments list](images/gui_main_screen_experiments.png)

Adding/selecting an experiment reveals a set of tabs beneath the list:

- **[[Data Visualization]]** — always available; plot and export the recorded data
- **[[Experiment Configuration]]** — owners/admins only; name the experiment, manage its µLoggers and recording, and edit its details
- **[[Device Control]]** — owners/admins only; control the µLoggers used by the experiment

![Opened experiment with tabs](images/gui_main_screen_experiment_loaded.png)
