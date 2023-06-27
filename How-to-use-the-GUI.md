To use the GUI coded in the ReadROOT package, the first step is to import ReadROOT like any other package:
```
>>> import ReadROOT as r
>>> r.guiv2()
```

The last line `r.guiv2()` will create a `GUIv2` instance, a class defined in `read_root_guiv2.py`. Once the GUI is created, it will be shown immediately to the user.

# The GUI
Once the GUI is called, this is the window that should be shown:
![image](https://github.com/Chujo58/ReadROOT/assets/92330130/1b75148d-de80-450c-bf8a-83732bbb7404)
The GUI here is in light mode, but the GUI is capable of changing to dark mode if your computer uses it. The automatic detection of your computer's theme will only work on Windows, but you can still specify if you want the GUI in light mode or dark mode with the following command:
```
r.guiv2(dark_theme=True)
```
This will force the GUI to be in dark mode.



