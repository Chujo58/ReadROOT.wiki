Welcome to the ReadROOT wiki!

ReadROOT is an easy GUI made to read ROOT files created by the CoMPASS software distributed by CAEN. This GUI will also allow the user to plot the different graphs from the CoMPASS software.

# How to install ReadROOT
Here we can show how to install ReadROOT. (Not on Pypi right now)

## Modifying some files:
In order for the time of flight (TOF) functions to work, C++ was used (Python was too slow). C++ needs very specific header files and the complete path to those files is needed. The two files that have those headers are `wrap.cpp` and `funcs.hpp`. If an error shows up when ReadROOT is imported (something along the lines of C++ not being able to find a header file) then verify those two.


# DO NOTE THAT SINCE A V2 IS CURRENTLY BEING CREATED THE WIKI IS NOT UP TO DATE. A LARGE PART OF THE WIKI WILL CHANGE WHEN V2 IS RELEASED!