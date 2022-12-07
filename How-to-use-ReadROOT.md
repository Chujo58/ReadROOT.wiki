# Running ReadROOT from the terminal
To use the GUI made by ReadROOT, you first import ReadROOT like any other package and then call the function to run the GUI:
```
>>> import ReadROOT as r
>>> r.gui()
```

This last line `r.gui()` will create a `GUI()` instance, a class defined in `read_root_gui.py`. Once the `GUI()` is created, it will immediately be shown to the user.

# The GUI
Once the GUI is launched, a window should pop up showing you the GUI.
![image](https://user-images.githubusercontent.com/92330130/205396595-dfa5b0d4-e48a-40d2-9b7a-5814f382e973.png)

The first thing that might be very noticeable is that the GUI is in dark mode. The GUI uses a library that checks if your system defaults to dark or light mode and changes accordingly.

## Choosing a folder
Before navigating to other tabs, the first thing to do is select the folder containing all the information saved by CoMPASS. Using the folder button, a navigation tab will open letting you choose which folder to use.

![Untitled](https://user-images.githubusercontent.com/92330130/205397387-0a864b87-1bac-4d65-aaa3-78b324b96416.png)

![image](https://user-images.githubusercontent.com/92330130/206288010-af920266-cf70-43e1-824f-c2d5affdbdfa.png)

Upon choosing a folder in which the CoMPASS folders and files are saved, the GUI will update all values shown in the CoMPASS tab.

![image](https://user-images.githubusercontent.com/92330130/206318077-48eb8f73-2681-4ed7-b6c4-2bd289e54101.png)

By changing the channel to CH0, CH1, CH2 or CH3, the settings will be adjusted to match the ones that were set by CoMPASS. The other tabs will work similarly, showing you the settings in the corresponding CoMPASS tabs.

![image](https://user-images.githubusercontent.com/92330130/206318262-7b4810d9-5305-4b8a-850f-b2f9676098ac.png)

## The plotting side of the GUI
By pressing the graph tab next to the CoMPASS one, you can access all the plots that can be made with this GUI.

![image](https://user-images.githubusercontent.com/92330130/206318763-36f35932-16e3-4b47-b6a7-bec94ed6f4fb.png)
![image](https://user-images.githubusercontent.com/92330130/206318863-673674c4-cdd2-41f2-9c8e-2b694c7e55bd.png)

On the left side, you can see all the different settings that can be changed to modify the look of your graph. Most of those settings will automatically change when pressing one of the buttons above the graph area.

By first choosing one of the channels, the different plots can then be made and shown.
![image](https://user-images.githubusercontent.com/92330130/206319169-14aaa694-bed3-4b51-a876-819120fd1af4.png)

![image](https://user-images.githubusercontent.com/92330130/206319058-dbe11b48-ae7f-4999-acfb-5ac252b65128.png)

The first button above draws the energy histogram of the first selected channel. The button next to it draws the PSD histogram (PSD stands for pulse shape discrimination) of the first selected channel. The other buttons draw the time histogram, the TOF (Time of flight) histogram, the PSD vs Energy histogram and the MCS (Counts per unit of time or rate graph) graph.

When all adjustments have been made and you are ready to plot the selected graph, pressing the highlighted button will show the graph in the plot area. The button to its right allows you to erase every line drawn on the graph area.

![image](https://user-images.githubusercontent.com/92330130/206319867-c6651cca-8c65-4c74-ae27-c643cb6da73b.png)

