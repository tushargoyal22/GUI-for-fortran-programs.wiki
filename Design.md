# Design Document
This document gives the design of the software.

## Environment
The implementation will be in Python 3, with Tkinter for the GUI.

## Technologies Used
1. [Python 3 ](https://www.python.org/download/releases/3.0/)
2. [Tkinter GUI Framework](https://docs.python.org/3/library/tkinter.html)
3. [Pandas library](https://pandas.pydata.org/)
4. [Matplotlib Library](https://matplotlib.org/)
5. [Pillow Library](https://pillow.readthedocs.io/en/stable/)

## Design
1. **Forward Modelling:** For forward modelling on in_1.dat, in_2.dat, and in_3.dat.
2. **Parameter estimation:** 

## Forward modelling

**What is Forward Modelling?**<br>

In this type of modeling, you have a specific model that defines the "current" state of your system. In the case of exoplanet atmospheres, it'd likely be something that defines the molecular content, ionization level, density, etc. of your exoplanet atmosphere. Then, you use the known physics/math of your system to decide how it will behave. In this setup, what you've created is a system for predicting system states from a predetermined physics model.

Such an example would be someone creating their own atmosphere of an exoplanet in a model and then saying, okay what happens when I shine light through this atmosphere. What observations might I record?

**GUI buttons and their functions**

1. **Open Dat File Button:** It will open the file dialog to open the file in the GUI for editing.
2. **Save File Button:** It will save the opened file.
3. **Run Button:** To run the executables of the Fortran program.
4. **Plot Button:** This button will plot the concentration vs time graph for different distances with the option to display one at a time to all at a time.


### References
1. [Sample documentation by Timothy A. Gonsalves](https://students.iitmandi.ac.in/moodle/mod/folder/view.php?id=26353)