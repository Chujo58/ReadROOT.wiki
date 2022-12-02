# Running ReadROOT from the terminal
In order to use the GUI made by ReadROOT, you first import ReadROOT like any other package and then call the function to run the GUI:
```
import ReadROOT as r
r.gui()
```

This last line `r.gui()` will create a `GUI()` instance, a class defined in `read_root_gui.py`. Once the `GUI()` is created, it will immediately be shown to the user.