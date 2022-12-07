# Running ReadROOT from the terminal
In order to use the GUI made by ReadROOT, you first import ReadROOT like any other package and then call the function to run the GUI:
```
>>> import ReadROOT as r
>>> r.gui()
```

This last line `r.gui()` will create a `GUI()` instance, a class defined in `read_root_gui.py`. Once the `GUI()` is created, it will immediately be shown to the user.

# The GUI
Once the GUI is launched, a window should pop up showing you the GUI.
![image](https://user-images.githubusercontent.com/92330130/205396595-dfa5b0d4-e48a-40d2-9b7a-5814f382e973.png)

The first thing that might be very noticeable is that the GUI is in dark mode. The GUI uses a library that checks if your system default is dark or light mode and changes accordingly.

## Choosing a folder
The first thing to do before navigating to other tabs is to select the folder containing all the information saved by CoMPASS. Using the folder button, a navigation tab will open letting you choose which folder you want to use.

![Untitled](https://user-images.githubusercontent.com/92330130/205397387-0a864b87-1bac-4d65-aaa3-78b324b96416.png)

![image](https://user-images.githubusercontent.com/92330130/206288010-af920266-cf70-43e1-824f-c2d5affdbdfa.png)



