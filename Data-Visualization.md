# Data Visualization

The **Data** tab plots the time-series data recorded for an experiment. It is
available to everyone who can see the experiment.

<!-- Screenshot placeholder: the Data tab -->
![Data visualization](images/data-overview.png)

## Choosing what to plot

The **left sidebar** lets you select the data to show:

- a list of the experiment's **devices**, and
- a list of the available **traces** (the individual measured variables).

Pick the devices and traces you are interested in; the plot updates to match.

<!-- Screenshot placeholder: the device/trace selection -->
![Selecting devices and traces](images/data-selection.png)

## Plot options

The **right sidebar** (*Plot Options*) controls the appearance of the plot:

| Option | What it does |
| --- | --- |
| **Show errors** | Overlay error bars/ranges on the data. |
| **Show points** | Draw the individual data points in addition to the lines. |
| **Time axis** | Plot against absolute *date & time* or elapsed *duration*. |
| **Color** | Color the traces by *device* or by *label*. |
| **Legend** | Where to place the legend (or hide it). |
| **Font Size** | The base font size of the plot. |

<!-- Screenshot placeholder: the plot options sidebar -->
![Plot options](images/data-options.png)

## Plot controls

Above the plot are the data and navigation controls:

| Control | What it does |
| --- | --- |
| **Fetch data** | Retrieve the most recent data from the database. |
| **Reset cache** | Clear the local data cache (only needed if the experiment configuration changed). |
| **Show all** | Zoom out to show all of the data. |
| **Move back / forward** | Pan the time axis. |
| **Revert** | Go back to the previous view. |
| **(Re)plot** | Redraw the plot with the current selection and options. |
| **Download plot** | Save the current plot as an image. |
| **Download data** | Export the plotted data. |

You can also drag horizontally across the plot to zoom into a time window, and use
the card's full-screen button to expand the plot to the whole window.

<!-- Screenshot placeholder: the plot with controls -->
![Plot controls](images/data-controls.png)
