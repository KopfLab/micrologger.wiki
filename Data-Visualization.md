The **Data** tab plots the time-series data recorded for an experiment.

![Data visualization](images/data_visualization.png)

## Choosing what to plot

- The **left sidebar** lists the available **variables** (the individual measured traces, grouped by category) - select the ones you want to plot. When you open your first experiment, the optical density (OD) is selected and plotted automatically. When you switch to another experiment, your variable selection (for the variables that exist in the new experiment) and plot options are kept and the plot is updated right away.
- The **Devices** menu above the plot lists the experiment's **µLoggers** (by their custom label and device name, e.g. `rep1 (GEOM-aqua1)`). All devices are selected by default, uncheck the ones you don't want to plot (or use **Show**/**Hide** to select all/none) and press **(Re)plot** to update the plot.

## Plot options

The **right sidebar** (*Plot Options*) controls the appearance of the plot:

| Option | What it does |
| --- | --- |
| **Show errors** | Overlay error bars/ranges on the data. |
| **Show points** | Draw the individual data points in addition to the lines. |
| **Time axis** | Plot against absolute *date & time* or elapsed *duration*. |
| **Experiments** | Only when [comparing experiments](#comparing-experiments): show the experiments *side-by-side* or *overlay* them in the same panels. |
| **Color** | Color the traces by *device*, by *label*, or by *label + device*. |
| **Legend** | Where to place the legend (or hide it), on the *right* by default. |
| **Font Size** | The base font size of the plot. |

## Plot controls

Above the plot are the data and navigation controls:

| Control | What it does |
| --- | --- |
| **Fetch data** | Retrieve the most recent data from the database. |
| **Reset cache** | Clear the local data cache (only needed if the experiment configuration changed). |
| **Devices** | Select which devices to plot (one menu per experiment when comparing experiments). |
| **Show all** | Zoom out to show all of the data. |
| **Move back / forward** | Pan the time axis. |
| **Revert** | Go back to the previous view (double clicking the plot has the same effect). |
| **(Re)plot** | Redraw the plot with the current selection and options. |
| **Download plot** | Save the current plot as a PDF. |
| **Download data** | Export the plotted data (as R Data Storage `.rds`, Excel `.xlsx`, and/or `.csv` files bundled in a `.zip` archive). |

You can also drag horizontally across the plot to zoom into a time window, and use
the card's full-screen button to expand the plot to the whole window. The default
download file names start with the experiment name followed by the current date
and time (you can change them in the download dialog).

## Comparing experiments

To view the data of multiple experiments together, click **Compare** in the
[[experiments]] list and select all the experiments you want to compare. While
comparing experiments, the plot is NOT updated automatically - select all your
experiments first and then press **(Re)plot**.

- the **variables** list combines the variables available in all selected experiments
- each experiment gets its own **devices** menu (named after the experiment) above the plot
- the **Experiments** plot option shows the experiments *side-by-side* (default, one column of panels per experiment) or *overlays* them in the same panels. Overlaying experiments switches the **Time axis** to *duration* (the time since the start of each experiment) so the experiments line up.

![Comparing experiments](images/data_visualization_compare.png)