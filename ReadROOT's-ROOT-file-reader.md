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