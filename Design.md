## GUI-For-Fortran-Programs Design Document
**Verison <2.0>**

**Lap Group No. 13**

**23 November,2020**

## Revision History
| Date  | Version | Description |
|--------|--------|--------|
|09/11/2020| 1.0 | Release 1 |
|24/11/2020| 2.0 | Release 2 |

## Introduction
"GUI-for-fortran-programs" software allows users to modify parameters values and run Fortran programs with an ease of a click. Here you can generate plots and take important insights from the data. The graphs are fully scalable and you can easily edit the parameters stored in the dat file with the GUI. 

## Environment
The implementation will be in Python 3, with Tkinter for the GUI.

## Technologies Used
1. [Python 3 ](https://www.python.org/download/releases/3.0/)
2. [Tkinter GUI Framework](https://docs.python.org/3/library/tkinter.html)
3. [Pandas library](https://pandas.pydata.org/)
4. [Matplotlib Library](https://matplotlib.org/)
5. [Pillow Library](https://pillow.readthedocs.io/en/stable/)

## System Requirements
The program will run on Windows PC since the Fortran program executables are expected to be of .exe format.

## Design
1. **Forward Modelling:** For forward modelling on in_1.dat, in_2.dat, and in_3.dat.
2. **Parameter estimation:**  _yet to be implemented_

## Forward Modelling

**What is Forward Modelling?**<br>

In this type of modeling, you have a specific model that defines the "current" state of your system. In the case of exoplanet atmospheres, it'd likely be something that defines the molecular content, ionization level, density, etc. of your exoplanet atmosphere. Then, you use the known physics/math of your system to decide how it will behave. In this setup, what you've created is a system for predicting system states from a predetermined physics model.

Such an example would be someone creating their own atmosphere of an exoplanet in a model and then saying, okay what happens when I shine light through this atmosphere. What observations might I record?

**GUI buttons and their functions**

1. **Save Button:** It will save the opened file.
2. **Run Button:** To run the executables of the Fortran program.
3. **Plot Button:** This button will plot the concentration vs time graph for different distances with the option to display one at a time to all at a time.

**Ouput for Forward Modelling**

The program will generate plot of time vs. data and display necessary insights. The displayed graph will have features such as custom scaling etc. for better user experience.

## Parameter Estimation

**What is Parameter Estimation?**<be>

Parameter estimation in the field of atmospheric sciences refers to the determination of the best values of certain parameters in a numerical model through data assimilation or other similar techniques. The practice therefore is intimately tied to addressing model deficiencies due to inaccurate parameters. The approach is sometimes also referred to as the inverse modeling problem, although, from the viewpoint of parameter estimation, the distinction is mostly semantic. In some publications, one also encounters the alternative term parameter identification.

### References
1. [Sample documentation by Timothy A. Gonsalves](https://students.iitmandi.ac.in/moodle/mod/folder/view.php?id=26353)