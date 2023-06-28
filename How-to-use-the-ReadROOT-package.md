# The GUI
To use the GUI coded in the ReadROOT package, the first step is to import ReadROOT like any other package:
```
>>> import ReadROOT as r
>>> r.guiv2()
```

The last line `r.guiv2()` will create a `GUIv2` instance, a class defined in `read_root_guiv2.py`. Once the GUI is created, it will be shown immediately to the user.

![image](https://github.com/Chujo58/ReadROOT/assets/92330130/1b75148d-de80-450c-bf8a-83732bbb7404)
The GUI here is in light mode, but the GUI is capable of changing to dark mode if your computer uses it. If the auto-detection doesn't work, or you want to force it into a specific theme, adding `dark_theme=True` will force the GUI's theme to be dark. 

Another thing that the GUI can do is scale according to your computer's scale factor. Getting the computer's screen scale factor will only work on Windows, but it is possible to specify the ratio with `ratio=2` for example.

### Other parameters that can be passed to the GUI and how to pass them
* full_screen (bool): Forces the GUI to show in full screen
* show (bool): Shows the GUI (by default on `True`)
* compress (bool): This will turn on (if `True`) the `bz2` compression of the `.csv` files made by the GUI. By default this setting is on.
```
>>> r.guiv2(full_screen = True, show = True, ratio=2)
```

## Using the GUI to get CoMPASS run information
The GUI comes with a CoMPASS tab. This tab contains a version of the CoMPASS original GUI. Information such as the run time, board information, or settings used during the run can be found in the CoMPASS tab. For the CoMPASS settings, a channel can be selected to show what settings are being used.

![image](https://github.com/Chujo58/ReadROOT/assets/92330130/398cd525-04c5-4335-baba-119e46612de0)
Changing the channel will update the settings if they are different. Otherwise, the settings will not change and will show the settings set on the board.

### Selecting a folder
Pressing the folder button on the top left of the GUI will open a file explorer, allowing you to navigate to the saved CoMPASS acquisition.
![image](https://github.com/Chujo58/ReadROOT/assets/92330130/0085f959-92e9-43ee-bd51-09ac03055229)

Once the folder is loaded correctly, the GUI will update and show the information from the selected run. Loading a folder will also update the graph title.

## Using the GUI to plot the CoMPASS graphs
Aside from the CoMPASS tab, there is also a graph tab inside the GUI. Here, a lot of different settings can be changed to modify the plot you want to make.
![image](https://github.com/Chujo58/ReadROOT/assets/92330130/675f0076-d2cc-4e5f-8ac5-150656c90c26)
On the left side, next to the plot window, are placed all the CoMPASS graph buttons. Hovering on them will show you what histogram it will create. Pressing on any of the graph buttons will make the GUI look for the `.root` files saved inside the folder selected:
![image](https://github.com/Chujo58/ReadROOT/assets/92330130/4a7825d3-197a-4d24-9812-dfc046511b1f)
Here, the GUI is looking inside the `RAW` folder which contains the raw root files and disabled channels 2 and 3. This is a security measure to avoid errors when plotting. The disabled buttons correspond to root files that are completely empty. On the first load, this disabling feature might take a while to update. Afterward, if the type of root file isn't changed, it will use the information previously saved.

To confirm your histogram selection, the `Plot` button can be clicked (the `Plot` button is above the `Clear` button). Once a histogram is added to the graph section, the histogram selection will update to the histograms added on the graph section.

### Changing plot settings
On the right side of the plot window, all the settings used for the plots are shown:
* Title: Changes the title of the graph. This setting is automatically updated to the run's folder name.
* Legend: Shows the legend.
* Line settings
   * Name: Changes the line of the name. This will most of the time be automatically set when plotting, though it can be changed.
   * Pen Color: Changes the outline color of the histogram. This setting will open a color picker.
   * Brush Color: Changes the fill color of the histogram. This setting will open a color picker.
* Grid settings
   * X Axis: Toggles the grid for the x-axis.
   * Y-Axis: Toggles the grid for the y-axis.
* Axis settings
   * X Label: Changes the text of the x-axis label.
   * Y Label: Changes the text of the y-axis label.
   * X Log Scale: Toggle the log scale for the x-axis.
   * Y Log Scale: Toggle the log scale for the y-axis.
   * Min X: Minimum value shown for the x-axis.
   * Max X: Maximum value shown for the x-axis.
   * Min Y: Minimum value shown for the y-axis.
   * Max Y: Maximum value shown for the y-axis
* Histogram settings:
   * X Axis bins: Number of bins used for 1D histograms.
   * Y Axis bins: Number of bins used for the 2D histograms' y-axis.
   * Fill Level: Y value level after which we fill the histograms with the Brush Color.
   * Minimum bin: For ranged histograms (Time and TOF), minimum value for the bins.
   * Maximum bin: For ranged histograms (Time and TOF), maximum value for the bins.

### Saving changes made to a selected histogram and deleting lines
If the plot settings are modified, they can be saved. For example, if you need to see the histogram with fewer bins, or you want to change the fill color of your histogram to make it look better, the `Save` button allows you to save those changes. All settings will work on 1D histograms. For 2D histograms, only the number of bins will update the histogram. 

If you no longer need a histogram, it can be deleted without clearing everything in the graph section and restarting. The selection box left to the `Save` button allows you to select a line and then delete it if needed.

Changing the selected line will also change the opacity of all the other lines. This makes it so that more than one histogram can be seen on your graph without it being a nightmare.

### Saving a screenshot of the graph section
The camera icon button on the left side of the graph tab allows you to save a screenshot in the `SCREENSHOTS` folder of the selected acquisition folder. It will only save what's inside the graph section and the screenshot will be named after the graph title and the time of day.

## Using the GUI to run the TOF analysis
Some buttons will trigger the TOF Settings collapsible section to open. The TOF histogram, Energy vs Energy histogram, and TOF vs Energy buttons will force the collapsible to open.
![image](https://github.com/Chujo58/ReadROOT/assets/92330130/273f0acb-0ec7-48ab-98bd-833339a1ee8e)
In this collapsible section, two sets of sliders and buttons will work for the start and stop channels. Since the TOF requires at least two working files, using it with less than two files will not work.

One way to plot those histograms is to use the root type `FILTERED` (which contains the TOF data if the TOF was run on CoMPASS beforehand) and select two viable files. This will simply plot the histogram selected. The only downside of this method is that it requires you to run the TOF on CoMPASS. The time window cannot be changed using this method, meaning this set of data is only good for one window.

### Choosing a time window
If changing the time window is important for your analysis, it can be changed using the Window time `QQuantity` object placed in the GUI above the start and stop channel buttons and under the sliders. The time scale can be changed to whatever value needed. This `QQuantity` object might not show you all the units you want. Since this object is from the [superqt](https://github.com/pyapp-kit/superqt) library, you can directly modify the [superqt](https://github.com/pyapp-kit/superqt) files to have the missing units. This file to modify should be in the `site-packages` of your `Python` version in the folder `superqt/spinbox/_quantity.py`. You will want to add to the `"[time]"` in `DEFAULT_OPTIONS ` the units `"us"`, `"ns"` and `"ps"`.

### Running the TOF
Before running the TOF, you need to select the start channel and stop channel. If some files do not contain data, they will be disabled and will not be used for the TOF. If an energy cut needs to be performed, the ROI button symbolized by the swiping finger next to the `Calculate TOF` button will allow two regions of interest to be added to the graph section. The regions can only be updated with the ranged sliders placed above the buttons. 
> The range of the slider will be updated every time a new histogram is added, meaning that the energy histogram should first be plotted before plotting a TOF histogram with cuts.

Toggling the `Calculate TOF` button will force the analysis to run. After the analysis is done, all the data used to make the histograms will be saved in a `.csv` file compressed with `bz2` for a smaller file size. This `csv` file will be saved in the acquisition folder selected beforehand in a new folder called `TOF Data`. The `csv` file will be named according to the channels, window and cuts used: `foldername_tree_start chn_stop chn_window_cuts.csv` where `tree` is the type of root file and `cuts` is a tuple containing the start and stop cuts.

### Reloading the TOF data from a `csv` file
Since the data is saved in a `csv` file, it is easy to load it back up. The selection box under the `Calculate TOF` button allows you to reload the data from the selected file. The check mark next to the selection box is to confirm the choice and to force the GUI to reload your selected `csv` file. You also do not have to rerun the TOF if you want to plot another histogram, the `csv` file contains all the data needed for all three histograms needing the TOF.


# The ROOT Reader
To use the `.root` file reader coded in the ReadROOT package, we can import the reader straight from ReadROOT
```
>>> from ReadROOT import read_root
```
Currently, `read_root` contains two different readers. The first and original version was used with the old GUI and used `C++` for the TOF analysis. The second version is currently used by the new GUI. `read_root` can also be used on its own to read root files.

## General purpose functions of `read_root`
### `read_root.define_cut`
The `define_cut` function takes as input a minimum value `start`, a maximum value `stop` and some data `data_set`. It will return all the indexes that match the defined cut.

### `read_root.get_unfiltered`
The `get_unfiltered` function takes a DataFrame containing a `.root` file's data as input. Looking at the `Flags` of the `.root` file, it only keeps the data that has a flag equal to `16384`. The returned DataFrame contains only the unfiltered data, so no pileup events or saturation events.

### `read_root.generate_csv_name`
The `generate_csv_name` function takes a file path `file_path`, a start channel `start`, a stop channel `stop`, and a time window `window` as input. Cuts on the data can be specified and will be added at the end of the newly generated file name:
```
{run_folder}_{tree_folder}_CH{start}-CH{stop}_{window}_{cuts}.csv
```
### `read_root.get_cpp_tof_hist`
The `get_cpp_tof_hist` function will read the TOF data saved from a `.csv` file compressed with `bz2`. It will return the histogram's data for the TOF, so the time difference between the start and the stop channel.

### `read_root.get_cpp_evse_hist`
The `get_cpp_evse_hist` function will read the TOF data saved from a `.csv` file compressed with `bz2`. It will return a 2D histogram containing the start energies and stop energies.

### `read_root.get_cpp_tofvse_hist`
The `get_cpp_tofvse_hist` function will read the TOF data saved from a `.csv` file compressed with `bz2`. It will return a 2D histogram containing the TOF data and the stop energies.

## How to use the old version `_root_reader`
> It is a better idea to use the newer version of the reader. It is more efficient and easier to use.

Originally, the `_root_reader` class was made to look for files using `Tkinter`'s filedialog window. Not all of the CoMPASS histograms were coded into it; it is missing all the 2D histograms using the TOF's data. For those histograms, it is easier to use the newer version. To use the old reader, the following commands can be executed:
```
>>> from ReadROOT import read_root
>>> old_reader = read_root._root_reader
```
If only the reader is needed, the following commands can be executed instead:
```
>>> import ReadROOT as r
>>> old_reader = r.reader
```

### `_root_reader.__getdata__`
The `__getdata__` function takes in a file path, a specified `TTree` key, and a boolean to downcast the data from unsigned integers to integers. The `TTree` key is used to access the data of the `.root` file. This function will return a `pandas.DataFrame` containing all the data from the `.root` file plus the calculated PSD values.

### `_root_reader.__energyhist__`
The `__energyhist__` function needs a file path. It will read the data using `__getdata__` and then return a 1D histogram of the energy.

### `_root_reader.__psdhist__`
The `__psdhist__` function needs a file path. It will read the data using `__getdata__` and then return a 1D histogram of the PSD.

### `_root_reader.__timehist__`
The `__timehist__` function needs a file path. It will read the data using `__getdata__` and then return a 1D histogram of the time.

### `_root_reader.__tofhist__`
The `__tofhist__` function needs two file paths. Both files will be read and the data from those files will then be binned. This function will return a 1D histogram of the time difference between the two selected files.

### `_root_reader.__CPPTOF__`
The `__CPPTOF__` function needs two file paths, two cuts, and a time window specified in picoseconds. This function will use the `C++` code to find the events that coincide and will return their time difference.
> If this function returns an error about a header not being found, this means you need to redo the file configuration for this function to work. The configuration can be done with another part of the ReadROOT package. See the [IOClasses](https://github.com/Chujo58/ReadROOT/wiki/How-to-use-the-ReadROOT-package#the-ioclasses) to change the configuration.

### `_root_reader.__PSDvsE__`
The `__PSDvsE__` function takes as input one file. After calculating the PSD values in `__getdata__`, the function returns a 2D histogram showing the PSD values against the energy values.

### `_root_reader.__MCSgraph__`
The `__MCSgraph__` function takes as input on file. A histogram is used to find the number of counts per seconds and then show the result as a line plot.

### `_root_reader.__transform_root_to_excel__`
The `__transform_root_to_excel` is a function that shouldn't be used for large files. Since this takes the data from a `.root` file and places it inside a `.csv` file, it is possible for the `.csv` file to be quite large and not easy to read. This function doesn't compress the `.csv` file so there is no file size reduction implemented.

## How to use the new version `root_reader_v2`
> This is the new version of the `.root` file reader. All CoMPASS histograms should work as expected, meaning they should return the same thing CoMPASS does.
To use this new reader, the following commands can be executed:
```
>>> from ReadROOT import read_root
>>> new_reader = read_root.root_reader_v2
```
If only the reader is needed, the following commands can be executed instead:
```
>>> import ReadROOT as r
>>> new_reader = r.reader_v2
```
To create a `root_reader_v2` instance, a file path to a `.root` file and a `TTree` key must be passed to the function.

> For all histograms made with the `root_reader_v2`, the data used to create the histogram is also returned with the histogram's data.

### `root_reader_v2.open`
The `open` function will try to open the `.root` file passed to the `root_reader_v2` instance. If the file cannot be opened or if there is no data in the file, `open` will return `None`. Otherwise, all TBranch of the `TTree`. The PSD values are then calculated and the timestamps are downcasted to integers if we do not need them in unsigned integers (only used for TOF). The `.root` file will then be closed and the function will return a `pandas.DataFrame` containing all the data plus the calculated PSD values.

### `root_reader_v2.get_energy_hist`
The `get_energy_hist` function returns the energy histogram of the selected file. A number of bins can be specified to change how many bins the returned histogram will have. 

### `root_reader_v2.get_psd_hist`
The `get_psd_hist` function returns the PSD histogram of the selected file. Since the PSD values do not exist by default in the `.root` files saved by CoMPASS. They are calculated the moment we use the `open` function. A number of bins can be specified to change how many bins the returned histogram will have. The range of the histogram will always be set to be from 0 to 1 since PSD values can only be in that range.

### `root_reader_v2.get_time_hist`
The `get_time_hist` function returns the time histogram of the selected file. This is basically the time difference between value 0 and value 1, value 1 and value 2, etc. This means that the data used for the histogram has one less value than the data from the `.root` file. The time histogram is also one of the few ranged histograms, meaning that a minimum and maximum value can be selected to change the histogram. A number of bins can be specified to change how many bins the returned histogram will have.

### `root_reader_v2.get_tof_hist`
> This function (like all functions requiring the TOF data) needs two `.root` files to be used. If we do not have two files, and said two files do not have the same length of data, the function will return `None`.

The `get_tof_hist` function returns the TOF histogram of the selection file. This is the time difference between two different files. The TOF histogram is a ranged histogram, meaning that a minimum and maximum value can be selected to change the histogram. A number of bins can be specified to change how many bins the returned histogram will have.

### `root_reader_v2.get_evse_hist`
> This function (like all functions requiring the TOF data) needs two `.root` files to be used. If we do not have two files, and said two files do not have the same length of data, the function will return `None`.

The `get_evse_hist` function returns a 2D histogram of the stop energies versus start energies. This is quite helpful when looking for what start events coincide with what stop events. A colormap going from blue to red will show the number of counts in each bin. The more red it is the larger the number of counts.

# The IOClasses
The IOClasses that are coded in the ReadROOT package allow for some modification of the `C++` files. The current `C++` code needs very specific header files and to save time, the IOClasses allow to save a configuration. This means if you use a different computer, you can create and load different configurations of the `C++` header files.

## `FileExplorer` Class
The `FileExplorer` class simply uses `Tkinter`'s filedialog. You can either ask the `FileExplorer` to find files or find a specific folder. In both cases the initial search directory can be selected.
```
>>> import ReadROOT as r
>>> file_explorer = r.fileexp()
>>> #For files:
>>> file_explorer.FindFiles()
>>> #For folders:
>>> file_explorer.FindFolder()
```

## `Configuration` Class
The `Configuration` class will allow you to save the paths to the `C++` header files needed for the `C++` code. In order to create a configuration, a name and a `.json` file are used to first initialize the configuration. If the configuration already exists in the `.json` file, it can be loaded back up. If you just made a new configuration, you can save it to a `.json` file or simply keep it in memory (this will be deleted if `Python` is closed).

### Search for the `C++` header files, loading a configuration and saving a configuration
By default creating a `Configuration` instance will not do anything. After calling `find_required_headers` the `Configuration`'s required headers and pybind headers will be updated. By default, only 3 header files are needed. If extra files are needed the number of required headers can be changed using `set_required_headers`. If `autosave` is set to `True`, the `Configuration` instance will automatically be saved to the selected `.json` file.
```
>>> import ReadROOT as r
>>> new_config = r.config("Name of your configuration", "config.json") #Here we use "config.json" since this file already exists in the ReadROOT package.
>>> new_config.find_required_headers(autosave=True) #This will allow you to look for the header files and automatically save their path in the json file.
```
## `SetUpCpp` Class
The `SetUpCpp` class only needs a file path (a `C++` file) to update in order to be initialized. Using a selected configuration, one can update the `C++` files.
### Update the `C++` code with the new header files
After making a `Configuration`, it is possible to update two `C++` files. The following code will show you how to update both the `funcs.hpp` and `wrap.cpp` which are the two `C++` files that need to be updated if a different computer or `Python` version is used.
```
>>> import ReadROOT as r
>>> new_setup = r.setup("funcs.hpp")
>>> new_setup.load_configuration(new_config)
>>> new_setup = r.setup("wrap.cpp")
>>> new_setup.load_pybind11(new_config)
```

## Forcing ReadROOT to reload its configuration
Currently, the `config.json` file (file that comes with ReadROOT and contains some saved configurations) contains an extra parameter called `LoadConfig`. If set to `True`, upon importing the ReadROOT package, you will be able to select a `Configuration` in the list of configurations saved in `config.json`. If you want to force the configuration reload, the following commands can be executed:
```
>>> import ReadROOT as r
>>> r.do_config()
```